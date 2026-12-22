# VirtualCamera Sileo 源

源地址：`https://facai2025.github.io/virtualcamera-sileo/`

## 下载

- Rootless（iphoneos-arm64）：[debs/VirtualCamera_0.6.1_iphoneos-arm64_Rootless.deb](debs/VirtualCamera_0.6.1_iphoneos-arm64_Rootless.deb)
- RootHide（iphoneos-arm64e）：[debs/VirtualCamera_0.6.1_iphoneos-arm64e_RootHide.deb](debs/VirtualCamera_0.6.1_iphoneos-arm64e_RootHide.deb)

## 功能

- 全局注入，所有使用 UIKit 的 App 自动加载。
- 将视频通话 App（微信 / QQ / Telegram / Nicegram 等）的摄像头画面替换为所选本地视频。
- 同步替换 `AVCaptureVideoPreviewLayer` 本机预览。
- 多视频库、旋转、水平镜像、帧率（5–30 fps）设置。
- 视频缩放 0.5x–3.0x，可拉近/拉远画面。
- 视频声音：开启后会用所选视频原声替换 App 的麦克风采集，通话只使用视频声音；关闭后恢复麦克风。控制面板和悬浮窗均可开关。
- 实时取当前屏幕主窗口的平均颜色，按强度叠加到所选视频（屏幕颜色染色）。
- 主屏幕「虚拟摄像头」图标：点击后在 Safari 打开控制面板。
- 小型可拖动 9 宫格控制面板（默认开启）：点哪个宫格就播放哪个毫秒段；顶部有旋转/屏幕染色/缩放/声音按钮；按钮标签为 1 张、2 上、3 眨、4 左、5 正、6 右、8 下，7/9 保持数字。
- 控制面板右下角视频预览浮窗：实时显示当前毫秒，可拖动/收起。
- 浏览器控制面板：`http://127.0.0.1:8092/`。

## 使用

1. 在 Sileo 中添加源 `https://facai2025.github.io/virtualcamera-sileo/`。
2. 安装与越狱类型对应的包（Rootless 或 RootHide）。
3. 点主屏幕「虚拟摄像头」图标（会在 Safari 打开控制面板），或用设备 Safari 打开 `http://127.0.0.1:8092/`，上传并选择视频，打开“虚拟摄像头”开关。
4. 需要屏幕颜色染色时，打开“屏幕颜色染色”并调节强度。强度 0% 为原视频，100% 为纯屏幕平均色。
5. 需要拉近/拉远画面时，打开“视频缩放”并调节倍率（0.5x–3.0x）。
6. 需要视频声音时，打开“视频声音”：麦克风会被所选视频原声替换，开启时通话只使用视频声音；关闭后恢复麦克风。悬浮窗顶部也有声音按钮。
7. 9 宫格控制面板默认开启；逐格填写“开始毫秒 – 结束毫秒”并点“保存宫格时间”。点哪个宫格就播放哪个时间段，要回到整段视频请点“播放整段视频”；顶部按钮可旋转、开关屏幕染色、开关缩放、开关声音。
8. 控制面板右下角的视频预览浮窗显示当前毫秒，可拖动/收起，用来参考 9 个时间段。
9. 彻底关闭并重新打开微信 / QQ 等目标 App，再开始视频通话。

## 屏幕颜色染色说明

实时采样当前前台 App 主窗口的平均颜色（包含本机预览），叠加到虚拟摄像头视频。采样包含当前画面，因此可能形成反馈；建议从较低强度开始调。只采样当前 App 主窗口，不包含 SpringBoard 状态栏 / 控制中心等系统浮层。

## 视频声音说明

打开“视频声音”后，App 通过 `AVCaptureAudioDataOutput` 采集的麦克风音频会被所选视频的原声替换，此时通话只使用视频声音，不使用麦克风；关闭后恢复麦克风。控制面板的“视频声音”和悬浮窗声音按钮开关同一个设置。如果原视频没有音轨，开启声音时会输出静音，不会回退到麦克风。主要覆盖 `AVCaptureAudioDataOutput`；使用 `AVAudioEngine` / `AVAudioRecorder` 的 App 可能不在替换范围内。

## 9宫格控制面板说明

默认开启，屏幕会浮出一个可拖动的小型 3×3 控制面板。按钮标签为 1 张、2 上、3 眨、4 左、5 正、6 右、8 下，7/9 保持数字；点哪个就播放哪个毫秒区间，不再“再点一次回到整段视频”，要回整段请点控制面板的“播放整段视频”。`0–0` 视为无效段，选中时回退到整段视频。顶部按钮分别是旋转、屏幕染色开关、缩放开关、声音开关，右上角 `×` 会同时关闭所有 App 里的控制面板。控制面板只显示数字，不再解码视频画面。

## 限制

- 已测试：iPhone X（iPhone10,3），iOS 16.7.16，Dopamine 3.0.13，Rootless。
- RootHide 包为同代码 arm64e 构建，未在 RootHide 设备上实测。
- 主要覆盖 `AVCaptureVideoDataOutput`、`AVCaptureVideoPreviewLayer` 与 `AVCaptureAudioDataOutput`；使用 `AVCaptureMovieFileOutput`、`AVCapturePhotoOutput`、`AVAudioEngine`、`AVAudioRecorder` 或完全自定义采集的 App 可能不会替换。
- 系统相机拍照 / 录像走其他输出接口，不在全局替换范围内。

## 请合法使用

本工具仅用于本人设备上的测试、直播、隐私保护或已明确告知对方的场景。严禁用于冒充他人、诈骗、绕过人脸识别 / 身份认证、伪造证据或其他违法用途。
