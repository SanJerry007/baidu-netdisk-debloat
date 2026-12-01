# baidu-netdisk-debloat

一个脚本让 Windows 版百度网盘 8.2.1.102 只剩网盘本身：上传、下载、浏览、分享照常，自动升级、日志上传、入站 P2P、Office 插件、右键菜单、通知这些网盘用不到的东西，连同它对系统做的改动，默认全部拿掉，不改 exe 和 dll。窗口里的广告这一版还去不掉，原因见[窗口里的广告](#窗口里的广告)。 Debloat Baidu Netdisk 8.2.1.102 on Windows down to the netdisk itself: upload, download, browsing and sharing stay, and the updaters, log upload, inbound P2P, Office add-in, context menu, notifications and the client's other hooks into the system go by default. No exe or DLL is patched. In-window ads are not removed in this release.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform: Windows](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue?style=flat)](#用法)
[![PowerShell 5.1+](https://img.shields.io/badge/PowerShell-5.1%2B-blue?style=flat)](#用法)
[![Tested: Baidu Netdisk 8.2.1.102](https://img.shields.io/badge/Tested-Baidu%20Netdisk%208.2.1.102-green?style=flat)](docs/how-it-works.md)
[![No exe or DLL patching](https://img.shields.io/badge/Exe%20%26%20DLL%20Patching-None-green?style=flat)](docs/how-it-works.md)
[![In-window ads not removed](https://img.shields.io/badge/In--Window%20Ads-Not%20Removed-orange?style=flat)](#窗口里的广告)
[![Auto re-apply](https://img.shields.io/badge/Auto%20Re--Apply-Logon%20%2B%20Every%206h-green?style=flat)](#装成自动模式)
[![Release](https://img.shields.io/github/v/release/SanJerry007/baidu-netdisk-debloat?style=flat)](https://github.com/SanJerry007/baidu-netdisk-debloat/releases)
[![Languages](https://img.shields.io/badge/Languages-%E4%B8%AD%E6%96%87%20%2F%20EN-blue?style=flat)](#english-summary)
[![Last commit](https://img.shields.io/github/last-commit/SanJerry007/baidu-netdisk-debloat?style=flat)](https://github.com/SanJerry007/baidu-netdisk-debloat/commits)
[![Stars](https://img.shields.io/github/stars/SanJerry007/baidu-netdisk-debloat?style=flat)](https://github.com/SanJerry007/baidu-netdisk-debloat/stargazers)

[中文](#baidu-netdisk-debloat) | [English](#english-summary)

---

给 Windows 版百度网盘做减法，规矩只有一条：网盘的核心功能一概不碰，其余默认都拦。核心功能指登录、浏览文件、上传、下载（包括离线下载和客户端里的 BT 下载）和分享链接；同步盘你要用，也照常能用。默认拦掉的除了更新程序、界面热更新、日志和崩溃上传、语音和 OCR 模块，还有它对系统做的改动：开机自启、「此电脑」里的入口、右键菜单、同步盘图标、打开方式、Office 插件、浏览器扩展、推送通知，以及对外敞开的 BT 入站端口。其中有几样确实有人在用，比如右键上传，想留下就加对应的 `-Keep...` 开关，见[保留开关](#保留开关)。

窗口里的广告、会员推销和 AI 入口这一版都还在。改界面包 `core.asar` 能藏掉它们，可实测改动哪怕只有一处，客户端登录后界面进程就反复崩溃，所以这一步做成了实验选项 `-PatchCoreAsar`，默认关，别用，见[窗口里的广告](#窗口里的广告)。

有几项暂时不进默认：一项删了没法还原，其余几项的证据还不够硬，要你自己加选项，见[默认不开的选项](#默认不开的选项)。

不改任何 exe 和 dll，默认也不改任何厂商文件的内容。脚本用到的手段就这几样：把文件或目录换成同名占位（原件先备份），让 `AutoUpdate` 目录对当前用户拒绝写入，加防火墙规则，改注册表、系统策略和一个服务的启动类型。每一步先记日志再动手，除了 `-RemoveStagedUpdate` 删掉的更新包，都能撤销。原理、启动链和测试记录见 [docs/how-it-works.md](docs/how-it-works.md)。

只支持 8.2.1.102 这一个版本，其他版本脚本会拒绝执行，见[版本支持](#版本支持)。还有少数几样去不掉，原因见[去不掉的东西](#去不掉的东西)。

## 会去掉什么

下面全是默认动作，不加任何参数就会执行。最后一列是保留开关，加上它，这一项就不动。

| 功能 | 怎么处理 | 保留开关 |
|---|---|---|
| 客户端自动升级：每次启动约 30 秒后先更新自己，再下载约 800 MB 的强制更新包，下次启动就装上 | `AutoUpdate\Autoupdate.exe` 换成同名空目录，`AutoUpdate` 目录对当前用户拒绝写入 | 无 |
| 传输内核更新程序 `kernelUpdate.exe`，常驻 | 换成同名空目录 | 无 |
| 崩溃转储上传 `crashpad_handler.exe`，带账号标识 | 出站防火墙规则 | 无 |
| 日志上传 `HelpUtility.exe`：启动约 10 分钟后上传客户端日志和登录日志，登录令牌明文写在它的命令行里 | 出站防火墙规则 | 无 |
| Office 插件 `YunOfficeAddin.dll`、`YunOfficeAddin64.dll`：会把自己注册进 Word、Excel、PowerPoint，每次启动 Office 都加载 | 两个 DLL 换成同名空目录 | 无 |
| 语音插件 `module\SpeechSDK` | 目录换成只读空文件，原目录先备份 | `-KeepAiRuntime` |
| 本地 OCR 模型 `module\AiEngine` | 目录换成只读空文件，原目录先备份 | `-KeepAiRuntime` |
| 同步盘的 7 个图标覆盖，抢在别的同步软件前面占掉覆盖槽位 | 删除覆盖标识，CLSID 加入资源管理器黑名单 | `-KeepSyncOverlays` |
| 内置 BT/P2P 引擎的入站端口（TCP/UDP 51413、UDP 8568），厂商的防火墙规则在公用网络上也全部放行 | 给 4 个程序加入站阻止规则 | `-KeepInboundP2P` |
| 界面热更新：客户端启动时会换用下载到 `module\asar` 里的新界面包，不经过安装程序 | 在 `module\BrowserEngine\module\asar` 里放两个同名空目录 `core.asar.new` 和 `core.asar` | 无 |
| 系统通知：客户端自己发的（发送方叫「百度网盘」），和推送通道 BaiduNetdiskService（商店应用）发的 | 关掉这两个发送方的系统通知 | `-KeepNotifications` |
| 右键菜单里的「baidunetdisk」（右键上传） | 隐藏经典菜单项，处理程序加入黑名单 | `-KeepContextMenu` |
| 26 种音视频和 PDF 类型「打开方式」里的百度网盘，「默认应用」里的网盘看图 | 删除对应的注册表项 | `-KeepOpenWith` |
| 开机自动启动：注册表 Run 项 `BaiduYunGuanjia`。设置里的开关会写它，打开同步盘或自动备份时也会顺手写上 | 删掉这一项，每次运行发现就删 | `-KeepAutostart` |
| 「此电脑」里的百度网盘入口：设置里的「在我的电脑中显示网盘」会把它挂上去 | 删掉把它挂进「此电脑」的注册表项，网盘注册的文件夹本身不动 | `-KeepThisPcEntry` |
| 附带的 Chrome、Edge 扩展（能读 cookies、监听网络请求、作用于所有网站） | 浏览器的扩展黑名单策略 | `-KeepBrowserExtension` |

### 暂不进默认的几项

下面几项要你自己加选项才执行。`-RemoveStagedUpdate` 删掉的更新包没法还原；`-BlockGameHosts` 改的是全机共用的 hosts 文件；其余几项的证据还不够硬：在所有动作都生效的状态下，还没实测过一次上传、一次下载再加一次重启，`-StubAdVideos` 还差一次视频预览。等这一步测完，它们就可以转成默认。`-PatchCoreAsar` 不在此列：它实测会让客户端崩溃，找到校验之前一直关着。

| 功能 | 怎么处理 | 选项 |
|---|---|---|
| 已经下载好、等着安装的强制更新包 | 删掉，留一个只读空文件，不备份 | `-RemoveStagedUpdate` |
| SYSTEM 服务 BaiduNetdiskUtility | 启动类型改为禁用 | `-DisableUtilityService` |
| 崩溃报告程序 `BugReport.exe` | 出站防火墙规则 | `-BlockBugReport` |
| 诊断更新程序 `autoDiagnoseUpdate.exe` | 换成同名空目录 | `-BlockDiagnoseUpdater` |
| Office 插件的第二道防线 | Office 策略把三个百度插件设为始终禁用 | `-BlockOfficeAddinPolicy` |
| 通知通道的安装包 `BaiduNetdiskService.Msixbundle` | 换成同名空目录，没法再从它安装 | `-BlockNotifyInstaller` |
| 附带的 AI 包 `sysres\BaiduNetdiskAI.msix` | 换成同名空目录，没法再注册 | `-RemoveAiMsix` |
| 视频播放前的本地贴片广告：`module\BrowserEngine\resources` 里两个以自身 md5 命名的视频，一个随安装包来，一个是后来下载的 | 换成只读空文件，原件先备份 | `-StubAdVideos` |
| 游戏横幅、游戏推荐和游戏中心用的两个域名 `wan.baidu.com`、`gamedelivery.baidu.com` | 写进 hosts，指向 `0.0.0.0` 和 `::` | `-BlockGameHosts` |
| 窗口里的广告（实验，别用：改过以后客户端登录就反复崩溃） | 改界面包 `core.asar` | `-PatchCoreAsar` |

### 副作用

有几项默认动作会改变别的软件和系统的表现，每一项都能用保留开关避开：

- 封扩展用的是浏览器策略，只要策略还在，Chrome 和 Edge 就会显示「由你的组织管理」。不想看到这行字，加 `-KeepBrowserExtension`。
- 百度同步盘的状态图标没了，别的同步软件（比如 Google Drive）的图标能显示出来了。要重启资源管理器或重新登录才生效。用同步盘、想留着图标，加 `-KeepSyncOverlays`。
- 右键菜单里没有「baidunetdisk」了，右键上传跟着没了，客户端里照常能上传。要留着，加 `-KeepContextMenu`。
- 开机不再自动启动客户端，同步盘和自动备份只在你自己打开客户端以后才运行。要开机启动，加 `-KeepAutostart`。
- 网络上的节点连不进内置 BT 引擎，它也就不再给别人做种。BT 和磁力下载会不会因此变慢，还没测过；下载卡住时加 `-KeepInboundP2P`。
- 客户端自己的系统通知和推送通道的通知都关掉了，传输完成的通知多半也一起没了（没实测）。要留着通知，加 `-KeepNotifications`。
- 界面热更新收不到了，厂商推送的界面修复也一起收不到。
- 语音插件和本地 OCR 没了，上传、下载和浏览都用不到它们。要留着，加 `-KeepAiRuntime`。
- 「打开方式」和「默认应用」里没有百度网盘了，现有的默认程序不变，客户端里的看图和视频预览照常能用。要留着，加 `-KeepOpenWith`。

## 窗口里的广告

1.1.0 去不掉窗口里的广告。主窗口里的广告、会员推销、游戏和签到图标、AI 搜索栏、知识库入口和各种红点、弹窗，都还在。

这些东西都是界面包 `core.asar`（Electron 渲染器）按 `pan.baidu.com` 接口返回的内容画出来的。本地没有开关，设置文件是加密的，广告接口和文件列表又用同一个域名，在网络层挡会连网盘一起断，能下手的只有界面包本身。静态分析时没找到任何校验它的地方（fuse 全关、加载器不校验、安装目录里没有它的哈希），脚本于是写好了改它的动作：在 `index.html` 里加一段按类名隐藏广告的样式，再在 `renderer.js`、`31.js`、`38.js` 里改几处只决定显示什么的代码。

2026-11-30 在真机上试了。改过的界面包装上以后，客户端一登录，界面进程 `BaiduNetdiskUnite.exe` 就反复崩溃重启；只改其中一个文件也一样；换回原版，客户端就稳定了。看来客户端会校验整个界面包，只是校验藏在加密存储或原生代码里，还没找到。

所以这一步做成了实验选项 `-PatchCoreAsar`，默认关。**别用它**：在 8.2.1.102 上它会让客户端没法用。真要试，`-Uninstall` 能把界面包逐字节还原（改之前整包备份到 `backup\`）。找到那个校验以前，它不会进默认。

这个选项沿用两条底线，以后转成默认也不变：

- 只改窗口画什么。广告、活动和频道接口照常请求，发给付款、收银台、授权和登录接口的字段一个不动，不解锁会员和付费功能。厂商自带的「商店审核模式」开关能藏掉一半广告，可它会改客户端发出去的请求，所以不用它。
- 改过的文件只留在你的电脑上。仓库里只有脚本，每处改动都由脚本对照你电脑上的原件现做，只认分析过的那一版（按 sha256 比对）。

界面热更新的占位不受影响，照旧是默认动作。客户端启动时，如果 `module\asar` 里有签过名、版本更新的界面包，就用它代替自带的那份。脚本在 `core.asar.new` 和 `core.asar` 这两个位置各放一个同名空目录，加载器改名和验签都会失败，于是退回自带的那份。它堵的是一条绕过安装程序的更新通道，代价是厂商推送的界面修复也收不到。

窗口外面的推销照样能拦：Office 插件、推送通知、右键菜单、打开方式和浏览器扩展都在默认动作里。可选的 `-StubAdVideos` 换掉视频播放前的本地贴片广告，`-BlockGameHosts` 从 hosts 屏蔽两个游戏域名。

## 会保留什么

- 网盘本身：登录、文件列表、上传、下载（包括离线下载和 BT 下载）、分享、同步。主程序 `BaiduNetdisk.exe`、界面 `BaiduNetdiskUnite.exe`（Electron）和传输内核（`baidunetdiskhost.exe` 里加载的 `kernel.dll`）的文件一概不改。默认只给它们加入站阻止规则，加 `-KeepInboundP2P` 就连这个也不加。
- `YunDetectService.exe`：在网页上点下载时，由它把任务交给客户端。它只监听本机 127.0.0.1:10000，它的开机自启项 `BaiduYunDetect` 也不动。
- 内置 BT 引擎：它就在传输内核里，拿掉会连下载一起坏，所以只挡外面连进来的流量。
- 看图和视频预览（ImageViewer、VastPlayer），在客户端里照常能用。
- 本地 `users\` 目录里的设置和登录状态。账号数据本来就在服务器上。

设置里的「开启自动升级」不用管。关掉它没有用，更新程序一分钟内就会把它改回去。脚本的办法是让更新程序本身起不来。

代价：客户端停在 8.2.1.102，它自带的 Chromium（`BaiduNetdiskUnite.exe` 8.2.1.352）和 BT 库（Transmission 4.0.6）都收不到安全更新。服务器现在还接受 8.2.1.102，哪天不接受了，先 `-Uninstall` 让它升级。

## 去不掉的东西

**窗口里的广告。** 主窗口里的广告、会员推销和 AI 入口，1.1.0 一样都去不掉，原因见[窗口里的广告](#窗口里的广告)。下面几样就算以后界面包改得动，也去不掉，或者本来就算不上广告：
- 下载变慢时的 SVIP 加速提示：它跟着服务器的限速走，里面的购买按钮点了才打开付款页。
- 付费引导窗口：点了按钮，或者碰到容量、限速的限制时才弹。
- 屏幕右下角推送卡片里的营销内容：同一个小窗也用来提示备份和传输结果，代码里分不出哪张卡片是营销。
- 登录窗口左边的广告图：它在压缩过的皮肤包 `skin\duiengineskin.zip` 里，脚本没有改压缩包成员的办法；只在没登录时出现。
- 垃圾文件清理工具里非 SVIP 点「快速清理」时弹的「成为SVIP」对话框（点了才弹），视频里「按位置定位」时弹的开通 SVIP 对话框（点了才弹），看图和离线下载窗口里按会员等级出现的推销。
- 首页的几个分区、悬浮窗、桌面快捷上传：客户端设置里自己就能关，见后面的设置表。
- 服务器以后再下发、换了新文件名的贴片广告视频。
- 广告接口的请求本身：脚本不动客户端发出去的请求。

**核心进程里跑的东西。** 下面这些就在主程序或传输内核里，没有能单独拦的地方：
- 启动时读一次剪贴板，取出搜索广告的点击编号（`semclickid=`）上报，再把这一段从剪贴板里删掉写回。
- 上传测速，一次约 115 MB，配置的间隔是 12 小时。
- 加密的遥测队列和内核统计。
- BT 引擎向路由器申请 UPnP、NAT-PMP 端口映射。默认的入站阻止规则挡得住连进来的流量，挡不住这个出站请求，只有路由器能拒绝。
- `%USERPROFILE%\Documents\BaiduNetdiskTmp` 里不断堆积的临时文件（主要是 `*.tmp.node`，两天能攒到五六十 MB）。

**只能在客户端里自己改的设置。** 这些设置存在加密文件里或者账号里，脚本改不到。路径按 8.2.1.102 的界面整理：

| 设置 | 位置 | 建议 |
|---|---|---|
| 启动后关联BT种子文件 | 设置 > 启动设置 > 启动后关联BT种子文件 | 关 |
| 显示悬浮窗 | 设置 > 启动设置 > 显示悬浮窗 | 关 |
| 截图快捷键（全局热键） | 设置 > 启动设置 > 截图快捷键 | 关 |
| 设置「智能看图」为系统图片默认查看方式 | 设置 > 启动设置；每次更新后的引导页里也默认勾着 | 取消勾选 |
| 快捷上传插件、网盘运行时启动插件 | 设置 > 快捷上传 | 关 |
| 自动识别剪切板里的链接 | 设置 > 通知设置 > 其他提示 | 关 |
| 订阅更新弹窗提醒 | 设置 > 通知设置 > 其他提示 | 关 |
| 商品推荐 | 设置 > 隐私设置 > 商品推荐 | 关 |
| 智能化功能授权 | 设置 > 隐私设置 > 智能化功能授权 | 关 |
| 智能问答（用 AI 总结文件内容） | 设置 > 智能问答 | 关 |
| 云一朵（AI 助手） | 设置 > 云一朵设置 | 关 |
| 首页推荐卡片 | 设置 > 展示设置 | 少留几类 |
| 系统兼容模式 | 设置 > 系统设置 > 系统兼容模式 | 别勾，它会改系统电源计划里的处理器加速模式 |
| 下载加速 | 传输列表 > 下载加速 | 别开，它会把你的上传带宽借给别人（P2P 上传共享） |

## 用法

需要 Windows PowerShell 5.1 或更新的版本，执行时要有管理员权限。从 [Releases](https://github.com/SanJerry007/baidu-netdisk-debloat/releases) 下载 `BaiduNetdiskDebloat.ps1`，或者克隆本仓库。

动手前先在托盘图标上右键，退出百度网盘。客户端开着时，有几项会因为文件被占用推迟到下一次运行。

```powershell
# 演练：只列出会改什么，不需要管理员权限
powershell -ExecutionPolicy Bypass -File .\BaiduNetdiskDebloat.ps1

# 执行一次（在管理员 PowerShell 里）
powershell -ExecutionPolicy Bypass -File .\BaiduNetdiskDebloat.ps1 -Apply

# 执行，并在每次登录和每 6 小时自动重做（在管理员 PowerShell 里）
powershell -ExecutionPolicy Bypass -File .\BaiduNetdiskDebloat.ps1 -Install

# 开关直接加在后面：留着右键上传和同步盘图标，另外删掉已经下好的更新包
powershell -ExecutionPolicy Bypass -File .\BaiduNetdiskDebloat.ps1 -Install -KeepContextMenu -KeepSyncOverlays -RemoveStagedUpdate
```

演练会打印找到的安装目录和找法、通过了哪项厂商校验、完整的改动计划，最后列出没加的开关：保留开关会留下哪些动作，选项会启用哪些动作，各自的证据等级。`-Apply` 照着这份计划执行。脚本可以反复跑，已经处理过的项显示 `SKIP`。

退出码：`0` 正常；`1` 有步骤失败，或者 `-Uninstall` 没能全部还原；`2` 开始前就拒绝了（同时给了几个模式、没有管理员权限、没装百度网盘、厂商校验没过、版本不支持），什么都没改。

建议的顺序：先演练；再 `-Apply`；启动客户端，确认能登录、能看到文件列表，上传和下载各试一次；最后用同样的选项跑 `-Install`。

客户端如果已经提示过更新，强制更新包可能已经下好，下次启动就会装上。先跑完脚本再启动客户端；想顺手删掉这个包，加 `-RemoveStagedUpdate`。

### 保留开关

不加开关时，所有默认动作都会执行。想留下哪样，就加哪个：

- `-KeepAiRuntime`：留着语音插件 `module\SpeechSDK`（插件 1004）和本地 OCR 目录 `module\AiEngine`（onnxruntime 和 OCR 模型）。默认会把这两个目录换成只读空文件，原目录先备份。
- `-KeepSyncOverlays`：留着同步盘的 7 个图标覆盖标识（64 位和 32 位注册表视图）。默认会删掉它们，CLSID 加入黑名单，把覆盖槽位还给其他同步软件，重启资源管理器或重新登录后生效。
- `-KeepInboundP2P`：留着 `BaiduNetdisk.exe`、`BaiduNetdiskRender.exe`、`baidunetdiskhost.exe`、`BaiduNetdiskUnite.exe` 的入站连接。默认会给这 4 个程序加入站阻止规则，盖过厂商的全放行规则，网络上的人连不进内置 BT/P2P 引擎；出站传输和本机回环不受影响。
- `-KeepNotifications`：留着客户端自己的系统通知（发送方「百度网盘」）和商店应用 BaiduNetdiskService（推送和通知通道）的系统通知。默认两个都关掉，传输完成的通知多半也一起没了。已经装上的应用不删，想删去 Windows 的「设置 > 应用」。
- `-KeepContextMenu`：留着右键菜单里的「baidunetdisk」（右键上传）。默认会给经典菜单项加 `LegacyDisable`，把处理程序 `{499C8928-90D7-411D-8DBD-E35B92529123}` 加入黑名单；Windows 11 顶层菜单里那一项能不能一起藏掉还没测过。
- `-KeepBrowserExtension`：不封附带扩展 `lfkkoabmfeaefiddnpbjeiofkmkpogim`。默认会用 Chrome、Edge 的 `ExtensionInstallBlocklist` 机器策略封掉它，用最小的空闲编号，不覆盖已有的值；它的侧载注册表项在每次运行时发现就删（装成自动模式后是登录时和每 6 小时）。策略存在期间，两个浏览器都会显示「由你的组织管理」。
- `-KeepOpenWith`：留着 26 种音视频和 PDF 类型「打开方式」里的百度网盘，以及「默认应用」里的网盘看图。默认会删掉这些项。它们只属于百度，删掉以后现有的默认程序不变。
- `-KeepAutostart`：留着开机自启，也就是 `HKCU\...\CurrentVersion\Run` 下的 `BaiduYunGuanjia`。默认每次运行发现它就删（装成自动模式后是登录时和每 6 小时），设置里的开关、同步盘或自动备份把它写回来，下一次运行又会删掉；写回来之后不到 6 小时就重新登录的话，那次还可能启动一次。网页下载接力用的 `BaiduYunDetect` 不动。
- `-KeepThisPcEntry`：留着「此电脑」里的百度网盘入口。默认每次运行都会删掉把它挂进「此电脑」的注册表项（`MyComputer\NameSpace` 或 `Desktop\NameSpace` 下的 `{679F137C-3162-45da-BE3C-2F9C3D093F64}`），设置里开着也不显示；网盘注册的文件夹本身不动。新开的资源管理器窗口才看得出变化。

### 默认不开的选项

这几项按需加在命令后面：

- `-RemoveStagedUpdate`：删掉已经下好、等着安装的强制更新包 `AutoUpdate\Download\MainApp`（约 800 MB），留一个只读空文件。更新包不备份，`-Uninstall` 只能删掉占位文件，更新程序回来后会重新下载，所以它不进默认。默认动作已经让更新程序起不来，这个选项只是腾出磁盘空间。
- `-DisableUtilityService`：禁用 SYSTEM 服务 BaiduNetdiskUtility。它的程序文件在用户可写的目录里，普通用户就能启动它。禁用后上传下载是否完全正常还没测过。
- `-BlockBugReport`：给崩溃报告程序 `BugReport.exe` 加出站阻止规则。没见过它启动或上传。
- `-BlockDiagnoseUpdater`：`autoDiagnoseUpdate.exe` 换成同名空目录。没见过它启动，属于预防。
- `-BlockOfficeAddinPolicy`：在 Word、Excel、PowerPoint 的用户策略 `Resiliency\AddinList` 里把三个百度插件设为始终禁用（Office 16.0），别处的副本把自己注册进去也加载不了。这是 Office 文档写的行为，没有实测。
- `-BlockNotifyInstaller`：安装目录里通知通道的安装包 `BaiduNetdiskService.Msixbundle` 换成同名空目录，没法再从它安装。没见过客户端从它安装。
- `-RemoveAiMsix`：附带的 AI 包 `sysres\BaiduNetdiskAI.msix`（看图程序调用 Windows 本地 AI 模型用的身份）换成同名空目录，没法再注册。没见过谁去注册它。
- `-StubAdVideos`：把两个本地贴片广告视频换成只读空文件，原件先备份。随安装包来的那个，文件名紧挨着视频播放器取广告路径的字符串（推断）；另一个是同类的下载件（假设）。播放器可能会校验文件名里的 md5，所以视频预览也许要等广告超时才开始播。服务器以后换新文件名下发的广告视频管不到。
- `-BlockGameHosts`：在 hosts 里屏蔽 `wan.baidu.com` 和 `gamedelivery.baidu.com`，游戏图标已经藏了，这是第二道防线。hosts 是全机共用的，这台电脑上所有浏览器都打不开百度的游戏站；安全软件可能会报 hosts 被改；开着系统代理时它会被绕过。
- `-PatchCoreAsar`：实验选项，别用。改界面包 `core.asar` 来藏窗口里的广告，可在 8.2.1.102 上，界面包哪怕只改一处，客户端登录后 `BaiduNetdiskUnite.exe` 就反复崩溃，换回原版才稳定。找到客户端校验界面包的地方之前，它一直关着。已经用了的话，跑 `-Uninstall` 把界面包还原。

### 其他参数

- `-InstallRoot <路径>`：不自动查找，直接用这个安装目录。它照样要通过文件和签名校验。
- `-Force`：版本不在支持列表里也照样执行。没人测过，不建议用。
- `-IgnoreUninspectable <进程名>`：检查模块占用时，跳过这些无法检查的进程。只管这一次运行。
- `-Auto`：计划任务专用，不用手动跑。

## 装成自动模式

`-Install` 先执行一遍。全部成功才继续：把脚本和这次用的选项复制到 `%ProgramData%\AppDebloat\baidunetdisk`（只有管理员能改），再注册计划任务 `BaiduNetdiskDebloat-Watch`，每次登录和每 6 小时以你的身份、管理员权限、无窗口地跑一次 `-Auto`。有任何一步失败就不注册，并说明原因。

`-Auto` 只重做拦截类的动作。什么都没变时全是 `SKIP`；占位被删了、拒绝写入项被去掉了、服务被改回来了，它就补回去。最近一次运行的完整输出在 `auto.log`（每次覆盖），每次运行追加一行摘要到 `history.log`，都在 `%ProgramData%\AppDebloat\baidunetdisk`。看结果以 `history.log` 里的 `failure(s)` 数为准，任务计划程序里的「上次运行结果」不反映失败。

发现装的不是 8.2.1.102 时，`-Auto` 什么都不改，在 `history.log` 里记一行就退出。

想换开关，带上新的开关重新跑一次 `-Install`。开关只决定这次拦哪些，已经生效的改动不会因此撤掉：右键菜单已经藏了，再加 `-KeepContextMenu` 跑 `-Install`，它也回不来。想把拦掉的东西要回来，先 `-Uninstall`，再带上保留开关 `-Install`，两步之间别启动客户端。

从 1.0.0 升级：1.0.0 的 `-RemoveOverlays`、`-HideContextMenu` 这类选项在 1.1.0 里没有了，对应的动作现在是默认。命令里还带着旧选项名，脚本会直接报错退出，什么都不改。下载 1.1.0 后按新的开关重新跑一次 `-Install`，它会换掉上次存下的选项。

脚本不会从网上自动更新自己，让一个管理员权限的任务执行网上下载的代码风险太大。新版本发布后，下载下来重新跑一次 `-Install` 即可。

## 撤销

```powershell
# 删掉计划任务，按日志倒序还原所有改动（在管理员 PowerShell 里）
powershell -ExecutionPolicy Bypass -File .\BaiduNetdiskDebloat.ps1 -Uninstall
```

- 只还原那些现在还是脚本写的样子的项。被别的东西改过的标成 `CONFLICT`，不动。
- 有 `WARN`、`CONFLICT` 或失败时，日志和状态目录都留着，退出码 `1`，处理完再跑一次。全部还原后，状态目录会被删掉。
- `-RemoveStagedUpdate` 留下的只读空文件会被删掉，但更新包没有备份，还原不了。撤销结束时它会列在「只能覆盖重装找回」的文件里；不用重装，更新程序回来后会重新下载。
- 还原后启动客户端，更新程序会照常升级。也可以直接用官方安装包覆盖安装。

## 安全

- 不改任何 exe 和 dll，不解锁会员和付费功能，发给登录、付款、收银台和授权接口的字段一个都不动，不碰限速和本地设置。默认不用 IFEO、hosts、Defender，也不改全机的网络策略；hosts 只在加了 `-BlockGameHosts` 时才写。
- 默认不改厂商文件的内容，只整个换成占位。实验选项 `-PatchCoreAsar` 改的界面包只留在你的电脑上：仓库里只有脚本，每处改动都由脚本对照你电脑上的原件现做，只认分析过的那一版。
- 文件改动只在百度网盘自己的安装目录里，`-BlockGameHosts` 写的 hosts 文件除外。注册表只动百度自己的项，外加资源管理器黑名单（`Shell Extensions\Blocked`）以及 Office、浏览器策略里指向百度插件和扩展的几个值。
- 每个改动先写进日志 `journal.jsonl`，记下原来的状态和要写的状态，然后才动手。
- 被换掉的文件和目录先备份到 `backup\`（`-RemoveStagedUpdate` 删掉的更新包除外），删掉的注册表项导出到 `regkeys\`，都在 `%ProgramData%\AppDebloat\baidunetdisk`。
- 防火墙规则都放在 `AppDebloat-baidunetdisk` 组里。撤销时按组、程序和方向匹配，只删自己加的。

## 版本支持

只支持 8.2.1.102。脚本从 `BaiduNetdisk.exe` 的文件版本和卸载信息读版本号，不在支持列表里就拒绝 `-Apply`、`-Install`、`-Auto`，退出码 `2`，什么都不改。演练照样能跑。

只认一个版本，是因为文件名、组件和回装方式都会随版本变。拿 8.2.1.102 的分析去改别的版本，可能拦错东西，也可能拦不住。`-Force` 能强行执行，后果自负。

其他版本可以用 [app-debloat](https://github.com/SanJerry007/app-debloat) 重新分析，生成对应版本的脚本。

安装目录通过卸载信息、环境变量 `BAIDUNETDISK_ROOT` 或默认位置 `%APPDATA%\baidu\BaiduNetdisk` 查找。找到的目录里必须有 `BaiduNetdisk.exe` 和 `module\BrowserEngine\BaiduNetdiskUnite.exe`，`BaiduNetdisk.exe` 的签名必须属于北京度友科技（Beijing Duyou Science and Technology）。

## 常见问题

**百度网盘怎么关闭自动更新？设置里关了为什么还会升级？** 设置里的「开启自动升级」对应 `AutoUpdate\config.ini` 里的 `IsAutoUpdate`，更新程序会自己把 0 改回 1，然后照样下载强制更新包。脚本让更新程序本身起不来：`Autoupdate.exe` 和 `kernelUpdate.exe` 换成同名空目录，`AutoUpdate` 目录拒绝写入，它也没法把自己写回来。

**能去掉百度网盘里的广告吗？** 窗口里的暂时不能。它们由界面包 `core.asar` 画出来，改界面包能藏掉，可客户端会校验整个界面包，改过就在登录后反复崩溃，见[窗口里的广告](#窗口里的广告)。窗口外面的 Office 插件、推送通知、右键菜单、打开方式、浏览器扩展默认都拿掉了。

**会影响上传下载吗？** 传输内核原样保留。默认动作里和传输沾边的只有入站阻止规则：网络上的节点连不进 BT 引擎，BT 下载少了主动连进来的节点，速度可能受影响，这一点没测过。BT 或磁力下载卡住时，加 `-KeepInboundP2P`。另外，早先在更新程序、日志和崩溃上传、语音和 OCR、Office 插件这几项生效时测过，登录和文件列表都正常；2026-11-30 在真机上，界面包保持原版时，客户端登录后稳定运行；1.1.0 的默认动作生效以后，上传和下载还没试过，装好后建议各试一次。

**`HelpUtility.exe` 是什么，能删吗？** 客户端启动约 10 分钟后会连着启动它好几次，上传旧的客户端日志和登录日志，登录令牌（BDUSS、stoken）明文写在它的命令行里。脚本默认给它加出站防火墙规则，程序还在，只是连不上网。它可能也负责帮助和反馈页的上传，那部分会一起失效。

**51413 端口是什么？** 传输内核里带了一个完整的 BT 引擎（Transmission 4.0.6），每次启动都在所有网卡上监听 TCP/UDP 51413，跑 DHT 和本地节点发现，还会向路由器申请端口映射。厂商装的 4 条防火墙规则对所有端口、所有网络类型放行入站，公用网络也不例外。脚本默认用阻止规则把它们盖过去；想让别人连进来，加 `-KeepInboundP2P`。

**资源管理器里别的同步软件的状态图标不见了？** 资源管理器只加载按名字排序的前 15 个图标覆盖，扣掉系统自用的，留给软件的大约 11 个。百度网盘注册了 7 个，名字前加了 6 个空格，排序时挤到前面，排在后面的同步软件（比如 Google Drive）的图标就显示不出来了。脚本默认删掉这 7 个，重启资源管理器后生效。用百度同步盘、想留着它的状态图标，加 `-KeepSyncOverlays`。

**右键菜单里的 baidunetdisk 怎么去掉？** 默认就藏了。经典菜单里的那一项会隐藏；Windows 11 顶层菜单里的那一项能不能一起藏掉还没测过。想留着右键上传，加 `-KeepContextMenu`。

**为什么 Chrome 和 Edge 显示「由你的组织管理」？** 脚本默认用浏览器策略封掉百度附带的扩展，只要策略里有值，浏览器就会显示这行字。策略里只写了这一个扩展，别的扩展照常用。不想看到这行字，加 `-KeepBrowserExtension`；已经装过的话，先 `-Uninstall`，再带上它 `-Install`。

**我的百度网盘已经升级到新版本了怎么办？** 脚本会拒绝执行，什么都不改。用 [app-debloat](https://github.com/SanJerry007/app-debloat) 对你的版本重新分析，生成对应的脚本。

**会不会把网盘弄坏？** 脚本不改 exe 和 dll，每一步都先记日志，被换掉的文件先备份（`-RemoveStagedUpdate` 删掉的更新包除外），`-Uninstall` 能还原。默认动作不改界面包；会让客户端崩溃的只有实验选项 `-PatchCoreAsar`，别加它。先不加参数演练一次，看清会改什么再执行。

搜索关键词：百度网盘 关闭自动更新、百度网盘 强制更新、百度网盘 精简、百度网盘 纯净、百度网盘 右键菜单、百度网盘 同步盘图标、百度网盘 开机自启、百度网盘 此电脑、百度网盘 51413 端口、HelpUtility.exe、kernelUpdate.exe、AutoUpdate.exe、YunOfficeAddin、BaiduNetdiskUtility、Baidu Netdisk debloat、disable auto update、block telemetry。

## 相关仓库

- [sogou-ime-debloat](https://github.com/SanJerry007/sogou-ime-debloat)：搜狗输入法的同类脚本，做法相同。
- [app-debloat](https://github.com/SanJerry007/app-debloat)：生成本脚本的 Claude Code skill，可以对其他版本或其他软件重新做一遍分析。

## 说明

- 本项目与百度、北京度友科技无关。脚本只修改你自己电脑上已安装的软件。
- 不绕过会员、限速或任何付费功能。
- 仅供在自己的电脑上个人使用。
- 风险自负。

---

## English Summary

A PowerShell script for Baidu Netdisk (百度网盘) 8.2.1.102 on Windows that keeps the netdisk itself and blocks everything else that can be blocked safely, without patching any exe or DLL. Kept: sign-in, browsing files, upload, download (offline and in-client BitTorrent downloads included), share links and sync. Blocked by default: the client updater and the transfer-kernel updater (same-named empty directories plus a write-deny entry on the `AutoUpdate` folder, because the updater rewrites the in-app auto-update switch itself), the crash-dump and log uploads (`crashpad_handler.exe`, and `HelpUtility.exe`, which carries the session token on its command line), the Office add-in, the voice plugin and the local OCR runtime, the seven sync-space overlay handlers that push other sync clients' icons out of Explorer's overlay limit, inbound access to the built-in BitTorrent engine (TCP/UDP 51413, exposed by the vendor's allow-all inbound rules), the push channel's toasts, the "baidunetdisk" right-click entry, the Open With and Default Apps entries, the autostart Run value `BaiduYunGuanjia`, the This PC entry, and the bundled browser extension (blocked by Chrome and Edge policy).

In-window ads are not removed in 1.1.0. The ads, upsells and AI entry points in the main window are drawn by the UI bundle `core.asar` from `pan.baidu.com` data, and static analysis found no check of that bundle (all Electron fuses off, the loader does not check it, no stored hash), so the script carries an edit of it: one `<style>` block in `index.html` that hides the ad elements by class name and a few display-only changes in `renderer.js`, `31.js` and `38.js`. A live test on 2026-11-30 showed that any edit to `core.asar`, even of a single entry, makes `BaiduNetdiskUnite.exe` crash-loop after sign-in, while the original archive is stable; the client appears to check the whole archive somewhere in its encrypted stores or native code. That edit is therefore the experimental option `-PatchCoreAsar`, off by default; do not use it on 8.2.1.102 (`-Uninstall` restores the archive byte for byte). If it is ever made a default it keeps two limits: it never unlocks paid or VIP features or changes anything the client sends to payment, cashier, license or login endpoints, and modified vendor files never leave your machine. Still a default: two placeholder directories in `module\BrowserEngine\module\asar` that stop signed UI hot updates from replacing the bundle outside the installer, and turning off the client's own toasts (AppUserModelID `百度网盘`) along with the push channel's.

Keep switches each keep one feature: `-KeepAiRuntime`, `-KeepSyncOverlays`, `-KeepInboundP2P`, `-KeepNotifications`, `-KeepContextMenu`, `-KeepBrowserExtension`, `-KeepOpenWith`, `-KeepAutostart` and `-KeepThisPcEntry`. Side effects of the defaults: Chrome and Edge show "Managed by your organization" while the policy exists, Baidu's sync-space status icons disappear after an Explorer restart, right-click upload goes away, the client no longer starts at sign-in (so the sync space and auto-backup run only while you have it open), the BitTorrent engine no longer seeds to peers that connect in (BT and magnet download speed with the block is untested), transfer-complete toasts likely go too, Baidu Netdisk leaves the Open With and Default Apps lists, and vendor UI fixes stop arriving through hot updates. Ten options stay off by default: `-RemoveStagedUpdate` (it cannot be undone), `-BlockGameHosts` (a machine-wide hosts edit for `wan.baidu.com` and `gamedelivery.baidu.com`) and, until a real upload, download and reboot have passed with them applied, `-DisableUtilityService`, `-BlockBugReport`, `-BlockDiagnoseUpdater`, `-BlockOfficeAddinPolicy`, `-BlockNotifyInstaller`, `-RemoveAiMsix` and `-StubAdVideos` (empty stubs for the two local pre-roll ad videos), plus the experimental `-PatchCoreAsar` described above.

Run `BaiduNetdiskDebloat.ps1` with no switch for a dry run, then `-Apply` from an elevated PowerShell. `-Install` applies, copies the script and your switches to the admin-only `%ProgramData%\AppDebloat\baidunetdisk` and registers the task `BaiduNetdiskDebloat-Watch`, which re-asserts the blocking actions at every logon and every 6 hours; check `history.log` there for the result. A Keep switch does not undo a block that is already in place: run `-Uninstall`, then `-Install` with the switch. Every change is journaled before it is made and originals are backed up (except the staged update package that `-RemoveStagedUpdate` deletes), so `-Uninstall` replays the journal in reverse and restores only what still looks the way the script left it.

What it cannot remove: the in-window ads (see above), and even with an editable UI bundle the SVIP speed-up tip on slow downloads and pay-guide windows (tied to server quotas or opened by a click), marketing cards in the bottom-right notification window (it also carries backup and transfer cards), the ad panel of the sign-in window (inside the compressed skin archive), the Become-SVIP dialog of the junk-file cleanup tool (opened by a click), a few tier upsells in secondary windows, and ad videos the server sends later under new names. Several settings live in encrypted files or on the account, so you change them in the client (see the settings table above). Only version 8.2.1.102 is supported; `-Apply`, `-Install` and `-Auto` refuse any other version (exit code 2). For another version, regenerate the script with [app-debloat](https://github.com/SanJerry007/app-debloat). Freezing the client also means no security updates for its embedded Chromium and Transmission. Not affiliated with Baidu or Beijing Duyou Science and Technology.
