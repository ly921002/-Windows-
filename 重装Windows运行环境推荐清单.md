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
