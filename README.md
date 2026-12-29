# OPC Remote · 安卓远程桌面

用 Android 手机或平板操作 Windows 电脑。放大桌面后，一只手移动鼠标，另一只手平移或缩放画面。需要输入组合键时，打开电脑键盘即可使用 Ctrl、Alt 和功能键。

**v0.1.2 Beta 1**　·　[版本说明](https://github.com/HowardYM/opc-remote-android/releases/tag/v0.1.2-beta.1)　·　[反馈问题](https://github.com/HowardYM/opc-remote-android/issues)

## 下载安装包

> **仅供隔离测试。** 请使用可清除的测试设备，不要使用日常设备或真实凭据。遇到系统安全告警请停止安装。

| 设备 | 下载 | 怎么选 |
| --- | --- | --- |
| 安卓手机 / 平板 | **[下载 APK · 29.1 MB](https://github.com/HowardYM/opc-remote-android/releases/download/v0.1.2-beta.1/OPC-Remote-v0.1.2-arm64.apk)** | OPC Remote 0.1.2，限 ARM64 |
| Windows 电脑 | **[下载 EXE](https://github.com/rustdesk/rustdesk/releases/download/1.5.5/rustdesk-1.5.5-x86_64.exe)** · [MSI](https://github.com/rustdesk/rustdesk/releases/download/1.5.5/rustdesk-1.5.5-x86_64.msi) | RustDesk 官方 1.5.5，Intel / AMD 64 位 |

首次使用请在两台设备上分别下载。电脑端通常选 **EXE** 即可。已安装兼容的 RustDesk 可直接打开。[查看其他系统和新版电脑端](https://github.com/rustdesk/rustdesk/releases/latest)

## 第一次连接

1. **在电脑上**打开 RustDesk，找到本机 ID。
2. **在手机上**打开 OPC Remote，输入电脑 ID，发起连接。
3. **回到电脑**核对连接请求，确认来自自己的手机后再允许。测试结束后断开连接。

仅操作获授权的设备。反馈问题时请说明设备型号、系统版本和复现步骤，遮住截图中的 ID、密码和连接链接。

## 常用操作

| 想做什么 | 怎么操作 |
| --- | --- |
| 精确点击 | 切到悬浮鼠标模式，在鼠标下半区滑动定位，再点上方左键或右键。灵敏度可调至 0.3–5 倍。 |
| 单手拖动文件 | 指向文件，点左侧「锁定」，移到目标位置后再次点「锁定」释放。 |
| 放大后找按钮 | 打开「鼠标联动」，一手按住鼠标下半区，另一手拖动画面，把按钮移到指针下方。 |
| 切换中英文 | 在电脑键盘点「中/英」。若没有切换，点「切换」选择与 Windows 输入法相同的快捷键。 |
| 找回完整桌面 | 选择「适应屏幕」恢复全景，或用「居中」重新定位。 |

## 测试范围与源码

早期 v0.1.0 曾触发荣耀病毒告警，原因未确认。v0.1.2 已完成静态检查，尚未完成 Android 运行时安全验证、Windows 真机联调和延迟实测。最近任务卡片可能仍显示 RustDesk。

[完整源码与构建说明 · ZIP](https://github.com/HowardYM/opc-remote-android/releases/download/v0.1.2-beta.1/OPC-Remote-v0.1.2-source.zip) · [SHA256 校验清单](https://github.com/HowardYM/opc-remote-android/releases/download/v0.1.2-beta.1/SHA256SUMS.txt)

开发者请下载上方完整源码包。GitHub 自动生成的 Source code 仅包含发布仓库文件。OPC Remote 基于 [RustDesk](https://github.com/rustdesk/rustdesk) 独立修改，按 GNU AGPL v3 分发。版权及许可见源码包。
