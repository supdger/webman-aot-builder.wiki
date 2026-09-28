# v0.2.2 下载安装与构建

> **历史版本，已由 v0.2.3 替代。已知问题：** Windows Git 正常检出为 CRLF 时，SaiAdmin 的 `support/bootstrap.php` 摘要检查会误拒构建；v0.2.3 已修复。新安装或旧版升级请使用 [v0.2.3 安装指南](https://github.com/supdger/webman-aot-builder/wiki/Install)；下方保留当时步骤和证据，不作为当前安装建议。

Webman AOT Builder 安装在 **Windows x64** 或 **macOS Apple Silicon（arm64）** 开发电脑上，把你的 Webman 项目构建为供 **Linux amd64** 使用的 `dist-aot/`。**看到 `PS ...>` 提示符，就是 Windows PowerShell：只复制下方 Windows PowerShell 代码块。macOS 的 `.tar.gz`、`set -e`、`./install.sh` 不能在 PowerShell 中运行。** 如果当前在旧版 v0.2.0 安装包解压目录，不必在此安装新版；可在普通下载目录打开 PowerShell。无需克隆工具仓库；GitHub 自动生成的 `Source code (zip)` 不是安装包。v0.2.1 用户请看[该版安装说明](https://github.com/supdger/webman-aot-builder/wiki/Install-0.2.1)；v0.2.0 用户请看[更早版本说明](https://github.com/supdger/webman-aot-builder/wiki/Install-0.2.0)。

## 1. 选择一个安装包

| 你的开发电脑和终端 | 轻量包 | 完整包 |
| --- | --- | --- |
| **Windows x64 · Windows PowerShell** | [下载 Windows 轻量包 ZIP](https://github.com/supdger/webman-aot-builder/releases/download/v0.2.2/webman-aot-builder-0.2.2-windows-x86_64.zip)<br>7,863,917 字节（7.50 MiB） | [下载 Windows 完整包 ZIP](https://github.com/supdger/webman-aot-builder/releases/download/v0.2.2/webman-aot-builder-0.2.2-full-windows-x86_64.zip)<br>342,614,984 字节（326.74 MiB） |
| **macOS Apple Silicon ·「终端」/ sh** | [下载 macOS 轻量包 tar.gz](https://github.com/supdger/webman-aot-builder/releases/download/v0.2.2/webman-aot-builder-0.2.2-macos-arm64.tar.gz)<br>8,524,534 字节（8.13 MiB） | [下载 macOS 完整包 tar.gz](https://github.com/supdger/webman-aot-builder/releases/download/v0.2.2/webman-aot-builder-0.2.2-full-macos-arm64.tar.gz)<br>265,181,165 字节（252.90 MiB） |

**想先下载小安装包、可联网准备组件：选轻量包。** 安装后，在任意目录首次运行 `webman-aot doctor`，它会联网下载、校验并准备编译组件：Windows 还需下载 338,708,162 字节（323.02 MiB），macOS 还需下载 260,939,871 字节（248.85 MiB）。轻量包加上组件的总下载量比对应完整包略大。**需要离线准备组件：选完整包。** 完整包在安装时准备组件，安装位置至少留出 **4 GiB** 可用空间。两种包后续的 `doctor`、`build`、`verify` 命令相同；差别是组件的来源和准备时间。以上大小是 [v0.2.2 Release](https://github.com/supdger/webman-aot-builder/releases/tag/v0.2.2) 中资产的实际字节数，MiB 按 1,048,576 字节换算。

Release 中的 `-components.zip` 由轻量包的 `doctor` 自动下载，**不是供用户手动安装的包**；`-php-relink-materials.tar.gz` 是 macOS 运行时源码与重链接材料，也不是安装包。下载文件的官方摘要清单是 [SHA256SUMS](https://github.com/supdger/webman-aot-builder/releases/download/v0.2.2/SHA256SUMS)。

## 2. 下载、校验并安装

只执行与你的电脑和所选包对应的**一段**命令。命令会在当前目录下载安装包、核对 SHA-256、解压并运行安装脚本。安装完成后，终端仍在开始时的**下载目录**；不要把下载或解压目录直接当作 Webman 项目根目录，先核对项目结构。如果已用浏览器下载，先在终端进入下载文件所在目录，跳过对应代码块里的下载命令，其余步骤照做。SHA-256 不通过就停止，不要继续安装。

### Windows x64：打开「Windows PowerShell」

在资源管理器打开普通下载文件夹，在地址栏输入 `powershell` 并按回车。下面是 **Windows PowerShell** 命令，不要在 CMD 或 macOS 终端中运行。只复制与你选的包对应的**一个**代码块；代码块内的下载地址是纯 URL，不含 Markdown 链接文字。

**轻量包：**

```powershell
$ErrorActionPreference = 'Stop'
$package = 'webman-aot-builder-0.2.2-windows-x86_64.zip'
Invoke-WebRequest -Uri "https://github.com/supdger/webman-aot-builder/releases/download/v0.2.2/$package" -OutFile $package
$expected = 'b22d6025783b6e18dc6d47b10cfdfc62fd92a12dd9ebb301f8f827928ff88f54'
$actual = (Get-FileHash -Algorithm SHA256 -LiteralPath $package).Hash.ToLowerInvariant()
if ($actual -ne $expected) { throw "SHA-256 mismatch: $package" }
Write-Output "SHA-256 OK: $package"
$extract = Join-Path $env:TEMP 'webman-aot-builder-0.2.2-small-install'
Write-Output "Extracting $package to $extract ..."
Expand-Archive -LiteralPath $package -DestinationPath $extract -Force -Verbose
$installScript = Join-Path $extract 'install.ps1'
Write-Output "Installing from $extract ..."
powershell.exe -NoProfile -ExecutionPolicy Bypass -File $installScript
if ($LASTEXITCODE -ne 0) { throw 'Installation failed.' }
Write-Output '安装完成。先在当前 PowerShell 运行 webman-aot version；若显示 0.2.2，可直接运行 webman-aot doctor。仅找不到命令或仍是旧版时，才重开窗口并检查 PATH。'
```

**完整包：**

```powershell
$ErrorActionPreference = 'Stop'
$package = 'webman-aot-builder-0.2.2-full-windows-x86_64.zip'
Invoke-WebRequest -Uri "https://github.com/supdger/webman-aot-builder/releases/download/v0.2.2/$package" -OutFile $package
$expected = 'bef74dd6b80583193ecb054e29434730d74b6d7291367a7357c13d8aab9ab981'
$actual = (Get-FileHash -Algorithm SHA256 -LiteralPath $package).Hash.ToLowerInvariant()
if ($actual -ne $expected) { throw "SHA-256 mismatch: $package" }
Write-Output "SHA-256 OK: $package"
$extract = Join-Path $env:TEMP 'webman-aot-builder-0.2.2-full-install'
Write-Output "Extracting $package to $extract ..."
Expand-Archive -LiteralPath $package -DestinationPath $extract -Force -Verbose
$installScript = Join-Path $extract 'install.ps1'
Write-Output "Installing from $extract ..."
powershell.exe -NoProfile -ExecutionPolicy Bypass -File $installScript
if ($LASTEXITCODE -ne 0) { throw 'Installation failed.' }
Write-Output '安装完成。先在当前 PowerShell 运行 webman-aot version；若显示 0.2.2，可直接运行 webman-aot doctor。仅找不到命令或仍是旧版时，才重开窗口并检查 PATH。'
```

校验应显示 `SHA-256 OK`；安装应显示 `Installation completed in ... seconds.`。默认安装到 `%LOCALAPPDATA%\webman-aot-builder`，命令入口是其中的 `bin\webman-aot.cmd`。**先在当前 PowerShell** 检查实际执行的是哪个命令及其版本：

```powershell
Get-Command webman-aot | Select-Object Source
webman-aot version
```

版本应显示 `webman-aot 0.2.2`。若当前窗口找不到命令，可先运行 `& "$env:LOCALAPPDATA\webman-aot-builder\bin\webman-aot.cmd" version` 确认安装，再重开 PowerShell 并检查用户 `PATH`。若 `Get-Command` 指向别处且版本不是 `0.2.2`，再重开 PowerShell 并检查 `PATH`；确认版本前不要用旧版继续操作。**当前窗口能运行 0.2.2 时，直接在这里运行 `webman-aot doctor` 即可；正在下载组件的 `doctor` 无需中断或重启。** 安装命令不会切换目录，当前 PowerShell 仍在下载目录；`build` 须到自己的 Webman 项目根目录。Windows 安装包在 Windows 上**构建 Linux amd64 程序**，不会生成 Windows exe。

### macOS Apple Silicon：打开「终端」

在 Finder 打开想存放下载文件的文件夹，打开「终端」，输入 `cd `（末尾有空格），把该文件夹拖进终端窗口并按回车。然后选一段执行。

**轻量包：**

```sh
(
  set -e
  package=webman-aot-builder-0.2.2-macos-arm64.tar.gz
  curl -fL --progress-bar "https://github.com/supdger/webman-aot-builder/releases/download/v0.2.2/$package" -o "$package"
  printf '%s  %s\n' 46eb8c15192d2006ce14a3f099a8bf62eeeb1b2760b3826c4a1cb18a75aa004e "$package" | shasum -a 256 -c -
  echo "Extracting $package ..."
  mkdir -p webman-aot-builder-0.2.2-small-install
  tar -xzvf "$package" -C webman-aot-builder-0.2.2-small-install
  cd webman-aot-builder-0.2.2-small-install
  echo "Installing from $PWD ..."
  ./install.sh
)
```

**完整包：**

```sh
(
  set -e
  package=webman-aot-builder-0.2.2-full-macos-arm64.tar.gz
  curl -fL --progress-bar "https://github.com/supdger/webman-aot-builder/releases/download/v0.2.2/$package" -o "$package"
  printf '%s  %s\n' d10848323f5ed124e0d6ff9bc82ac54b0b2733d42fa93d8e4f588f480cfa21f0 "$package" | shasum -a 256 -c -
  echo "Extracting $package ..."
  mkdir -p webman-aot-builder-0.2.2-full-install
  tar -xzvf "$package" -C webman-aot-builder-0.2.2-full-install
  cd webman-aot-builder-0.2.2-full-install
  echo "Installing from $PWD ..."
  ./install.sh
)
```

校验应显示 `<文件名>: OK`；安装应显示 `Installation completed in ... seconds.`。默认安装到 `~/Library/Application Support/webman-aot-builder`，命令入口在 `~/.local/bin/webman-aot`。**先在当前「终端」**检查实际执行的是哪个命令及其版本：

```sh
command -v webman-aot
webman-aot version
```

版本应显示 `webman-aot 0.2.2`；此时可直接在当前终端运行 `webman-aot doctor`。若当前终端找不到命令，可先运行 `~/.local/bin/webman-aot version` 确认安装，再重开终端并检查 `PATH`。若 `command -v` 指向别处且版本不是 `0.2.2`，再重开终端并检查 `PATH`；确认版本前不要用旧版继续操作。运行 `build` 前再进入自己的 Webman 项目根目录。Intel Mac 不受支持。

## 3. 在任意目录检查开发机和准备组件

安装完成并确认 `webman-aot version` 显示 `0.2.2` 后，在**当前窗口的任何目录**运行 `webman-aot doctor`；只有命令找不到或仍指向旧版时才需重开终端并检查 `PATH`。例如，仍在下载目录或安装包解压目录也可以。`doctor` 只检查开发机和工具链，不检查 Webman 项目；不必先进入项目目录。**轻量包**第一次运行会联网下载、校验并准备编译组件，终端显示 `[repair]` 进度；**完整包**安装时已离线准备组件。等待输出 **`Result: healthy`**。若下载失败，网络恢复后重跑 `webman-aot doctor`，已校验组件可复用；持续无法联网可改用同平台完整包。

Windows PowerShell：

```powershell
webman-aot doctor
```

macOS「终端」：

```sh
webman-aot doctor
```

只想检查、不自动下载或准备组件时运行 `webman-aot doctor --check`；要读取 JSON 检查结果时运行 `webman-aot doctor --json`，这两种方式均不会自动准备。`webman-aot doctor --repair` 会显式尝试准备缺失组件。若出现其他 `[ERROR]`，按具体检查项排查；`doctor` 不会报 `project` 检查项。

## 4. 进入自己的 Webman 项目目录构建

**`doctor` 健康后，再进入自己的 Webman 项目根目录执行 `build`。** 项目根目录应**直接**包含 `composer.json`、`composer.lock`、`start.php`、`app/`，且 `composer.lock` 锁定 `workerman/webman-framework`。工具源码仓库、`dist/source-build/`、下载目录和安装包解压目录都不是你的项目根目录。在这些目录运行 `build` 会报告当前目录和缺失结构，不会在错误目录准备组件或构建。

**Windows PowerShell：**在资源管理器打开自己的 Webman 项目根目录，在地址栏输入 `powershell` 并按回车；先确认 `Get-Location` 显示该目录，再执行：

```powershell
Get-Location
webman-aot build
webman-aot verify
```

**macOS「终端」：**输入 `cd `，把自己的 Webman 项目文件夹从 Finder 拖进终端，按回车；先确认 `pwd` 显示该目录，再执行：

```sh
pwd
webman-aot build
webman-aot verify
```

`build` 成功后，项目根目录中会有 `dist-aot/`。`verify` 默认检查**当前目录**的 `dist-aot/`；如果在别处验证，使用 `webman-aot verify --path=项目中的dist-aot目录` 明确指定路径。`verify` 检查分发包结构与静态属性。若是 SaiAdmin 6.1.5 项目，把构建命令改成 `webman-aot build --profile=saiadmin`，详见 [SaiAdmin 兼容说明](https://github.com/supdger/webman-aot-builder/wiki/SaiAdmin-Compatibility)。要把**整个** `dist-aot/` 部署到 Linux amd64 目标机，并按 [Linux 目标机验收](https://github.com/supdger/webman-aot-builder/wiki/Linux-Acceptance)检查启动和业务接口；开发电脑上的 `verify` 不代替目标机验收。

若 `build` 报当前目录不是项目根目录，用 `Get-Location`（Windows）或 `pwd`（Mac）核对位置，再进入真正的项目根目录重试。切换目录不会改变已准备好的工具链。

## 5. 卸载与旧版命令

回到**v0.2.2 安装包解压目录**，即直接包含 `uninstall.sh` 或 `uninstall.ps1` 的目录。若已删除解压目录，可重新解压同平台的 v0.2.2 安装包，再运行其中的卸载脚本。默认卸载程序和命令入口，保留新版用户数据（包括已下载的组件和备份）；确认要清除新版用户数据时才加 `--purge`（Mac）或 `-Purge`（Windows）。卸载不会删除你的 Webman 项目或 `dist-aot/`。

**macOS「终端」：**进入直接包含 `uninstall.sh` 的解压目录后执行：

```sh
./uninstall.sh
```

**Windows PowerShell：**进入直接包含 `uninstall.ps1` 的解压目录后执行：

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\uninstall.ps1
```

v0.1.3 和 v0.2.2 **都使用短命令 `webman-aot`**，所以安装或卸载后都要用 `webman-aot version` 判断当前调用的是谁。v0.2.2 的用户数据在 `webman-aot-builder` 目录；v0.1.3 的旧数据在独立的 `webman-aot` 目录。新版安装器不会迁移旧组件缓存；旧版 `webman-aot self-update` 也不会安装 v0.2.2。需要卸载旧版时，使用 [v0.1.3 Release](https://github.com/supdger/webman-aot-builder/releases/tag/v0.1.3) 的旧卸载脚本。卸载新版可能恢复安装前原有的同名命令入口，仍以版本输出为准。

## 常见问题

- **`webman-aot version` 不是 `0.2.2`：**关闭并重开终端或 PowerShell，检查上面给出的命令位置；Windows 用 `Get-Command webman-aot | Select-Object Source`，Mac 用 `command -v webman-aot`。先解决 `PATH` 冲突再构建。
- **下载或 SHA-256 校验失败：**检查下载文件和对应平台的 [SHA256SUMS](https://github.com/supdger/webman-aot-builder/releases/download/v0.2.2/SHA256SUMS)，重新下载；不要用源码 ZIP 代替安装包。
- **`doctor` 不健康：**看具体 `[ERROR]`；组件错误按提示检查网络并重跑 `doctor`。可在任意目录检查；`build` 才要求 Webman 项目根目录。
- **Linux 上不能运行安装包：**这是开发电脑的构建工具；复制构建出的整个 `dist-aot/` 到 Linux amd64 目标机，并做目标机验收。
