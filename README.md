# 重装 Windows 后的运行环境推荐清单

先给结论：**绝大多数电脑装好下面这 4 类，就能解决 90% 的“缺少 xxx.dll / 应用无法启动”问题**：

1. **VC++ 2015–2022 Redistributable x64**
2. **VC++ 2015–2022 Redistributable x86**（64 位系统也建议装）
3. **.NET Desktop Runtime 10（LTS）+ .NET Desktop Runtime 8（兼容旧软件）**
4. **DirectX End-User Runtime**（玩游戏或老软件时必装）

---

## 一、必装运行库（几乎所有 Windows 10/11）

| 运行环境 | 作用 / 何时需要 | 官方下载地址 |
|---|---|---|
| **Microsoft Visual C++ 2015–2022 Redistributable (x64)** | 绝大多数 C/C++ 桌面程序和游戏依赖；解决 `VCRUNTIME140.dll`、`MSVCP140.dll` 缺失 | [vc_redist.x64.exe](https://aka.ms/vs/17/release/vc_redist.x64.exe) ｜ [微软官方说明](https://learn.microsoft.com/zh-cn/cpp/windows/latest-supported-vc-redist) |
| **Microsoft Visual C++ 2015–2022 Redistributable (x86)** | 32 位程序使用；64 位 Windows 上同样有大量 32 位软件和游戏 | [vc_redist.x86.exe](https://aka.ms/vs/17/release/vc_redist.x86.exe) |
| **.NET Desktop Runtime 10（LTS）** | 运行 WPF / WinForms 桌面程序；当前长期支持版本 | [.NET 10 官方下载页](https://dotnet.microsoft.com/zh-cn/download/dotnet/10.0)（选 Windows x64 的 **.NET Desktop Runtime**） |
| **.NET Desktop Runtime 8** | 很多现有软件仍以 .NET 8 为目标，一并安装可避免启动时提示下载运行时 | [.NET 8 官方下载页](https://dotnet.microsoft.com/zh-cn/download/dotnet/8.0) |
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

Windows 10 1809+ / Windows 11 自带 `winget`（App Installer）。打开 PowerShell，逐段运行：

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

# ---- 2. 常用工具（按需删减）----
$toolIds = @(
    '7zip.7zip',
    'VideoLAN.VLC',
    'Google.Chrome',
    'Mozilla.Firefox',
    'Git.Git',
    'Microsoft.PowerShell',
    'Microsoft.WindowsTerminal',
    'Microsoft.VisualStudioCode',
    'OpenJS.NodeJS.LTS',
    'Python.Python.3.14',
    'EclipseAdoptium.Temurin.25.JDK'
)
foreach ($id in $toolIds) {
    winget install --id $id --exact --source winget `
        --accept-source-agreements --accept-package-agreements
}
```

> 如果某个 ID 提示找不到，用 `winget search 名称` 查看当前包 ID 后再安装。`DirectX`、`.NET Framework 3.5`、`VS Build Tools` 建议按上面官方页面/命令手动处理。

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

# 微星 PRO B760M-A DDR4 II 新装机：BIOS、驱动与工具软件清单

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

