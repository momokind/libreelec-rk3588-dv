# LibreELEC for Radxa Rock 5T (RK3588) — TV-led Dolby Vision

本仓库基于 **LibreELEC 13 (`master` / Linux `6.19.0` + Kodi `22 Piers`)** 构建，面向 **Radxa Rock 5T (RK3588)**，提供 4K60/HDR、**Standard (TV-led) Dolby Vision**、双轨蓝光原盘播放、HDMI 源码音频直通与多项中文字幕/云盘播放优化（架构参考 [dangerouslaser/libreelec-rpi-dv](https://github.com/dangerouslaser/libreelec-rpi-dv)，部分播放与字幕优化移植自 [flhs0606/LibreELEC-Hades](https://github.com/flhs0606/LibreELEC-Hades)）。

---

## 已实现功能

### 1. 内核与 HDMI 显示/音频链路（Linux `6.19.0`）
- **Dolby Vision DRM/HDMI 信号通路（`rockchip-0188`–`0192`）**：实现通用 DRM Connector `"Dolby Vision"` 属性与 Dolby VSIF 发送、VOP2 YUV 背景修正、Broadcast RGB 默认 Full Range，保证 8-bit RGB 4:4:4 Bit-Exact 无损直通输出。
- **HDMI 音频次时代直通（`rockchip-0193`）**：`dw-hdmi-qp` 支持基于 `rockchip_i2s_tdm` + `IEC958_AES0_NONAUDIO` 的 8 声道 `AUD_HBR` 模式。
- **GPU / Vulkan**：开启 `VULKAN="vulkan-loader"` 与 Mesa `PanVK` 驱动（Mali-G610），供 `pi-dv-engine` Vulkan 着色器与 DMA-BUF 零拷贝导入使用。

### 2. Standard (TV-led) Dolby Vision 播放引擎（`pi-dv-engine` + Kodi `0001`–`0013`）
- 适配 RK3588 线性 **`NV15`** 10-bit 硬件解码帧（`rkvdec` / `v4l2request`）与 DMA-BUF 零拷贝输入。
- 支持 **Profile 5 / Profile 7 / Profile 8.1**，支持 CM v4.0 元数据、裁切流（cropped）、字幕与 GUI 脏区合成进杜比视界输出画面。
- 支持 `ext_mapping_idc` RPU 与重复 pivot 曲线（如 `0,0,1023`），并在 Player Info 信息面板显示输入/处理/输出链路状态。

### 3. 双轨 Dolby Vision Profile 7（蓝光 ISO / M2TS）（Kodi `0014`–`0015`, `0023`–`0027` + `pi-dv-engine 0004`–`0006`）
- 解复用层自动识别并配对蓝光双轨（支持无 PMT `HDMV` 描述符时按 PID `0x1011` + `0x1015` 配对）。
- 采用**双独立解码器架构**（BL/EL 各自走原始码流，`DemuxPacket::elData/elSize/elPts` 独立传递），优先采用 EL 帧携带的 RPU。
- 使用双精度 `elPts` 与 `PAIR_TOLERANCE_US`（2 ms）配对容差，消除时间戳舍入导致的偶发丢帧。

### 4. HDR Vivid 实时转 Dolby Vision Profile 8.1（Kodi `0020`）
- 自动检测 HEVC ITU-T T.35 HDR Vivid SEI，在 `DVDVideoCodecDRMPRIME` 硬件解码出口逐帧将动态亮度元数据转换为标准 Profile 8.1 `AVDOVIMetadata` 输出。
- 可在 **设置 → 播放器 → 视频 → Dolby Vision → HDR Vivid as Dolby Vision** 中开关（默认开启）。

### 5. HDMI 音频源码直通（`appliance.xml` + `simple-card.conf` + Kodi `0021` + Linux `0193`）
- 恢复 Kodi **设置 → 系统 → 音频 → 允许直通** 选项，默认设备修正为 `ALSA:hdmi:CARD=hdmi0,DEV=0`。
- `AESinkALSA` 识别 `sysdefault:CARD=hdmiX` 与 ELD，直通时使用 `hw:` 并配置 `IEC958 Playback Default`（退出直通后自动恢复 PCM 状态，保证 GUI 提示音正常）。
- 已实机验证 AC3 / TrueHD 等源码直通。

### 6. 中文字幕优化与本地 PGS OCR 识别（Kodi `0016`–`0017`, `0019`, `0077` + `onnxruntime` + `pgs-ocr-model`）
- **中文字幕偏好与优先级（`0016`）**：支持中文简/繁/双语优先选轨。
- **动态字幕偏移（`0017`）**：支持播放时动态调节字幕垂直位置与局部移动。
- **本地中文 PGS 字幕 OCR 与快速切轨（`0019`）**：内置 CPU 版 ONNX Runtime (`1.23.2`) 与 `ppocrv5-mobile-rec-int8.onnx` 模型，后台自动识别中文 PGS 字幕类型（简/繁/双语/特效/强制），支持自动切轨及无 Seek 瞬间切换字幕。
- **位图字幕亮度压暗（`0077`）**：支持在 **设置 → 播放器 → 字幕 → 位图字幕亮度** 中按 `10%–100%` 在线性光空间压暗 PGS/VobSub/DVB 字幕，消除 HDR 与杜比视界下纯白字幕刺眼问题，调整后实时生效。

### 7. 云盘蓝光直连播放与网络缓存优化（Kodi `0018`, `0037`–`0045`）
- 优化远程/云盘蓝光 ISO 的 UDF 块读取缓存与目录访问，显著降低起播和寻道卡顿。
- 支持缓存源未到文件尾断流自动重连（`0037`–`0038`）、Curl Seek 失败自动重连并保留文件大小（`0039`–`0040`），修复 HTTP/UPnP 长 Header 缓冲区溢出（`0041`–`0042`）。
- 修复 FileCache 内存缓存计算溢出并按主机 RAM 自动分配默认缓存大小（`0043`–`0044`）；远程网络蓝光 ISO 跳过同目录外挂字幕/音轨扫描，减少 CDN/网盘无效 404 请求（`0045`）。

### 8. 次时代音频直通加固与蓝光/字幕稳定性（Kodi `0046`–`0055`, `0069`–`0074`, `0081`, `0083`）
- **DTS / TrueHD 源码直通加固与无音频容错（`0046`–`0053`, `0069`–`0072`, `0074`, `0081`, `0083`）**：DTS Core / DTS-HD 帧头确认与解析加固、IEC-61937 burst buffer 按最大包扩容、直通仅同步当前编码族（防止 TrueHD Seek 后误判 E-AC3）、恢复延迟源码流同步调整、修复 `ActorProtocol::PurgeIn/PurgeOut` 消息泄漏并去重音频设备变更通知；无音频 Sink 时立即返回不阻塞、打开失败自动重试、无音频输出设备时弹出提示并保持视频静音流畅播放（设备恢复后自动出声）、GUI 提示音混音防爆音、流起播不抬高可听样本阈值防止片头吞音；修复多声道解码 Top-Back 声道映射错误；支持直播流/IPTV 源码直通开关。
- **蓝光与高码率字幕/寻道优化（`0054`–`0055`, `0073`）**：修复蓝光 SPS `lt_ref_pic_poc_lsb` 长度解析；音视频队列满时持续读取外挂字幕文件，消除高码率片源密集 PGS/VobSub 外挂字幕延迟；Seek 回退起点仅由音视频决定，避免字幕轨导致 Seek 错位。

### 9. 媒体库局部刷新、缩略图加速与交互/汉化增强（Kodi `0056`–`0068`, `0075`–`0076`, `0078`–`0080`, `0082`, `0084`）
- **媒体库局部刷新与缩略图提速（`0056`–`0066`, `0075`）**：取消管理菜单、修改评分、更换海报/艺术图或退出影片信息页时仅刷新变更的单部影片；小缩略图复用 `swscale` 上下文，大幅提升 SD/DVD 缩略图生成速度。
- **界面分辨率防误改、显示器型号与 HDMI 提醒、实时码率（`0067`–`0068`, `0076`, `0080`, `0082`）**：播放视频及起播切模式期间保护设置中的 UI 分辨率不被误覆盖；显示器设置自动读取 EDID 显示电视/功放真实型号；检测到 HDR/杜比视界电视仅工作在 HDMI 1.4 兼容模式时弹出开启“HDMI 增强格式/深色模式”提醒；在 Player Info 的 Buffers 区域新增实时音视频码率（`Live bitrate`）显示。
- **起播模式提示与内置简体中文汉化（`0078`–`0079`）**：起播或切换 HDR/杜比视界模式后等待电视出画在右上角静默弹出 4.5 秒输出摘要（含 DV Profile/FEL-MEL、HDR→DV 来源、分辨率/刷新率与音频直通/声道信息，可在 **设置 → 系统 → 显示** 中开关）；内置全部 RK3588 自定义设置项的简体中文翻译。
- **AVS2 / AVS3 10-bit 软件解码支持（`davs2` + `uavs3d` + FFmpeg `9980`–`9982` + Kodi `0084`）**：集成 `davs2-10bit`（含条件变量同步与 DPB 零拷贝安全补丁）与 `uavs3d 1.2`（10-bit + ARM64 NEON），在 FFmpeg 中启用 `--enable-libdavs2 --enable-libuavs3d` 并合入关键帧/色彩空间解析/DR1 零拷贝补丁，在 Kodi 中为 AVS2/AVS3 启用多线程软解、TS 探测保护及 `.avs2`/`.avs3` 扩展名识别。

---

## 构建与升级方式

### 本地/构建机交叉编译
```bash
PROJECT=Rockchip ARCH=aarch64 DEVICE=RK3588 UBOOT_SYSTEM=rock-5t make image
```
同时仓库内提供 GitHub Actions 工作流（`.github/workflows/build-rock5t.yml`），可自动产出 `.img.gz` 与 `.tar`。

### 首次刷机与在线升级
- **首次刷机**：将 `.img.gz` 写入 SD 卡/eMMC 后，建议确认启动分区 `extlinux/extlinux.conf` 中已指定：
  ```
  FDT /rockchip/rk3588-rock-5t.dtb
  ```
- **系统升级**：将生成的 `.tar`（及 `.tar.sha256`）拷贝至 Rock 5T 的 `/storage/.update/` 目录后执行 `reboot` 即可自动完成更新。

---

## 已知问题与待优化项
- 部分重度 Profile 7 FEL 双轨蓝光原盘（如《变形金刚》系列）在特定场景下仍存在绿屏/闪屏现象，正在结合 `pi-dv-engine` 逐帧元数据日志排查修复中。
