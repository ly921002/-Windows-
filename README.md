# Windows 装机与优化笔记（运行库 / 微星 B760M 驱动 / Win11 LTSC 优化）

> 个人装机笔记整理，最后更新：2026-12-28。文中版本号、下载链接和设置项名称可能随官方更新或系统版本不同而变化，请以本机实际情况和官方页面为准；运行管理员命令前请确认用途。
>
> 目录：
> - [一、重装 Windows 后的运行环境推荐清单](#一重装-windows-后的运行环境推荐清单)
> - [二、微星 PRO B760M-A DDR4 II 新装机：BIOS、驱动与工具软件清单](#二微星-pro-b760m-a-ddr4-ii-新装机bios驱动与工具软件清单)
> - [三、Windows 11 LTSC 新系统优化设置清单](#三windows-11-ltsc-新系统优化设置清单)

---

# 一、重装 Windows 后的运行环境推荐清单

> 先给结论：**普通用户/游戏玩家装好下面这几类，就能解决绝大多数“缺少 xxx.dll / 应用无法启动”问题**：

1. **VC++ 2015–2022 Redistributable x64**
2. **VC++ 2015–2022 Redistributable x86**（64 位系统也建议装）
3. **DirectX End-User Runtime**（玩游戏或老软件时装）
4. **.NET Desktop Runtime 10（LTS）**（推荐装；.NET 8 等旧主版本按软件提示再装）

---

## 一、核心运行库（VC++ 建议必装，.NET / DirectX 按需）

| 运行环境 | 作用 / 何时需要 | 官方下载地址 |
|---|---|---|
| **Microsoft Visual C++ 2015–2022 Redistributable (x64)** | 绝大多数 C/C++ 桌面程序和游戏依赖；解决 `VCRUNTIME140.dll`、`MSVCP140.dll` 缺失 | [vc_redist.x64.exe](https://aka.ms/vs/17/release/vc_redist.x64.exe) ｜ [微软官方说明](https://learn.microsoft.com/zh-cn/cpp/windows/latest-supported-vc-redist) |
| **Microsoft Visual C++ 2015–2022 Redistributable (x86)** | 32 位程序使用；64 位 Windows 上同样有大量 32 位软件和游戏 | [vc_redist.x86.exe](https://aka.ms/vs/17/release/vc_redist.x86.exe) |
| **.NET Desktop Runtime 10（LTS）** | 运行 WPF / WinForms 桌面程序；当前长期支持版本，推荐安装，未提示缺失也可先不装 | [.NET 10 官方下载页](https://dotnet.microsoft.com/zh-cn/download/dotnet/10.0)（选 Windows x64 的 **.NET Desktop Runtime**） |
| **.NET Desktop Runtime 8** | 部分现有软件仍以 .NET 8 为目标；按需安装，软件未提示缺 .NET 8 可不装 | [.NET 8 官方下载页](https://dotnet.microsoft.com/zh-cn/download/dotnet/8.0) |
| **Microsoft .NET Framework 4.8.1** | 老式 .NET Framework 程序；Windows 11 和新版 Windows 10 通常已内置，缺失时才装 | [.NET Framework 官方下载](https://dotnet.microsoft.com/zh-cn/download/dotnet-framework) |
| **Microsoft Edge WebView2 Runtime** | 大量桌面软件的内嵌网页、登录窗口依赖它；Windows 11 一般已自带 | [WebView2 官方下载页](https://developer.microsoft.com/zh-cn/microsoft-edge/webview2/) |
| **DirectX End-User Runtime** | 玩老游戏，或提示缺少 `d3dx9_43.dll`、`XINPUT1_3.dll`；DirectX 12 已随系统自带，此包只补旧版 DX9/10/11 组件 | [dxwebsetup.exe 在线安装器](https://www.microsoft.com/zh-cn/download/details.aspx?id=35) ｜ [离线完整包](https://www.microsoft.com/zh-cn/download/details.aspx?id=8109) |
| **Windows App Runtime（Windows App SDK）** | 部分新版 WinUI 3 应用需要；一般应用会自动装，报错再手动补 | [微软官方下载页](https://learn.microsoft.com/zh-cn/windows/apps/windows-app-sdk/downloads) |

> 说明：VC++ 2015、2017、2019、2022 二进制兼容，装最新的 v14 包即可覆盖；**x64 和 x86 是两个独立安装包，都要装**。ARM64 设备可额外安装 [vc_redist.arm64.exe](https://aka.ms/vs/17/release/vc_redist.arm64.exe)。

---

## 二、老软件 / 老游戏兼容（按需安装）

| 运行环境 | 适用场景 | 官方下载地址 |
|---|---|---|
| **VC++ 2013 Redistributable（x86 + x64）** | 缺少 `msvcp120.dll`、`msvcr120.dll` | [微软下载页 id=40784](https://www.microsoft.com/zh-cn/download/details.aspx?id=40784) |
| **VC++ 2012 Update 4（x86 + x64）** | 缺少 `msvcp110.dll` | [微软下载页 id=30679](https://www.microsoft.com/zh-cn/download/details.aspx?id=30679) |
| **VC++ 2010 SP1（x86 / x64）** | 缺少 `msvcp100.dll` | [x86](https://www.microsoft.com/zh-cn/download/details.aspx?id=8328) ｜ [x64](https://www.microsoft.com/zh-cn/download/details.aspx?id=13523) |
| **.NET Framework 3.5** | 老游戏、老软件；系统可选功能 | 无需下载：`optionalfeatures` 勾选“.NET Framework 3.5”，或管理员运行 `dism /online /enable-feature /featurename:NetFx3 /all` |
| **XNA Framework 4.0 Refresh** | 部分 XNA 老游戏 | [微软下载页 id=20914](https://www.microsoft.com/en-us/download/details.aspx?id=20914) |
| **OpenAL** | 部分游戏音频依赖 | [OpenAL 官方下载](https://www.openal.org/downloads/) |

VC++ 2005/2008 很少单独需要，通常是某个老软件或老游戏自带安装包，或者提示缺 `msvcp80.dll`、`msvcp90.dll` 时再去[微软下载中心](https://www.microsoft.com/zh-cn/download/)搜索对应版本。

---

## 三、常用软件与开发环境（按需）

### 通用软件

| 软件 | 官方下载地址 |
|---|---|
| 7-Zip（压缩解压） | <https://www.7-zip.org/download.html> |
| VLC（万能播放器） | <https://www.videolan.org/vlc/> |
| Google Chrome | <https://www.google.com/chrome/> |
| Mozilla Firefox | <https://www.mozilla.org/zh-CN/firefox/new/> |
| Steam（游戏平台，会自动补游戏运行库） | <https://store.steampowered.com/about/> |
| NVIDIA 显卡驱动 | <https://www.nvidia.cn/geforce/drivers/> |
| AMD 显卡/芯片组驱动 | <https://www.amd.com/zh-hans/support/download/drivers.html> |
| Intel 驱动与支持助手 | <https://www.intel.cn/content/www/cn/zh/download-center/home.html> |

### 开发环境

| 运行环境 | 说明 | 官方下载地址 |
|---|---|---|
| **Git for Windows** | 版本控制 | <https://git-scm.com/download/win> |
| **Python 3.14+（64 位）** | 安装时勾选 **Add python.exe to PATH** | <https://www.python.org/downloads/windows/> |
| **Node.js 26 LTS** | 当前 Active LTS（24 也为 LTS，可以选 26） | <https://nodejs.org/zh-cn/download> |
| **Java：Eclipse Temurin 25 LTS** | 开源 OpenJDK；21 LTS 也仍可用 | <https://adoptium.net/zh-CN/temurin/releases/> ｜ [Oracle JDK](https://www.oracle.com/cn/java/technologies/downloads/) |
| **VS Code** | 代码编辑器 | <https://code.visualstudio.com/Download> |
| **PowerShell 7** | 新一代跨平台 PowerShell | <https://learn.microsoft.com/zh-cn/powershell/scripting/install/installing-powershell-on-windows> |
| **Windows Terminal** | 更好的终端 | <https://learn.microsoft.com/zh-cn/windows/terminal/install> |
| **Visual Studio Build Tools** | 只装编译器/生成工具，不装完整 IDE | <https://visualstudio.microsoft.com/zh-hans/downloads/>（页面下方 Build Tools） |
| **WSL** | Linux 子系统 | <https://learn.microsoft.com/zh-cn/windows/wsl/install> |
| **Docker Desktop** | 容器开发 | <https://www.docker.com/products/docker-desktop/> |
| **CUDA Toolkit** | 仅 NVIDIA 显卡跑深度学习时需要 | <https://developer.nvidia.com/cuda-downloads> |

---

## 四、一键安装脚本（winget）

`winget` 来自 App Installer：多数 Windows 11 镜像自带，但 **LTSC、部分 Windows 10 1809+ 或精简镜像可能没有**。先打开 PowerShell 运行 `winget --version` 检查；若提示找不到，先从 Microsoft Store / GitHub 安装新版 App Installer，或直接按上方官方链接手动下载，不要继续执行后面的 winget 命令。

```powershell
# 检查 winget 是否可用
winget --version

# ---- 1. 必装运行库 ----
$runtimeIds = @(
    'Microsoft.VCRedist.2015+.x64',
    'Microsoft.VCRedist.2015+.x86',
    'Microsoft.DotNet.DesktopRuntime.10',
    'Microsoft.DotNet.DesktopRuntime.8'
)
foreach ($id in $runtimeIds) {
    winget install --id $id --exact --source winget `
        --accept-source-agreements --accept-package-agreements
}

# ---- 2. 常用工具（按需选择，下面只列轻量常用项）----
$toolIds = @(
    '7zip.7zip',
    'VideoLAN.VLC'
)
foreach ($id in $toolIds) {
    winget install --id $id --exact --source winget `
        --accept-source-agreements --accept-package-agreements
}

# ---- 3. 开发工具（普通办公/游戏机不需要，按需取消注释）----
# $devToolIds = @(
#     'Git.Git',
#     'Microsoft.PowerShell',
#     'Microsoft.WindowsTerminal',
#     'Microsoft.VisualStudioCode',
#     'OpenJS.NodeJS.LTS',
#     'Python.Python.3.14',
#     'EclipseAdoptium.Temurin.25.JDK'
# )
# foreach ($id in $devToolIds) {
#     winget install --id $id --exact --source winget `
#         --accept-source-agreements --accept-package-agreements
# }
```

> 如果某个 ID 提示找不到，用 `winget search 名称` 查看当前包 ID 后再安装（`Python.Python.3.14`、`EclipseAdoptium.Temurin.25.JDK` 等开发工具 ID 可能随源变化）。`DirectX`、`.NET Framework 3.5`、`VS Build Tools` 建议按上面官方页面/命令手动处理。浏览器按习惯只装一个即可，不必全装。

---

## 五、安装顺序与验证

**建议顺序：**

1. 先完成 **Windows Update**（装完重启）
2. 安装 **主板芯片组 / 显卡驱动**（来自笔记本厂商或 NVIDIA/AMD/Intel 官网）
3. 安装上面的运行库（VC++ → .NET → DirectX）
4. 再安装常用软件 / 开发工具
5. 重启一次

**验证命令：**

```powershell
# 查看已安装的 .NET 运行时
dotnet --list-runtimes

# 查看运行库安装情况
winget list | Select-String 'Visual C\+\+|\.NET|WebView2|DirectX'

# 检查 DirectX 版本/组件
dxdiag
```

也可以打开“设置 → 应用 → 已安装的应用”，搜索 `Visual C++`、`.NET`、`WebView2` 确认。

---

## 六、常见报错对照

| 报错 / 缺失文件 | 优先安装 |
|---|---|
| `VCRUNTIME140.dll` / `MSVCP140.dll` / `api-ms-win-crt-*.dll` | VC++ 2015–2022 x64 + x86 |
| `msvcp120.dll` | VC++ 2013 |
| `msvcp110.dll` | VC++ 2012 |
| `msvcp100.dll` | VC++ 2010 |
| `d3dx9_43.dll` / `XINPUT1_3.dll` / `d3dx11_43.dll` | DirectX End-User Runtime |
| 提示需要下载 .NET Desktop Runtime | .NET Desktop Runtime 对应主版本（优先 10，其次 8） |
| 应用程序无法正常启动 `0xc000007b` | 同时装 x86 和 x64 VC++，并补 DirectX；多数是位数不匹配 |
| WinUI 应用闪退 / 提示 Windows App Runtime 缺失 | Windows App Runtime（Windows App SDK） |

**两个小提醒：**

- 不要一上来把所有历史 VC++ 版本全装一遍，先装 **2015–2022 x64/x86**；只有某个软件明确要求时再补旧版，避免无意义地增大攻击面和出现版本冲突。
- 尽量从上面微软官方直链下载，不要从不明站点下载所谓“运行库合集/一键修复工具”。

# 二、微星 PRO B760M-A DDR4 II 新装机：BIOS、驱动与工具软件清单

> 适用主板：MSI PRO B760M-A DDR4 II（MS-7D99，非 WIFI 版）
> 数据来源：[微星官方支持页](https://www.msi.cn/Motherboard/PRO-B760M-A-DDR4-II/support)（查询日期：2026-12-25）
> 支持系统：Windows 11 64 位 / Windows 10 64 位

## 结论先看

- **BIOS 按需更新**：能用、稳定就不必刷；需要改善内存兼容性或开 XMP 不稳时刷到 **7D99v1J**。
- **驱动只装核心项**：芯片组、Intel ME、Realtek 2.5G 网卡、Realtek 声卡；Serial IO、DTT 建议装，其余按需。
- **工具软件**：只装 **MSI Center** 一个通常就够，其余（CPU-Z、AIDA64、XTU）全可选。
- 本板**无无线网卡和蓝牙**，所以没有 WiFi / 蓝牙驱动。

---

## 一、BIOS（按需，不是必装）

| 项目 | 内容 |
|---|---|
| 最新正式版 | **7D99v1J**（2026-09-02，约 10.2 MB） |
| 更新内容 | 改善内存兼容性；ME 固件更新至 16.1.42.2872 |
| 包内文件 | `E7D99IMS.1J0`（另有说明 `7D99v1x.txt`），解压后即得到该文件 |
| 下载 | [7D99v1J.zip 官方直链](https://download.msi.cn/bos_exe/mb/7D99v1J.zip) ／ [支持页 BIOS 栏](https://www.msi.cn/Motherboard/PRO-B760M-A-DDR4-II/support#bios) |

### 要不要刷

- 新装机能点亮、内存 XMP 能稳、没有蓝屏或不识别硬件 → **可以不刷**，出厂 BIOS 已支持 12/13/14 代酷睿。
- 打算开 XMP 却跑不稳、换过多套内存、遇到内存兼容或 IOMMU 类问题 → 刷到 1J。
- 主板出厂版本可能较旧，建议先用 CPU-Z 或 BIOS 首页查看当前版本，再决定。
- 1F 版之后默认开启了 VT-d/IOMMU 和开机前 DMA 保护，如果装了老显卡或老 PCIe 卡，留意兼容性；1H 修正过 IOMMU 设定。

### 刷法（不要用 Windows 里的 Live Update 刷 BIOS）

1. 准备 FAT32 的 U 盘，把 zip 解压出的 `E7D99IMS.1J0` 放根目录。
2. 开机按 `Del` 进 BIOS → `M-FLASH` → 选中该文件 → 确认刷写；全程别断电。
3. 刷完会恢复默认设置，需要重新打开 XMP，并设好启动顺序。
4. ME 固件已随 BIOS 一起更新，**不需要再单独下载刷写 ME**。

---

## 二、驱动程序（Windows 11 64 位，Win10 同套）

这块板是**非 WIFI 版**：板载 Realtek RTL8125BG 2.5G 有线网卡、Realtek ALC897 声卡，**没有无线网卡和蓝牙，所以不存在 WiFi 和蓝牙驱动**。

### 核心必装（建议按顺序）

| 顺序 | 驱动 | 版本 | 发布 | 说明 |
|---|---|---|---|---|
| 1 | Intel Chipset Driver | 10.1.20062.8627 | 2026-04-15 | 芯片组，进系统后第一个装 |
| 2 | Intel Management Engine Driver | 2541.8.41.0 | 2026-04-15 | ME 驱动，约 458 MB，装完重启 |
| 3 | Realtek PCI-E Ethernet Drivers | 10.79.50.1003 | 2025-12-10 | 2.5G 网卡；Win10 用对应的 w10 包 |
| 4 | Realtek HD Universal Driver | 6.0.10007.1 | 2026-07-28 | 声卡；装完可去应用商店装 Realtek Audio Control 调插孔/音效 |

### 按需选装

| 驱动 | 版本 | 什么情况装 |
|---|---|---|
| Intel Serial IO Drivers | 30.100.2417.30 | 建议装，补全芯片组 I/O 相关设备，避免设备管理器感叹号 |
| Intel Dynamic Tuning Technology | 9.0.11911.64898 | 13/14 代平台建议装（配合 Intel APO） |
| Intel GNA Scoring Accelerator | 3.05.00.1578 | 可选；设备管理器有未知设备时补上 |
| Intel SVGA Drivers（核显） | 32.0.101.6874 | **仅用核显输出时**装（显示器插主板 HDMI/DP）。约 1.06 GB，也可去 Intel 官网下新版。用独显则跳过，改去 NVIDIA/AMD 官网装独显驱动 |
| Intel Rapid Storage Technology | 20.2.6.1025.4 ／ 20.0.0.1038 ／ 19.5.0.1037 | **仅当 BIOS 开了 VMD/RAID 时**需要，且版本前两位要和 BIOS 里 IRST 页面显示的一致；默认 AHCI 模式不用装 |

### 不用装的

- WiFi／蓝牙驱动（板子没有）。
- 读卡器、Nahimic 等其它型号页面上的驱动，不要混装。
- 不用额外装“万能驱动”“驱动精灵”“鲁大师”之类第三方工具；Windows Update 也会自动补一部分驱动。

> **安装盘阶段提示**：如果 BIOS 里保持默认 AHCI，Windows 安装盘能直接识别 NVMe/SATA，不用预载驱动；如果开了 VMD 而安装程序看不到硬盘，最省事的做法是先在 BIOS 关掉 VMD，或者安装时加载对应版本的 IRST 驱动。

---

## 三、微星工具软件（全部可选）

| 软件 | 版本 | 建议 |
|---|---|---|
| **MSI Center** | 2.0.78.0 | 唯一值得考虑的：调风扇曲线、Mystic Light 灯效、硬件监控、驱动更新。不需要灯效或风扇软件化就跳过，BIOS 里也能调风扇 |
| CPU-Z MSI GAMING | 2.19 | 可选，验内存频率、XMP、CPU 信息很方便 |
| AIDA64 Extreme MSI Edition | 8.20 | 可选，烤机/监控/看传感器 |
| Intel Extreme Tuning Utility（XTU） | 7.14.1.12 | 可选；不折腾超频或降压就不用装 |
| Realtek Audio Control | 应用商店 | 建议装（音量均衡、插孔检测），在 Microsoft Store 搜名字即可 |
| Google Play 游戏、Norton 试用 | — | 捆绑推广，直接忽略 |

> 首次联网进桌面时，BIOS 内置的 **MSI Driver Utility Installer** 可能会自动弹窗，列出的就是这些驱动和 MSI Center。你可以用它一键装，也可以点取消后按上面清单手动从官网下；手动装更可控，不会顺带装上不想用的软件。

---

## 四、最简流程总结

1. 装 Win11 → 先看 BIOS 版本，老版本且内存要开 XMP 的可以顺手刷 7D99v1J。
2. 装：芯片组 → ME → Serial IO → 网卡 → 声卡 → 核显/独显驱动 → 重启。
3. BIOS 开 XMP；风扇策略可在 BIOS 或 MSI Center 里设。
4. 想调灯效、风扇、看硬件，再装 MSI Center；其余工具按需，不装完全不影响使用。

---

*以上版本号与日期取自 2026-12-25 微星中国官网支持接口；官网后续若更新，以[支持页](https://www.msi.cn/Motherboard/PRO-B760M-A-DDR4-II/support)上选择 Windows 11 64 位后显示的为准。*

# 三、Windows 11 LTSC 新系统优化设置清单

> 适用：Windows 11 Enterprise LTSC 2024（24H2 内核）新装系统，台式机办公 + 游戏 + 上网场景。普通 Windows 11 专业版/家庭版大部分设置通用，部分企业策略项家庭版没有。
>
> 原则：**只用系统自带设置，不装“优化大师/注册表清理/一键 debloat 脚本”**；LTSC 本身已经很干净，重点是关广告、关遥测、减后台、正确设电源/存储/游戏选项。
>
> 注：以下中文设置项名称和路径以 Windows 11 24H2 / LTSC 2024 为参考，不同小版本或精简镜像的菜单措辞/可用项可能略有差异，找不到的项目可跳过。

---

## 0. 优化前准备

1. 先联网把 **Windows 更新**（含可选驱动更新）全部装完，重启。
2. 装好主板芯片组、网卡、声卡和显卡驱动（显卡去 NVIDIA/AMD/Intel 官网）。
3. 建一个系统还原点：
   - `Win + R` → `sysdm.cpl` → **系统保护** → 选中 C 盘 → **配置** → 启用系统保护（磁盘空间 5%～10%）→ **创建**，命名如 `新系统优化前`。
4. 或管理员 PowerShell：

```powershell
Enable-ComputerRestore -Drive "C:\"
Checkpoint-Computer -Description "Win11 LTSC 新系统优化前" -RestorePointType MODIFY_SETTINGS
```

---

## 1. 隐私与广告（重点）

| 设置路径 | 建议操作 |
|---|---|
| 设置 → 隐私和安全性 → 常规 | 关闭以下全部：<br>1. 让应用使用广告 ID 向我展示个性化广告<br>2. 让网站通过访问我的语言列表向我展示本地相关内容<br>3. 允许 Windows 跟踪应用启动，以改进开始菜单和搜索结果<br>4. 在“设置”应用中显示建议内容 |
| 设置 → 系统 → 通知 → 其他设置 | 关闭“在 Windows 中显示建议/提示”类选项；不需要通知的应用逐个关闭 |
| 设置 → 个性化 → 开始 | 关闭“显示提示、快捷方式、新应用等推荐内容”；关闭“显示与账户相关的通知”；按需关闭“显示最近添加的应用”“显示常用应用” |
| 设置 → 个性化 → 锁屏界面 | 关闭“在锁屏界面上获取花絮、提示、技巧等” |
| 设置 → 个性化 → 小组件 | 关闭小组件；任务栏右键关闭小组件按钮（LTSC 可能无此项） |
| 设置 → 隐私和安全性 → 搜索权限 | 关闭“云内容搜索”“搜索历史记录”“显示搜索亮点” |
| 设置 → 隐私和安全性 → 诊断和反馈 | 诊断数据选“**必选**”；关闭“个性化体验”“墨迹和键入个性化”；反馈频率设为“从不”；可点“删除诊断数据” |
| 设置 → 隐私和安全性 → 活动历史记录 | 关闭“在此设备上存储我的活动历史记录”和“向 Microsoft 发送我的活动历史记录”，并清除历史 |
| 设置 → 隐私和安全性 → 语音 | 不用语音输入时关闭“在线语音识别” |
| 设置 → 隐私和安全性 → 墨迹和键入个性化 | 关闭 |
| 设置 → 隐私和安全性 → 位置 | 不用定位就关闭定位服务、“允许桌面应用访问位置”、“查找我的设备” |
| 设置 → 隐私和安全性 → 相机/麦克风 | 不用摄像头可关闭相机访问；麦克风按需保留（语音开黑要用，可在各应用权限里单独控制） |
| 设置 → 隐私和安全性 → 常规（常规底部的其他项） | 如看到“允许网站检查我的语言列表”等也一并关闭 |

### 进阶：组策略关闭遥测/联网搜索（LTSC 企业版自带 gpedit.msc）

1. `Win + R` → `gpedit.msc`
2. **计算机配置 → 管理模板 → Windows 组件 → 数据收集和预览版本 → 允许诊断数据**：
   - 设为“已启用”，选项选 **“必选诊断数据”**（最稳妥）；
   - 想更彻底可选“诊断数据关闭（不推荐）”，但可能影响部分更新/诊断功能，一般选“必选”即可。
3. **计算机配置 → 管理模板 → Windows 组件 → 搜索**：
   - 启用“不允许 Web 搜索”
   - 启用“不在搜索中搜索 Web 或显示 Web 结果”
4. 改完 `gpupdate /force` 或重启。

### 文件资源管理器里的广告/推荐

- 文件资源管理器 → 顶部 **查看 → 显示**：取消勾选 **“显示同步提供程序通知”**；
- 资源管理器 → `…` → **选项 → 查看**：不需要的“显示最近使用的文件/常用文件夹”可关闭；有“显示来自 Office.com 的文件”等推荐项一并取消。
- 不需要快速访问历史记录时：资源管理器选项 → 常规 → 隐私 → 取消“显示最近使用的文件”“显示常用文件夹”。

---

## 2. 浏览器与网页广告

- 浏览器安装 **uBlock Origin** 拦截网页广告（Firefox 支持完整版；Chrome/Edge 需装 Manifest V3 版，能力稍弱）。
- **Microsoft Edge**：设置 → 隐私、搜索和服务：
  - 关闭“个性化和 Web 体验/个性化广告”；
  - 关闭“启动时预加载 Microsoft Edge”；
  - 关闭“Microsoft Edge 关闭后继续运行后台扩展和应用”；
  - 关闭“显示来自 Microsoft Edge 的推荐/提示”；
  - 不需同步/推送就关闭对应项。
- Chrome/Firefox：关闭“使用情况统计/改进计划”、关闭“个性化广告”；搜索引擎按习惯改。
- 不装“360/百度/搜狗全家桶”；输入法用系统自带微软拼音即可。

---

## 3. 后台应用、启动项与通知

- **设置 → 应用 → 启动**：关闭不需要开机自启的应用（游戏平台、聊天软件、网盘、下载器按需保留）。
- **任务管理器（Ctrl+Shift+Esc）→ 启动应用**：同样禁用无用启动项；**不要禁用显卡/声卡/网卡/火绒等驱动类**。
- **设置 → 应用 → 安装的应用 → 某应用右侧 `…` → 高级选项 → 后台应用权限**：不需要后台运行的应用设为“从不”（微信、下载器、杀软按需保留）。
- **设置 → 系统 → 通知**：按应用关闭不需要的通知；可用“勿扰模式/专注”减少打扰。
- **设置 → 个性化 → 任务栏**：关闭“任务栏上的搜索/小组件/Copilot（如有）/聊天”等不需要的按钮。

---

## 4. 电源、性能与视觉效果

| 项目 | 操作 |
|---|---|
| 电源模式 | 设置 → 系统 → 电源和电池 → 电源模式 → **最佳性能** |
| 高性能计划 | 控制面板 → 电源选项 → 选择“**高性能**”（或管理员 PowerShell：`powercfg /setactive SCHEME_MIN`） |
| 休眠/快速启动 | 不用休眠可管理员 PowerShell 执行 `powercfg /h off`：关闭休眠并删除 `C:\hiberfil.sys`，默认约可释放物理内存 40% 的空间（例如 16GB 内存约 6GB，具体以实际文件为准），同时关闭快速启动；需要快速启动就别关，或改用 `powercfg /h /type reduced` 只保留较小的快速启动文件 |
| 动画效果 | 设置 → 辅助功能 → 视觉效果 → 关闭“动画效果” |
| 透明效果 | 设置 → 个性化 → 颜色 → 关闭“透明效果” |
| 高级视觉效果 | `Win + R` → `SystemPropertiesPerformance.exe`：选“调整为最佳性能”，再勾回“平滑屏幕字体边缘”“显示缩略图”“拖动时显示窗口内容”；按需保留其他项 |

> 不要用网上一键优化脚本关闭 SysMain、Windows Search、Defender、Windows Update；SSD 上收益极小，可能影响稳定性和更新。

---

## 5. 存储与磁盘维护

- **存储感知**：设置 → 系统 → 存储 → 打开“存储感知”：
  - 自动清理临时文件：开；
  - 回收站清理周期：30 天（按需）；
  - **“删除我的下载文件夹中的文件”设为“从不”**。
- **空间预留**：C 盘至少保留 15%～20% 可用空间；新装系统建议 C 盘 200GB 以上。
- **优化驱动器**：`Win + R` → `dfrgui`：
  - SSD：TRIM 保持开启，按计划自动优化即可，**不要手动碎片整理**；
  - 机械硬盘：按计划优化。
- **虚拟内存**：保持“系统管理”；不要禁用页面文件。
- 确认 SSD TRIM 开启：

```powershell
fsutil behavior query DisableDeleteNotify
# DisableDeleteNotify = 0 表示 TRIM 已启用
```

- 不需要的内置应用（地图、Xbox、Teams、资讯等）可在“设置 → 应用 → 安装的应用”里卸载；LTSC 本身很精简，**不要用第三方 debloat 脚本乱删系统组件/商店/Edge/Defender**。
- OneDrive：不用就卸载；用就关闭“桌面/文档/图片自动备份”，避免同步占带宽/爆 C 盘。

---

## 6. 游戏优化

| 设置/操作 | 路径 | 建议 |
|---|---|---|
| 游戏模式 | 设置 → 游戏 → 游戏模式 | 开 |
| Xbox Game Bar | 设置 → 游戏 → Xbox Game Bar | 不开录屏就关（`Win+G` 不再弹） |
| 后台录制 | 设置 → 游戏 → 捕获 | 关闭“在后台录制” |
| 硬件加速 GPU 计划 | 设置 → 系统 → 显示屏 → 图形 → 更改默认图形设置 | 可开启“硬件加速 GPU 计划”；若出现花屏/掉驱动再关闭 |
| 刷新率 | 设置 → 系统 → 显示屏 → 高级显示 | 选显示器支持的最高刷新率 |
| 可变刷新率 | 设置 → 系统 → 显示屏 → 图形 → 更改默认图形设置 | 显示器支持 G-Sync/FreeSync 时打开“可变刷新率” |
| 单游戏独显 | 设置 → 系统 → 显示屏 → 图形 | 添加游戏 exe → 选项 → 高性能（有核显+独显时） |
| 鼠标加速 | 设置 → 蓝牙和其他设备 → 鼠标 → 其他鼠标设置 → 指针选项 | 关闭“提高指针精确度”（FPS 游戏建议关） |
| 显卡控制面板 | NVIDIA/AMD/Intel 控制面板 | 电源管理“优先最高性能”；竞技游戏可开低延迟模式 |
| BIOS | 微星 B760 BIOS | 开启 XMP；显卡/CPU 支持时开 Re-Size BAR / Above 4G；CPU 风扇曲线按需调；保持 UEFI+GPT |

> LTSC 镜像较精简，通常不带完整的 Microsoft Store / Xbox 游戏组件（不同版本、不同镜像可能有差异，以本机为准）；只玩 Steam/Epic/WeGame 不受影响；要玩 PC Game Pass/Xbox 游戏通常需另行补装 Store/Xbox 相关组件，比较折腾。

---

## 7. Windows 更新与传递优化

- **设置 → Windows 更新 → 高级选项**：
  - 关闭“获取最新更新（尽快）”——只接收稳定推送；安全更新不要禁用；
  - 打开 **传递优化** → 关闭“允许从其他设备下载”（单机省上传流量）；
  - 设置活跃时间（避免工作/游戏时自动重启）；
  - 可选更新里的驱动/预览更新按需装，不确定就不装。
- 更新完记得定期重启，不要用工具强行永久暂停更新。

---

## 8. 安全设置（保持默认即可的部分）

- **只保留一个杀毒软件**：你装火绒就由火绒负责实时防护，不要同时再开 Defender 实时保护；Windows 防火墙保持开启。
- **UAC 不要关闭**：保持默认通知级别即可。
- **SmartScreen 保持开启**：安全中心 → 应用和浏览器控制 → 基于声誉的保护。
- **受控文件夹访问（勒索软件防护）**：可选；开了如果游戏/软件写存档被拦，再加白名单。
- **内核隔离/内存完整性**：默认开即可；不建议为了几帧关闭核心安全功能。
- **BitLocker**：有移动办公/丢失风险可给 C 盘开；纯固定台式机按需。
- 不安装“驱动精灵/驱动人生/鲁大师/360 安全卫士/电脑管家”等；驱动用 Windows Update + 各硬件官网。

---

## 9. 网络与共享

- 设置 → 网络和 Internet：
  - 不需要局域网互访/打印机共享时，网络配置文件保持“**公用网络**”，关闭“网络发现”和“文件和打印机共享”；
  - DNS 可按需改：IPv4 首选 `223.5.5.5` / 备用 `223.6.6.6`（阿里）或 `1.1.1.1` / `1.0.0.1`（Cloudflare）；遇解析问题恢复自动获取；
  - 不用 IPv6 可保持默认，不建议盲目关闭。
- 不用远程桌面/远程协助时关闭系统远程桌面；装了 RustDesk/ToDesk 等要关掉无人值守访问或用完退出。

---

## 10. 不建议做的事情

- ❌ 关闭 Windows 更新、Microsoft Defender/火绒、防火墙、UAC；
- ❌ 禁用页面文件、关闭 SSD TRIM、把 SATA 改成 IDE；
- ❌ 用注册表清理器、系统优化大师、驱动精灵、鲁大师“一键优化”；
- ❌ 运行来源不明的“Win11 一键优化.bat / debloat / 精简脚本”；
- ❌ 把所有服务全禁、把 CPU 电源最小状态设为 100%（台式机也纯浪费电）；
- ❌ 把 C 盘用到只剩几 GB；重要数据只放 C 盘。
- ❌ 同时装多个杀软/多个下载器接管浏览器/多个输入法，容易冲突和弹窗。

---

## 11. 快速检查清单（照这个顺序做）

- [ ] Windows 更新全部装完并重启
- [ ] 创建系统还原点
- [ ] 隐私和安全性 → 常规：4 个个性化/广告项全关
- [ ] 诊断和反馈：必选 + 反馈频率从不 + 关闭个性化体验/墨迹键入
- [ ] 活动历史、搜索权限（云内容/搜索历史/搜索亮点）、语音、位置按需关闭
- [ ] 开始菜单推荐、锁屏提示、通知建议、小组件全部关闭
- [ ] 资源管理器“同步提供程序通知”取消
- [ ] 关闭无用启动项和后台应用权限
- [ ] 电源模式最佳性能；关透明/动画；按需 `powercfg /h off`
- [ ] 存储感知打开（下载文件夹不自动删）；C 盘留 15%～20%
- [ ] 游戏模式开、Xbox Game Bar/后台录制关、刷新率调到最高、按需开 HAGS/VRR
- [ ] 关闭传递优化“从其他设备下载”
- [ ] 只保留一个杀软，防火墙/UAC/SmartScreen 保持开启
- [ ] 不装第三方优化/清理/驱动工具
