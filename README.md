# baidu-netdisk-debloat

把 Windows 版百度网盘精简到只剩网盘本身，双击一次就好，随时能撤销。
Strip Baidu Netdisk on Windows down to the netdisk itself: one double-click, fully reversible.

[![Release](https://img.shields.io/github/v/release/SanJerry007/baidu-netdisk-debloat?style=flat)](https://github.com/SanJerry007/baidu-netdisk-debloat/releases)
[![Tested: Baidu Netdisk 8.2.1.102](https://img.shields.io/badge/Tested-Baidu%20Netdisk%208.2.1.102-green?style=flat)](docs/how-it-works.md)
[![Platform: Windows 10/11](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue?style=flat)](#快速开始)
[![Built with app-debloat](https://img.shields.io/badge/Built%20with-app--debloat-blue?style=flat)](https://github.com/SanJerry007/app-debloat)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[中文](#baidu-netdisk-debloat) | [English](#english)

- 拿掉自动升级、日志和崩溃上传、Office 插件、右键菜单、开机自启、推送通知和 BT 入站端口。
- 登录、上传、下载、浏览、分享和同步照常。
- 不改任何 exe 和 dll，只用占位文件、目录拒写、防火墙、注册表和系统策略。
- 每一步先记日志、原件先备份，`撤销.cmd` 原样还原；守护任务在登录时和每 6 小时补一遍。

## 快速开始

1. 到 [Releases](https://github.com/SanJerry007/baidu-netdisk-debloat/releases) 下载 `BaiduNetdiskDebloat-v<版本号>.zip`，解压到任意文件夹。
2. 双击 `一键去广告.cmd`，Windows 问是否允许时点「是」。
3. 窗口列出可以留下的功能，输入编号回车；直接回车就是都不留。

想恢复原样，双击 `撤销.cmd`。两个 .cmd 只运行旁边的 `BaiduNetdiskDebloat.ps1`，不联网。命令行用法和另外十个选项见 [docs/how-it-works.md](docs/how-it-works.md#用法细节)。

## 默认去掉什么

| 内容 | 想留下就加 |
|---|---|
| 客户端自动升级、传输内核更新 | 无 |
| 崩溃转储上传、日志上传 `HelpUtility.exe` | 无 |
| Office 插件 `YunOfficeAddin` | 无 |
| 绕过安装程序的界面热更新 | 无 |
| 语音插件、本地 OCR 模型 | `-KeepAiRuntime` |
| 7 个同步盘图标覆盖 | `-KeepSyncOverlays` |
| 内置 BT 引擎的入站端口（51413 等） | `-KeepInboundP2P` |
| 客户端和推送通道的系统通知 | `-KeepNotifications` |
| 右键菜单「baidunetdisk」 | `-KeepContextMenu` |
| 附带的 Chrome、Edge 扩展 | `-KeepBrowserExtension` |
| 「打开方式」和「默认应用」里的百度网盘 | `-KeepOpenWith` |
| 开机自启 `BaiduYunGuanjia` | `-KeepAutostart` |
| 「此电脑」里的网盘入口 | `-KeepThisPcEntry` |

## 局限

- 窗口里的广告、会员推销和 AI 入口还在：客户端校验整个 `core.asar`，改一处就登录后反复崩溃。实验选项 `-PatchCoreAsar` 默认关，别用。
- 上传测速、加密遥测、启动时读剪贴板在核心进程里，拦不了。
- 只认 8.2 系列，实测 8.2.1.102；客户端停在当前版本，自带的 Chromium 和 BT 库收不到安全更新。
- 封扩展期间 Chrome 和 Edge 显示「由你的组织管理」，加 `-KeepBrowserExtension` 可以避开。

## 致谢与引用

`BaiduNetdiskDebloat.ps1` 用到的分析方法、引擎和脚本生成器都来自 [app-debloat](https://github.com/SanJerry007/app-debloat)（app-debloat 引擎 1.8.1）。生成的脚本内嵌 app-debloat 引擎（MIT 许可），保留了它的版权声明；本仓库同样采用 MIT 许可。引用本仓库请用 [`CITATION.cff`](CITATION.cff)，里面也引用了 app-debloat。

## 许可

[MIT](LICENSE)。本项目与百度无关，不绕过会员、限速或任何付费功能，只修改你自己电脑上已安装的软件，风险自负。

---

## English

Keeps Baidu Netdisk 8.2 for sign-in, upload, download, browsing, sharing and sync.

- Blocks the updaters, log and crash uploads, the Office add-in, the context menu, autostart, toasts and the inbound BitTorrent port.
- Patches no exe or DLL; uses placeholder files, deny-write folders, firewall rules, the registry and system policy.
- Journals every change and backs up originals; `撤销.cmd` restores them, and a watch task re-applies the blocks at logon and every 6 hours.

### Quick Start

Download `BaiduNetdiskDebloat-v<version>.zip` from [Releases](https://github.com/SanJerry007/baidu-netdisk-debloat/releases), unzip it anywhere and double-click `一键去广告.cmd`. Approve the admin prompt, pick any Keep switch from the table above or press Enter to keep none. Undo with `撤销.cmd`. Command-line use and the ten extra options are in [docs/how-it-works.md](docs/how-it-works.md#用法细节) (Chinese).

### Limitations

In-window ads, VIP upsells and AI entries remain: the client checks the whole `core.asar` and crash-loops after any edit, so `-PatchCoreAsar` stays off. Upload speed tests, encrypted telemetry and the startup clipboard read live in the core process. Only 8.2 is accepted (tested on 8.2.1.102), and the bundled Chromium and BitTorrent library get no security updates. Chrome and Edge show "Managed by your organization" while the extension is blocked.

### Acknowledgements and Citation

The analysis method, the engine and the script generator behind `BaiduNetdiskDebloat.ps1` come from [app-debloat](https://github.com/SanJerry007/app-debloat) (app-debloat engine 1.8.1). The generated script embeds the app-debloat engine (MIT) and keeps its notice; this repo is MIT as well. To cite this repo, use [`CITATION.cff`](CITATION.cff), which also cites app-debloat.

### License

[MIT](LICENSE). Not affiliated with Baidu. It does not bypass VIP, speed limits or any paid feature; it only changes software installed on your own machine.
