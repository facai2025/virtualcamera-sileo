# VirtualCamera Sileo 源

源地址：`https://facai2025.github.io/virtualcamera-sileo/`

## 下载

- Rootless（iphoneos-arm64）：[debs/VirtualCamera_0.5.1_iphoneos-arm64_Rootless.deb](debs/VirtualCamera_0.5.1_iphoneos-arm64_Rootless.deb)
- RootHide（iphoneos-arm64e）：[debs/VirtualCamera_0.5.1_iphoneos-arm64e_RootHide.deb](debs/VirtualCamera_0.5.1_iphoneos-arm64e_RootHide.deb)

## 功能

- 全局注入，所有使用 UIKit 的 App 自动加载。
- 将视频通话 App（微信 / QQ / Telegram / Nicegram 等）的摄像头画面替换为所选本地视频。
- 同步替换 `AVCaptureVideoPreviewLayer` 本机预览。
- 多视频库、旋转、水平镜像、帧率（5–30 fps）设置。
- 视频缩放 0.5x–3.0x，可拉近/拉远画面。
- 实时取当前屏幕主窗口的平均颜色，按强度叠加到所选视频（屏幕颜色染色）。
- 主屏幕「虚拟摄像头」图标：点击后在 Safari 打开控制面板。
- 小型可拖动 9 宫格数字控制面板：点数字切换虚拟摄像头播放的毫秒段，顶部带旋转/屏幕染色/缩放按钮。
- 浏览器控制面板：`http://127.0.0.1:8092/`。

## 使用

1. 在 Sileo 中添加源 `https://facai2025.github.io/virtualcamera-sileo/`。
2. 安装与越狱类型对应的包（Rootless 或 RootHide）。
3. 点主屏幕「虚拟摄像头」图标（会在 Safari 打开控制面板），或用设备 Safari 打开 `http://127.0.0.1:8092/`，上传并选择视频，打开“虚拟摄像头”开关。
4. 需要屏幕颜色染色时，打开“屏幕颜色染色”并调节强度。强度 0% 为原视频，100% 为纯屏幕平均色。
5. 需要拉近/拉远画面时，打开“视频缩放”并调节倍率（0.5x–3.0x）。
6. 需要 9 宫格控制面板时，打开“9宫格悬浮”，逐格填写“开始毫秒 – 结束毫秒”并点“保存宫格时间”。点数字会让虚拟摄像头循环播放对应时间段，再点一次回到整段视频；顶部按钮可旋转、开关屏幕染色、开关缩放。
7. 彻底关闭并重新打开微信 / QQ 等目标 App，再开始视频通话。

## 屏幕颜色染色说明

实时采样当前前台 App 主窗口的平均颜色（包含本机预览），叠加到虚拟摄像头视频。采样包含当前画面，因此可能形成反馈；建议从较低强度开始调。只采样当前 App 主窗口，不包含 SpringBoard 状态栏 / 控制中心等系统浮层。

## 9宫格控制面板说明

开启后屏幕会浮出一个可拖动的小型 3×3 数字控制面板。点数字会让虚拟摄像头循环播放该格设置的毫秒区间，再点一次回到整段视频；`0–0` 视为无效段，选中时回退到整段视频。顶部按钮分别是旋转、屏幕染色开关、缩放开关，右上角 `×` 会同时关闭所有 App 里的控制面板。控制面板只显示数字，不再解码视频画面。

## 限制

- 已测试：iPhone X（iPhone10,3），iOS 16.7.16，Dopamine 3.0.13，Rootless。
- RootHide 包为同代码 arm64e 构建，未在 RootHide 设备上实测。
- 主要覆盖 `AVCaptureVideoDataOutput` 与 `AVCaptureVideoPreviewLayer`；使用 `AVCaptureMovieFileOutput`、`AVCapturePhotoOutput` 或完全自定义采集的 App 可能不会替换。
- 系统相机拍照 / 录像走其他输出接口，不在全局替换范围内。

## 请合法使用

本工具仅用于本人设备上的测试、直播、隐私保护或已明确告知对方的场景。严禁用于冒充他人、诈骗、绕过人脸识别 / 身份认证、伪造证据或其他违法用途。
