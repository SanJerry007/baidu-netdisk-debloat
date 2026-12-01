# 百度网盘 8.2.1.102 的启动链和回装路径

以下结论来自对 8.2.1.102 版的静态分析（导入表、字符串、`app.asar` 和 `core.asar` 里的脚本、DLL 自带的注册脚本），以及在一台装好的机器上做的观察：进程启动记录、模块列表、网络连接、文件变化和客户端自己的日志。路径和行为只对这个版本成立。

## 先说结论

客户端没有真正管用的本地开关。设置里的「自动升级」会被更新程序自己改回去；广告和 AI 入口由服务器下发、界面直接画；用户设置是加密存储的。界面包 `core.asar` 静态分析时没找到校验，可真机上改它一处，客户端登录后就反复崩溃，所以窗口里的广告这一版还去不掉，见[窗口里的广告为什么还在](#窗口里的广告为什么还在)。

会把东西装回来的主要是两个更新程序。安装目录在 `%APPDATA%` 下面，用户自己就能写，所以它们都以普通用户身份运行，不弹 UAC：
- `AutoUpdate\Autoupdate.exe`：客户端启动约 30 秒后运行，先更新自己，再下载强制更新包，下次启动客户端就装上。
- `kernelUpdate.exe`：传输内核启动时拉起，常驻，负责更新 `kernel.dll`。

脚本因此不去找开关，直接让这两个程序起不来，再让 `AutoUpdate` 目录写不进去。这样用不着改任何 exe 和 dll。

## 启动链

```
BaiduNetdisk.exe（主程序）
├─ YunDetectService.exe            网页下载接力，监听 127.0.0.1:10000，客户端退出后仍在        [保留]
├─ module\BrowserEngine\BaiduNetdiskUnite.exe（Electron 主窗口，app.asar / core.asar）        [保留]
│  │  广告位、会员推销、AI 侧栏都在这里画，内容来自 pan.baidu.com 的接口                     [保留；-PatchCoreAsar 实验，会崩]
│  │  界面热更新：module\asar\core.asar.new 验签通过就替换自带的界面包                      [默认占位]
│  ├─ baidunetdiskhost.exe --plugin_id=3      视频播放 vastplayer.dll                          [保留]
│  ├─ baidunetdiskhost.exe --plugin_id=1000   传输内核 kernel.dll、netbase.dll                 [保留]
│  │  ├─ 内置 BT 引擎 Transmission 4.0.6：TCP/UDP 51413、DHT、本地节点发现、UPnP/NAT-PMP     [默认拦入站，-KeepInboundP2P 保留]
│  │  ├─ P2P 上传共享（界面里叫「下载加速」）：UDP 8568，开关默认关
│  │  ├─ 上传测速：一次约 115 MB，配置间隔 12 小时                                           [拦不了]
│  │  └─ kernelUpdate.exe（getlatestversion，常驻）                                          [默认拦]
│  ├─ baidunetdiskhost.exe --plugin_id=1004   语音 module\SpeechSDK                            [默认拦，-KeepAiRuntime 保留]
│  └─ 每个插件宿主 → crashpad_handler.exe   上传崩溃转储，带账号标识                         [默认断网]
├─ 启动约 30 秒后：AutoUpdate\Autoupdate.exe -client_info ...                                   [默认拦]
│     先把自己换成新版（旧文件留成 Autoupdate.exe.old），再把强制完整包下到 AutoUpdate\Download\MainApp
├─ 启动约 10 分钟后：HelpUtility.exe -cmd report_log（33 秒里启动 8 次）                        [默认断网]
│     上传客户端日志和登录日志，命令行里带着 -bduss、-netdiskstoken
├─ 出异常时：BugReport.exe                                                                     [-BlockBugReport]
├─ 启动时：一个几秒就退出的 explorer.exe 子进程；商店应用 BaiduNetdiskService 随后运行          [未确认]
└─ 按路径登记：YunOfficeAddin.dll / YunOfficeAddin64.dll                                      [默认拦]
      自带注册脚本，写 HKCU\Software\Microsoft\Office\{Word,Excel,PowerPoint}\Addins，LoadBehavior 3，也写 WPS

explorer.exe（以及其他程序的打开、保存对话框）
└─ YunShellExtV164.dll：右键菜单「baidunetdisk」、同步盘的 7 个图标覆盖、同步盘命名空间     [菜单和覆盖默认拦]

BaiduNetdiskUtility 服务（SYSTEM，按需启动）                                                   [-DisableUtilityService]
└─ YunUtilityService.exe：程序文件在用户可写的安装目录里，普通用户就能启动这个服务

autoDiagnose.dll → autoDiagnoseUpdate.exe、ServiceAssistans.exe                                [-BlockDiagnoseUpdater]
   只在字符串里出现，长时间监控里一次都没启动过
```

默认动作生效后，常驻进程从 17 个降到 14 个：少了 `kernelUpdate.exe`、语音插件宿主和它带的那个 `crashpad_handler.exe`。这 14 个进程在开着主窗口空闲时，工作集合计约 1.1 到 1.2 GB。加 `-KeepAiRuntime` 时，语音插件宿主和它的 `crashpad_handler.exe` 会留着。

## 真正的闸门

**自动升级开关不是闸门。** 设置里的「开启自动升级」对应 `AutoUpdate\config.ini` 的 `[AutoUpdate] IsAutoUpdate`。把它设成 0 以后，更新程序一分钟内就改回 1，照样下载。服务器在内核配置里也下发了 `open_auto_update=1`。

**更新不需要 UAC。** 安装目录是 `%APPDATA%\baidu\BaiduNetdisk`，在用户自己的配置文件里。更新程序以普通用户身份运行，能直接改写自己，再下载约 805 MB 的强制完整包（服务器把它标成 `level="force"`），下次启动客户端时装上。服务器目前还接受 8.2.1.102。

**广告和 AI 入口没有本地开关。** 它们由 Electron 渲染器按 `pan.baidu.com` 接口返回的内容画出来。界面里除了 `pan.baidu.com` 和百度的 CDN（`bdstatic`、`bcebos`），只有游戏功能用到单独的域名（`wan.baidu.com`、`gamedelivery.baidu.com`），所以在 hosts 或 DNS 里屏蔽广告接口会连核心功能一起断。能下手的只有界面包本身，而它改不得，见下文。用户设置存在 `module\BrowserEngine\users\<编号>\PersonalSetting.xml`，是加密的；注册表里只有安装目录、版本和渠道。内核的网络参数（`upnp_on`、`enable_dht`、上传测速等）由服务器下发，加密缓存在 `%APPDATA%\BaiduYunKernel\Config\kernelb.cfg`。

**Office 插件谁也不依赖。** 安装目录下 320 个 PE 文件，没有一个在导入表或延迟导入表里引用 `YunOfficeAddin(64).dll`，只有 `BaiduNetdisk.exe` 把这两个文件名当字符串存着，用来按路径注册。所以把它们换成同名空目录后，客户端照常启动，Office 也照常运行，只是这个插件注册不进去了。

**Office 策略是第二道防线。** 在 `HKCU\Software\Policies\Microsoft\Office\16.0\<程序>\Resiliency\AddinList` 下，以插件名为值名、数据写 `"0"`，按 Office 的文档，这个插件会一直处于禁用状态，就算它把自己注册进去也一样。这是文档描述的行为，没有实测，所以做成选项 `-BlockOfficeAddinPolicy`。

## 回装路径和对应的堵法

| 回装路径 | 谁、什么时候 | 堵法 | 验证情况 |
|---|---|---|---|
| 客户端更新程序：先更新自己，再下载强制完整包 | 普通用户身份，每次启动约 30 秒后 | `Autoupdate.exe` 换成同名空目录；`AutoUpdate` 目录对当前用户拒绝写入（写数据、追加、写扩展属性、写属性，子目录和文件继承）；`-RemoveStagedUpdate` 删掉已下载的包 | 重启后、连续运行两天半、21 分钟监控里都没再启动，`AutoUpdate` 下没有任何文件变化 |
| 旧更新程序 `Autoupdate.exe.old` 被改回原名 | 厂商更新时的改名 | 同一条拒绝写入 | 以普通用户身份改名、复制、新建都被拒 |
| 传输内核更新程序 | 普通用户身份，内核插件启动时 | `kernelUpdate.exe` 换成同名空目录 | 处理后每次启动都没再出现 |
| BaiduNetdiskUtility 服务（推测会安装或修复组件） | SYSTEM，按需启动 | `-DisableUtilityService`，只禁用，不删除 | 禁用状态在重启后保持 |
| 普通进程删掉占位，或者去掉拒绝写入项 | 任何以你身份运行的程序都做得到：继承来的完全控制里包含删除和修改权限 | 计划任务在登录时和每 6 小时重做 | 拒绝写入项被去掉后，下一次运行把它和占位一起补了回来 |
| Office 插件自注册 | `BaiduNetdisk.exe` 按路径注册 | 两个 DLL 换成同名空目录；`-BlockOfficeAddinPolicy` 再加一道策略 | 处理后客户端正常启动 |
| 浏览器扩展侧载 | 用户在客户端弹窗里点了同意 | 默认用浏览器策略封掉（`-KeepBrowserExtension` 保留） | 没有触发过这个弹窗 |
| 通知服务从附带的 `BaiduNetdiskService.Msixbundle` 安装 | 没观察到 | `-BlockNotifyInstaller` 占住安装包 | 假设 |
| AI 包 `sysres\BaiduNetdiskAI.msix` 被注册 | 没观察到 | `-RemoveAiMsix` | 假设 |
| 图标覆盖、右键菜单、打开方式被重新注册 | 修复、重装或更新时（没观察到） | 默认动作，计划任务重做 | 没触发过 |
| 开机自启、「此电脑」入口被重新打开 | 设置里的开关；同步盘和自动备份会顺手打开开机自启 | 默认动作，计划任务重做 | 没触发过 |
| 同步盘助手（商店应用 DesktopSyncClient）被重装 | 假设 | 不处理，保留 | 未确认 |
| 界面热更新：`module\asar\core.asar.new` 改名成 `core.asar`，验签通过、版本更新就代替自带的界面包 | 客户端启动时；下载渠道是活的，2026-11-21 下来过一个 `video_player.asar.new` | 在两个位置各放一个同名空目录，加载器的改名和验签都失败，退回自带的那份 | 用加载器的同一段代码在测试目录里跑过：不改名、不通过验签 |
| 原版 `core.asar` 被写回（重装、修复） | 安装程序 | 只在加了实验选项 `-PatchCoreAsar` 时才管：计划任务发现是分析过的原版，就重新改一遍；别的版本一律不动，在 `history.log` 里记失败。默认不改界面包，也就不用管 | 未触发 |
| 你自己重新运行官方安装包 | 你 | 版本没变：计划任务在下次登录或 6 小时内重做。版本变了：脚本停手，记一行日志 | 未触发 |

## 跨软件的劫持

除了自己的进程，百度网盘还往系统和别的软件里伸手。下面是逐项排查找到的东西和脚本的处理方式。这些改动网盘的核心功能都用不到，所以默认都拦；除了 Office 插件，默认拦的每一样都配了保留开关，给用得上的人留着。证据还不够的几项暂时做成选项。

**资源管理器图标覆盖。** 7 个覆盖标识 `      .WorkspaceExt0` 到 `.WorkspaceExt6`，名字前有 6 个空格，64 位和 32 位注册表视图里都有。资源管理器按名字排序，只加载前 15 个，扣掉系统自用的，留给软件的大约 11 个。名字前空格越多排得越靠前，这 7 个因此排到了大多数同步软件前面，排在后面的（比如 Google Drive）状态图标就显示不出来。脚本默认删掉它们，删标识时要求名字和默认值同时匹配（默认值必须是百度的 7 个 CLSID 之一），再把这些 CLSID 加进资源管理器的黑名单，重新注册也加载不了。用百度同步盘、想留着状态图标，加 `-KeepSyncOverlays`。

**右键菜单。** 所有文件的右键菜单里都有「baidunetdisk」（`HKLM\SOFTWARE\Classes\*\shell\YunShellExplorerCommand`，处理程序 `{499C8928-90D7-411D-8DBD-E35B92529123}`），文件夹那一项厂商自己已经加了 `LegacyDisable`。Windows 11 顶层菜单里的那一项来自同步盘助手 AppX，用的是同一个 CLSID。脚本默认给文件那一项也加上 `LegacyDisable`，再把 CLSID 加进黑名单；黑名单能不能藏住 Windows 11 那一项没测过。客户端里照样能上传，想留着右键入口，加 `-KeepContextMenu`。

**「此电脑」里的网盘入口。** 命名空间文件夹 `{679F137C-3162-45da-BE3C-2F9C3D093F64}` 已经注册，但没有挂到「此电脑」下面。打开设置里的「在我的电脑中显示网盘」，客户端会用 `ShellFolder(64).exe` 把它挂上去。从程序里的字符串看，挂的位置是 `MyComputer\NameSpace`，桌面和导航窗格用的是 `Desktop\NameSpace`，实际写入还没看到过。客户端不提权运行，按理只写得了 `HKCU`，所以脚本默认删掉这两处 `HKCU` 下指向它的子项；注册的文件夹本身不动，设置里开着也不会显示。想留着入口，加 `-KeepThisPcEntry`。

**开机自启。** 设置里的「开机自动启动」写的是 `HKCU\...\CurrentVersion\Run` 下的 `BaiduYunGuanjia`（启动 `BaiduNetdisk.exe AutoRun`）。打开同步盘或自动备份时，它会被顺手打开，传输页也会一直提示你打开。脚本默认每次运行发现这一项就删，代价是同步盘和自动备份只在你自己打开客户端以后才运行；要开机启动，加 `-KeepAutostart`。另一项 `BaiduYunDetect` 启动的是网页下载接力 `YunDetectService.exe`，属于核心功能，不动。

**Office 和 WPS 插件。** 见上一节，默认拦。

**打开方式和默认应用。** 26 种音视频和 PDF 扩展名下有 `OpenWithList\BaiduNetdisk.open`，「默认应用」里登记了网盘看图（20 种图片格式）。分析时它没有抢走任何默认程序，但更新后的引导页会默认勾上「设置「智能看图」为系统图片默认查看方式」。脚本默认删掉这些项，想留着就加 `-KeepOpenWith`。每个 `BaiduNetdisk.open` 子项都只属于百度，删掉不会动到别的软件。

**浏览器扩展。** 安装目录里有 `netdisk-chrome-ext.crx`，ID `lfkkoabmfeaefiddnpbjeiofkmkpogim`，Manifest V3，权限有 cookies、webRequest、downloads、tabs，内容脚本覆盖所有网站。`browserengine.dll` 和 `cloudpic.dll` 里有 Chrome、Edge 侧载用的注册表路径，`core.asar` 里有安装弹窗。分析时它没有装进任何浏览器。脚本默认把这个 ID 写进 Chrome、Edge 的 `ExtensionInstallBlocklist` 机器策略，用最小的空闲编号，不覆盖已有的值；侧载注册表项在每次运行时发现就删（装成自动模式后是登录时和每 6 小时）。代价是策略存在期间浏览器会显示「由你的组织管理」，不想要这行字，加 `-KeepBrowserExtension`。

**通知通道。** 第二个商店应用 `3AD8A913.49937325EFC59`（BaiduNetdiskService）带应用服务、完全信任的 `NotifyExtension.exe`、系统通知和一条出站放行规则，客户端启动时它也会跑起来。它具体推什么没观察到。脚本默认关掉它的系统通知；传输完成的通知可能也走它，要留着就加 `-KeepNotifications`。安装目录里附带的安装包 `BaiduNetdiskService.Msixbundle` 由另一个选项 `-BlockNotifyInstaller` 占住，因为没见过客户端从它安装，暂时不进默认。

**AI 包。** `sysres\BaiduNetdiskAI.msix` 是看图程序的稀疏包，声明了 `systemAIModels` 能力（调用 Windows 本地 AI 模型）。分析时它没装，谁会装它也不知道。`-RemoveAiMsix` 把它换成同名空目录，证据不够，暂时做成选项。

**入站端口。** 厂商装了 4 条入站放行规则，分别给 `BaiduNetdisk.exe`、`BaiduNetdiskRender.exe`、`baidunetdiskhost.exe`、`BaiduNetdiskUnite.exe`：任意协议、任意端口、所有网络类型都放行，公用网络也一样。传输内核里的 BT 引擎每次启动都在所有网卡上监听 51413。脚本默认给这 4 个程序加入站阻止规则，阻止规则优先于放行规则；出站传输和本机回环（10000、8475）不受影响。代价是 BT 引擎不再给连进来的节点做种。开着它的 BT 或磁力下载还没测过，下载卡住时加 `-KeepInboundP2P`。

**电源计划。** `BaiduNetdisk.exe` 导入了 `PowerWriteACValueIndex`、`PowerWriteDCValueIndex`，带着处理器加速模式的 GUID，设置里的「系统兼容模式」会改当前电源计划。没有能用的拦法，设置里别勾。

**剪贴板。** `core.asar` 在启动时读剪贴板，取出 `semclickid=`（搜索广告的点击编号）和渠道参数上报，再把这一段去掉写回剪贴板。「自动识别剪切板里的链接」默认打开，用于识别链接和 AI 收藏。这些都在核心进程里，能做的只有在设置里关掉后者。

## 窗口里的广告为什么还在

**真机上的结果。** 2026-11-30 在真机上装了改过的界面包，客户端一登录，`BaiduNetdiskUnite.exe` 就反复崩溃重启。只改一个文件也一样；换回原版，客户端就稳定了。看来客户端会校验整个界面包，只是下面那轮静态分析没找到校验在哪。这一步因此降为假设级，做成实验选项 `-PatchCoreAsar`，默认关，在 8.2.1.102 上别用；找到那个校验以前不会进默认。窗口里的广告、会员推销和 AI 入口，1.1.0 都去不掉。下面是这个选项的分析和改法，留作以后接着找校验的起点。

**静态分析为什么以为改得动。** 窗口由 `module\BrowserEngine\resources\core.asar` 里的网页画出来（`index.html`、`renderer.js`、`main.js` 和 197 个分包脚本）。8.2.1.102 里没找到任何校验它的东西：`BaiduNetdiskUnite.exe`（Electron 22.3.27）的 fuse 全关，内嵌 asar 完整性校验和只从 asar 加载都在内，exe 里也没有存校验值的资源；`app.asar` 里的加载器 `dist/electron/entry.js` 拿到自带的 `core.asar` 直接加载；网页没有 SRI；唯一的校验值是 asar 头里每个文件自己的哈希，脚本改文件时一并重算。整个安装目录里也搜不到这个包或它的文件头的 md5、sha1、sha256，十六进制和原始字节都搜过。加密存储（设置文件、`resources` 里 48 字节的 `version` 和 `BaiduNetdiskModuleList.db`）和原生代码搜不到，要等改完后第一次启动确认。真机启动给出的答案是有校验，多半就藏在这两处。

**改法的底线。** 只改窗口画什么。广告、活动、会员频道接口照常请求，发给付款、收银台、授权和登录接口的字段一个不动；只在弹窗弹出时才发的统计和下载 App 引导的那次查询不再发出。弹窗队列不再调用被拦弹窗的 `onShow`：下载 App 引导的 `onShow` 会查一次「近 365 天是否在手机端活跃过」，新版本气泡的展示统计和会员优惠浮层悬停时拉订单、二维码的请求也跟着没了。不解锁会员和付费功能。厂商留了一个「商店审核模式」，Windows 上只有商店版在审核期间才打开，打开后能藏掉大约一半广告，可它也会给收银台链接加参数、改登录页的参数，所以脚本不用它。改过的文件只留在你的电脑上，仓库里只有脚本。

**`-PatchCoreAsar` 改什么。** 一个动作改 `core.asar` 里的四个文件，19 处，每处都要求在原文里恰好出现一次：
- `index.html`：在 `</head>` 前插一段 `<style>`，按类名隐藏广告元素，共 21 个选择器（用到 23 个类名）：游戏图标和浮层、金币图标、顶栏 AI 入口、会员按钮和优惠文字、容量旁的最低价、扩容按钮、会员优惠浮层、「创建企业/团队」和它的下拉、头像菜单里的特权卡和会员频道及认证提示、传输页的开机自启提示、新版本气泡、搜索下拉里的影视热榜和全网推荐、视频预览的领券动画和广告引导。这些类名在全部 207 个脚本里只出现在对应的广告组件中。
- `renderer.js`：存广告数据的十个写入函数（顶栏文字广告、侧栏广告、传输页广告、右下角广告窗、活动弹窗列表、会员频道、分享页广告等）只存空列表或空对象，这些正是接口失败时厂商自己存的值；底部 AI 栏的显示开关只会写成「不显示」；弹窗队列只放行同步盘的状态提示；新版本提示直接返回。
- `31.js`：侧栏不再加「知识库」，「工具」的红点数固定为 0，下载加速提示里的游戏按钮用厂商在鸿蒙版上已有的过滤去掉，顶栏下的开机自启引导不再显示。
- `38.js`：传输页的同一个游戏按钮过滤。

改过的四个文件追加到包尾，头里只改它们的位置、大小和哈希，其余 411 个文件的字节和位置都不变。在一份副本上用脚本自己的引擎代码做过一遍：改完的包用 `@electron/asar` 能列出、能解开，每个文件的哈希都对得上，三个脚本过了 `node --check`；同样的改动再做第二遍会被拒绝，因为原文已经找不到了。副本上的检查都过了，到了真机上客户端照样崩溃，说明校验看的是整个包，不只是 asar 头里每个文件的哈希。

**怎么保住、怎么撤销。** 加了 `-PatchCoreAsar` 时，脚本只认分析过的那一版 `core.asar`（sha256 `b5785228…`），别的版本一律报漂移、不动手。客户端开着时包被占用，这一步推迟到客户端彻底退出后的下一次运行。改之前整个包（约 83 MB）先备份，`-Uninstall` 在包还是脚本写的样子时逐字节还原；用过这个选项、客户端开始崩溃的，跑一次 `-Uninstall` 就能恢复。界面热更新由 `module\BrowserEngine\module\asar` 里的两个同名空目录堵住，这是默认动作，跟这个选项无关，见上面回装路径那张表。

**选项。** `-StubAdVideos` 把 `resources` 里两个以自身 md5 命名的视频换成只读空文件。`5bc5a1fc…` 随安装包来，文件名在 `browserengine.dll` 里紧挨着 `VideoMediaPlayer::get_ad_path` 和 `local_video_file`，但没追到调用处，算推断；`df0ac05f…` 安装目录里没有任何地方引用它，按命名方式看是 `VideoADManager` 下载的广告视频，算假设。`-BlockGameHosts` 把两个游戏域名写进 hosts：界面里的游戏横幅、推荐和游戏中心只用这两个名字。`browserengine.dll` 里也有 `wan.baidu.com`，那份名单是网页地址管理器（`web_url_manager.cpp`）的默认根地址表，紧跟着的键名 `netdisk_`、`pass_`、`pcs_` 和 `game_wan_root_path` 一一对应，`wan.baidu.com` 就是游戏的根地址，不是传输用的域名；另一处在游戏中心的代码里。原生代码只做了字符串搜索，没逐条追调用，所以仍算推断。

**就算改得动也去不掉的。** 下载变慢时的 SVIP 加速提示跟着服务器的限速走，里面的购买按钮点了才打开付款页；付费引导窗口要么是点出来的，要么是碰到容量和限速限制才弹；右下角推送卡片的窗口也用来提示备份和传输结果，代码里分不出营销卡片；登录窗口的广告图在压缩的皮肤包里，引擎没有改压缩包成员的办法；垃圾文件清理工具里非 SVIP 点「快速清理」时弹的「成为SVIP」对话框点了才弹，和付费引导窗口一样；视频里「按位置定位」的开通 SVIP 对话框点了才弹，硬藏会留下遮罩；看图和离线下载窗口里按会员等级出现的推销还没找到位置；服务器以后换新文件名下发的广告视频也管不到。

## 证据等级

脚本里每个动作都标了证据等级：

| 等级 | 含义 |
|---|---|
| 实测（observed） | 在进程记录、模块列表、网络连接或文件变化里直接看到 |
| 有据（anchored） | 在文件里的确切位置找到（导入表、字符串、注册脚本、界面代码），但没看到它实际发生 |
| 推断（inferred） | 从上面两类证据推出来 |
| 假设（hypothesis） | 有可能，还缺证据 |

网盘核心功能用不到的东西默认都拦，证据等级决定的是一个动作怎么验证、怎么标注。实测和有据的动作直接进默认，删掉后没法还原的 `-RemoveStagedUpdate` 除外。推断和假设级的动作要先过核心功能这一关：所有动作都生效时上传、下载照常，重启一次后还照常，才进默认。这一关没过之前，它们不会自己执行，必须加上对应的选项；演练时会把它们连同证据一起列出来。目前属于这一类的有 `-DisableUtilityService`、`-BlockBugReport`、`-BlockOfficeAddinPolicy`（推断），`-BlockDiagnoseUpdater`、`-RemoveAiMsix`、`-BlockNotifyInstaller`（假设），以及 `-StubAdVideos`（一个推断、一个假设）。`-BlockGameHosts` 是推断，但就算证据够了也不进默认，因为 hosts 是全机共用的。热更新占位是有据级，直接进默认。改界面包的动作原先也按有据级进了默认，2026-11-30 真机实测改过就崩，降为假设级，做成默认关的实验选项 `-PatchCoreAsar`。

## 做过的耐久性测试

下面这些都在 8.2.1.102 上跑过，结果符合预期：

- **重启之后。** 拒绝写入项、全部占位、防火墙规则、禁用的服务都还在，版本没变。登录时计划任务跑了一次，0 处改动、0 个失败。和处理前的快照对比，只有计划内的变化。
- **连续运行约两天半。** 客户端一直开着，`AutoUpdate` 下没有任何文件变化，没有更新程序运行过，期间计划任务的自动运行全部是 0 处改动。
- **21 分钟监控。** 开着进程启动跟踪，从启动客户端开始记录：`Autoupdate.exe`、`kernelUpdate.exe`、`autoDiagnoseUpdate.exe`、`BugReport.exe`、`ServiceAssistans.exe`、`YunUtilityService.exe` 一个都没启动；被拦的目录下没有文件事件；用户目录和临时目录里没有写出 20 MB 以上的新文件；`crashpad_handler.exe` 没有任何连接；语音插件宿主没再启动，传输内核照常加载；主窗口显示登录状态和文件列表。
- **以普通用户身份硬闯。** 在 `AutoUpdate` 里新建文件或目录、把 `Autoupdate.exe.old` 改名或复制回 `Autoupdate.exe`、以写方式打开 `config.ini`，全部被拒。占位目录被删掉以后也一样。
- **去掉拒绝写入项。** 以普通用户身份把它删掉，下一次计划任务运行把它和占位一起补了回来。
- **新增默认动作上线后。** 两个 Office 插件 DLL 变成占位目录、`HelpUtility.exe` 的出站规则生效以后，客户端正常启动并显示文件列表，更新程序没有出现，计划任务运行 0 处改动、0 个失败。
- **所有动作一起生效。** 在已经装过前面那些动作的机器上，把其余动作全部装上：新增 63 处改动，0 个失败，紧接着的计划任务运行 0 处改动，回读时每一项都在。之后客户端能启动，传输内核照常连网，网页下载接力照常监听；主窗口是最小化的，这次没看到窗口内容，也没跑上传和下载。
- **改过的界面包上真机（2026-11-30）。** 装上改过的 `core.asar` 后登录，`BaiduNetdiskUnite.exe` 反复崩溃重启；只改其中一个文件也一样。换回原版后登录，客户端稳定运行。这一步因此改成默认关的实验选项 `-PatchCoreAsar`。

## 排查过但没发现问题的地方

- 没有 AppInit、AppCertDlls、IFEO、Winsock LSP、KnownDLLs 之类的注入，没有驱动，系统目录里没有它的文件。
- 没有计划任务和 WMI 订阅。
- 没有虚拟打印机、打印端口监视器、输入法组件、Outlook 插件。
- 分析时没有改写任何默认程序（http、https、magnet、.torrent、.pdf、图片、视频、压缩包）。
- 除了资源管理器和用过文件对话框的程序，没有别的进程加载百度的 DLL。

## 已知的限制

- 只支持 8.2.1.102。客户端和它自带的 Chromium、BT 库都停在这个版本，收不到安全更新。
- 服务器已经把新版本标成强制更新。哪天服务器不再接受 8.2.1.102，先 `-Uninstall` 让它升级，再用 app-debloat 对新版本重新分析。
- 窗口里的广告、会员推销和 AI 入口都去不掉。客户端会校验整个界面包，改过就在登录后反复崩溃，校验的位置还没找到，见[窗口里的广告为什么还在](#窗口里的广告为什么还在)。
- 上传测速、加密遥测、启动时读剪贴板、BT 引擎的 UPnP 请求都在核心进程里，拦不了。
- `Documents\BaiduNetdiskTmp` 里的临时文件会一直堆积，脚本不清理。
- 测试确认了登录、文件列表和传输内核加载正常，但没有跑过真实的上传和下载。`-DisableUtilityService` 关掉服务以后上传是否完全正常，也没测过。
- 所有动作一起生效时，只确认了客户端能启动、传输内核照常运行。BT 和磁力下载在默认的入站阻止规则下还没测过。
- 拒绝写入只管写入。以你身份运行的程序仍能删掉占位、去掉拒绝写入项，计划任务最多 6 小时后补回；只要拒绝写入项还在，更新程序就写不回来。
- 被删掉的占位由计划任务补回，这是引擎的设计行为，但这一版脚本上还没有重做模拟删除的测试。
- 任务计划程序里的「上次运行结果」不反映失败（任务通过 `conhost.exe --headless` 启动 PowerShell），以 `history.log` 为准。
- 替换 `module\SpeechSDK`、`module\AiEngine` 之前，脚本会检查有没有进程加载着这些模块。碰到查不了的进程，这一步会推迟到下一次运行。
- 如果更新程序在你跑脚本之前已经运行过，安装目录里可能留着它准备替换的文件（比如 `*.asar.new`、`*.dll.old`）。脚本不动它们；测试期间它们一直没有被换进去。
- `HelpUtility.exe` 可能也负责帮助和反馈页的上传，断网以后那部分也会失败（没有见过）。
