# OPC Remote

用 Android 手机或平板操作 Windows 电脑。支持悬浮鼠标、双手平移缩放和电脑虚拟键盘。

> [!WARNING]
> **v0.1.2 仅供隔离测试。** 早期 v0.1.0 曾触发荣耀病毒告警，原因未确认。当前版本尚未完成 Android 运行时安全验证和 Windows 真机联调。请使用可清除的测试设备，避免使用日常设备、真实凭据或敏感数据。遇到系统安全告警请停止安装。

## 下载

| 设备 | 软件 | 下载入口 |
| --- | --- | --- |
| Windows 电脑 · 被控端 | RustDesk 官方版 1.5.5（Intel / AMD 64 位） | **[下载 EXE](https://github.com/rustdesk/rustdesk/releases/download/1.5.5/rustdesk-1.5.5-x86_64.exe)** · [MSI 安装包](https://github.com/rustdesk/rustdesk/releases/download/1.5.5/rustdesk-1.5.5-x86_64.msi) |
| Android 手机或平板 · 控制端 | OPC Remote 0.1.2（ARM64） | **[下载 APK · 29.1 MB](https://github.com/HowardYM/opc-remote-android/releases/download/v0.1.2-beta.1/OPC-Remote-v0.1.2-arm64.apk)** |

[手机端版本说明](https://github.com/HowardYM/opc-remote-android/releases/tag/v0.1.2-beta.1) · [RustDesk 最新版及其他系统](https://github.com/rustdesk/rustdesk/releases/latest)

## 首次连接

1. **电脑端**　打开 RustDesk，找到本机 ID。一般选择 EXE 即可，无需同时下载 MSI。
2. **手机端**　打开 OPC Remote，输入测试电脑的 ID，发起连接。
3. **电脑端**　核对请求来源，确认是自己发起的连接后再允许。测试结束后断开会话。

仅连接你有权操作的设备。请勿在公开评论或截图中分享设备 ID、密码和连接链接。

## 手机操作速查

| 想做什么 | 操作方式 |
| --- | --- |
| 移动指针 | 切到悬浮鼠标模式，在鼠标下半区滑动。 |
| 拖动文件 | 点击左侧「锁定」，移动指针，到达目标后再次点击释放。 |
| 联动定位 | 开启鼠标联动，按住鼠标下半区，另一只手拖动画面或双指缩放。 |
| 切换中英文 | 在电脑键盘点「中/英」。若无响应，点「切换」选择与 Windows 输入法一致的快捷键。 |

## 源码与校验

[完整对应源码及构建说明](https://github.com/HowardYM/opc-remote-android/releases/download/v0.1.2-beta.1/OPC-Remote-v0.1.2-source.zip) · [手机端 SHA256 校验清单](https://github.com/HowardYM/opc-remote-android/releases/download/v0.1.2-beta.1/SHA256SUMS.txt) · [反馈问题](https://github.com/HowardYM/opc-remote-android/issues)

请下载上方完整源码包，GitHub 自动生成的 Source code 仅包含发布仓库文件。OPC Remote 基于 [RustDesk](https://github.com/rustdesk/rustdesk) 独立修改，按 GNU AGPL v3 分发。版权、许可和构建说明见源码包。此版在 Android 最近任务中可能仍显示 RustDesk。
