# v0.2.1 下载安装与构建

> **历史版本，已由 v0.2.3 替代。** 新安装或旧版升级请使用 [v0.2.3 安装指南](https://github.com/supdger/webman-aot-builder/wiki/Install)；下方保留当时步骤和证据，不作为当前安装建议。

Webman AOT Builder 安装在 **macOS Apple Silicon（arm64）** 或 **Windows x64** 开发电脑上，把你的 Webman 项目构建为供 **Linux amd64** 使用的 `dist-aot/`。不需要克隆工具仓库；GitHub 自动生成的 `Source code (zip)` 不是安装包。v0.2.0 用户请看[旧版安装说明](https://github.com/supdger/webman-aot-builder/wiki/Install-0.2.0)。

## 1. 选择一个安装包

| 你的开发电脑 | 轻量包 | 完整包 |
| --- | --- | --- |
| macOS Apple Silicon | [下载 macOS 轻量包](https://github.com/supdger/webman-aot-builder/releases/download/v0.2.1/webman-aot-builder-0.2.1-macos-arm64.tar.gz) | [下载 macOS 完整包](https://github.com/supdger/webman-aot-builder/releases/download/v0.2.1/webman-aot-builder-0.2.1-full-macos-arm64.tar.gz) |
| Windows x64 | [下载 Windows 轻量包](https://github.com/supdger/webman-aot-builder/releases/download/v0.2.1/webman-aot-builder-0.2.1-windows-x86_64.zip) | [下载 Windows 完整包](https://github.com/supdger/webman-aot-builder/releases/download/v0.2.1/webman-aot-builder-0.2.1-full-windows-x86_64.zip) |

**能联网、想少下载：选轻量包。** 安装后，在自己的 Webman 项目根目录首次运行 `webman-aot doctor`，它会联网下载、校验并准备编译组件。**需要离线准备组件：选完整包。** 完整包在安装时准备组件，安装位置至少留出 **4 GiB** 可用空间。两种包的安装命令相同，后续 `doctor`、`build`、`verify` 命令也相同；差别是组件的来源和准备时间。

Release 中的 `-components.zip` 是轻量包联网准备组件时使用的文件，`-php-relink-materials.tar.gz` 是 macOS 运行时源码与重链接材料；它们都不是安装包。下载文件的官方摘要清单是 [SHA256SUMS](https://github.com/supdger/webman-aot-builder/releases/download/v0.2.1/SHA256SUMS)。

## 2. 下载、校验并安装

只执行与你的电脑和所选包对应的**一段**命令。命令会在当前目录下载安装包、核对 SHA-256、解压并运行安装脚本。安装完成后，终端仍在开始时的**下载目录**；不要把下载或解压目录直接当作 Webman 项目根目录，先核对项目结构。如果已用浏览器下载，先在终端进入下载文件所在目录，跳过对应代码块里的下载命令，其余步骤照做。SHA-256 不通过就停止，不要继续安装。

### macOS Apple Silicon：打开「终端」

在 Finder 打开想存放下载文件的文件夹，打开「终端」，输入 `cd `（末尾有空格），把该文件夹拖进终端窗口并按回车。然后选一段执行。

**轻量包：**

```sh
(
  set -e
  package=webman-aot-builder-0.2.1-macos-arm64.tar.gz
  curl -fL --progress-bar "https://github.com/supdger/webman-aot-builder/releases/download/v0.2.1/$package" -o "$package"
  printf '%s  %s\n' d505008ac93058d8a351d56f7cae0a9b350ef1340517c0a4e488e1587224a7b6 "$package" | shasum -a 256 -c -
  echo "Extracting $package ..."
  mkdir -p webman-aot-builder-0.2.1-small-install
  tar -xzvf "$package" -C webman-aot-builder-0.2.1-small-install
  cd webman-aot-builder-0.2.1-small-install
  echo "Installing from $PWD ..."
  ./install.sh
)
```

**完整包：**

```sh
(
  set -e
  package=webman-aot-builder-0.2.1-full-macos-arm64.tar.gz
  curl -fL --progress-bar "https://github.com/supdger/webman-aot-builder/releases/download/v0.2.1/$package" -o "$package"
  printf '%s  %s\n' 0e188021fbc2936b3121bdfba316a45cbd47d62889b4c798210fbf71d4a23f24 "$package" | shasum -a 256 -c -
  echo "Extracting $package ..."
  mkdir -p webman-aot-builder-0.2.1-full-install
  tar -xzvf "$package" -C webman-aot-builder-0.2.1-full-install
  cd webman-aot-builder-0.2.1-full-install
  echo "Installing from $PWD ..."
  ./install.sh
)
```

校验应显示 `<文件名>: OK`；安装应显示 `Installation completed in ... seconds.`。默认安装到 `~/Library/Application Support/webman-aot-builder`，命令入口在 `~/.local/bin/webman-aot`。**关闭并重新打开「终端」**，检查实际执行的是哪个命令及其版本：

```sh
command -v webman-aot
webman-aot version
```

版本应显示 `webman-aot 0.2.1`。若提示找不到命令，可先运行 `~/.local/bin/webman-aot version` 确认安装，再重开终端让 `PATH` 生效。若 `command -v` 指向别处且版本不是 `0.2.1`，当前终端仍调用旧版；先检查 `PATH`，不要在旧版上继续构建。**下一步先核对自己的 Webman 项目根目录，不要在仅有安装包或解压内容的目录运行 `doctor`。** Intel Mac 不受支持。

### Windows x64：打开「Windows PowerShell」

在资源管理器打开想存放下载文件的文件夹，在地址栏输入 `powershell` 并按回车。下面是 **PowerShell** 命令，不要在 CMD 中运行。选一段执行。

**轻量包：**

```powershell
$ErrorActionPreference = 'Stop'
$package = 'webman-aot-builder-0.2.1-windows-x86_64.zip'
Invoke-WebRequest -Uri "https://github.com/supdger/webman-aot-builder/releases/download/v0.2.1/$package" -OutFile $package
$expected = '9289b38569c3546f3e4b7df07f2f4df55a2bf15cbea86efb19239a9dc635eaf5'
$actual = (Get-FileHash -Algorithm SHA256 -LiteralPath $package).Hash.ToLowerInvariant()
if ($actual -ne $expected) { throw "SHA-256 mismatch: $package" }
Write-Output "SHA-256 OK: $package"
$extract = Join-Path $env:TEMP 'webman-aot-builder-0.2.1-small-install'
Write-Output "Extracting $package to $extract ..."
Expand-Archive -LiteralPath $package -DestinationPath $extract -Force -Verbose
$installScript = Join-Path $extract 'install.ps1'
Write-Output "Installing from $extract ..."
powershell.exe -NoProfile -ExecutionPolicy Bypass -File $installScript
if ($LASTEXITCODE -ne 0) { throw 'Installation failed.' }
Write-Output '下一步：打开自己的 Webman 项目根目录（直接包含 composer.json、composer.lock、start.php 和 app 文件夹），在资源管理器地址栏输入 powershell 并回车，然后运行 webman-aot doctor。'
```

**完整包：**

```powershell
$ErrorActionPreference = 'Stop'
$package = 'webman-aot-builder-0.2.1-full-windows-x86_64.zip'
Invoke-WebRequest -Uri "https://github.com/supdger/webman-aot-builder/releases/download/v0.2.1/$package" -OutFile $package
$expected = '1986a5cd678f7b3a7935372847940a54d7cb701176af101e6b76f901fad7c94b'
$actual = (Get-FileHash -Algorithm SHA256 -LiteralPath $package).Hash.ToLowerInvariant()
if ($actual -ne $expected) { throw "SHA-256 mismatch: $package" }
Write-Output "SHA-256 OK: $package"
$extract = Join-Path $env:TEMP 'webman-aot-builder-0.2.1-full-install'
Write-Output "Extracting $package to $extract ..."
Expand-Archive -LiteralPath $package -DestinationPath $extract -Force -Verbose
$installScript = Join-Path $extract 'install.ps1'
Write-Output "Installing from $extract ..."
powershell.exe -NoProfile -ExecutionPolicy Bypass -File $installScript
if ($LASTEXITCODE -ne 0) { throw 'Installation failed.' }
Write-Output '下一步：打开自己的 Webman 项目根目录（直接包含 composer.json、composer.lock、start.php 和 app 文件夹），在资源管理器地址栏输入 powershell 并回车，然后运行 webman-aot doctor。'
```

校验应显示 `SHA-256 OK`；安装应显示 `Installation completed in ... seconds.`。默认安装到 `%LOCALAPPDATA%\webman-aot-builder`，命令入口是其中的 `bin\webman-aot.cmd`。**关闭并重新打开 PowerShell**，检查实际执行的是哪个命令及其版本：

```powershell
Get-Command webman-aot | Select-Object Source
webman-aot version
```

版本应显示 `webman-aot 0.2.1`。若提示找不到命令，可先运行 `& "$env:LOCALAPPDATA\webman-aot-builder\bin\webman-aot.cmd" version` 确认安装，再重开 PowerShell 让用户 `PATH` 生效。若 `Get-Command` 指向别处且版本不是 `0.2.1`，当前终端仍调用旧版；先检查 `PATH`。**安装命令不会切换目录，当前 PowerShell 仍在下载目录；下一步先打开自己的 Webman 项目根目录。** Windows 安装包在 Windows 上**构建 Linux amd64 程序**，不会生成 Windows exe。

## 3. 到自己的 Webman 项目目录构建

**先核对自己的 Webman 项目根目录，再运行 `doctor`。** 不要因为刚下载或安装完就假定当前目录是项目根目录。项目根目录应**直接**包含 `composer.json`、`composer.lock`、`start.php`、`app/`，并在 `composer.lock` 中锁定 `workerman/webman-framework`。工具源码仓库、`dist/source-build/` 和安装包解压目录都不是项目根目录；在这些地方运行 `doctor` 会报 `project` 错误，轻量包也不会开始下载组件。

**Windows PowerShell：**在资源管理器打开自己的 Webman 项目根目录，在地址栏输入 `powershell` 并按回车。新窗口打开后执行：

```powershell
Get-Location
webman-aot version
webman-aot doctor
```

**macOS「终端」：**输入 `cd `，把自己的 Webman 项目文件夹从 Finder 拖进终端，按回车，然后执行：

```sh
pwd
webman-aot version
webman-aot doctor
```

确认版本是 `webman-aot 0.2.1`。**轻量包**第一次 `doctor` 会在项目检查通过后联网准备组件，终端显示 `[repair]` 下载和准备进度；网络或项目检查报错时先按错误修正，再在该项目目录重跑 `webman-aot doctor`。**完整包**安装时已经离线准备组件。两种包都必须等 `doctor` 显示 **`Result: healthy`**，再在**同一个项目根目录**依次执行：

```text
webman-aot build
webman-aot verify
```

Mac 在「终端」、Windows 在 PowerShell 中执行上述两行。`build` 成功后项目中会有 `dist-aot/`；`verify` 检查分发包结构与静态属性。若是 SaiAdmin 6.1.5 项目，把构建命令改成 `webman-aot build --profile=saiadmin`，详见 [SaiAdmin 兼容说明](https://github.com/supdger/webman-aot-builder/wiki/SaiAdmin-Compatibility)。要把**整个** `dist-aot/` 部署到 Linux amd64 目标机，并按 [Linux 目标机验收](https://github.com/supdger/webman-aot-builder/wiki/Linux-Acceptance) 检查启动和业务接口；开发电脑上的 `verify` 不代替目标机验收。

若看到 `[ERROR] project:`，先用 `Get-Location`（Windows）或 `pwd`（Mac）核对当前位置，再进入真正的项目根目录。项目错误不会靠在错误目录运行 `--repair` 解决。组件下载失败时，在网络恢复后于项目根目录重跑 `doctor`；已校验组件可复用。网络持续不可用就使用对应平台完整包。若只想检查、不自动准备组件，运行 `webman-aot doctor --check`。

## 4. 卸载与旧版命令

回到**v0.2.1 安装包解压目录**，即直接包含 `uninstall.sh` 或 `uninstall.ps1` 的目录。若已删除解压目录，可重新解压同平台的 v0.2.1 安装包，再运行其中的卸载脚本。默认卸载程序和命令入口，保留新版用户数据（包括已下载的组件和备份）；确认要清除新版用户数据时才加 `--purge`（Mac）或 `-Purge`（Windows）。卸载不会删除你的 Webman 项目或 `dist-aot/`。

**macOS「终端」：**进入直接包含 `uninstall.sh` 的解压目录后执行：

```sh
./uninstall.sh
```

**Windows PowerShell：**进入直接包含 `uninstall.ps1` 的解压目录后执行：

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\uninstall.ps1
```

v0.1.3 和 v0.2.1 **都使用短命令 `webman-aot`**，所以安装或卸载后都要用 `webman-aot version` 判断当前调用的是谁。v0.2.1 的用户数据在 `webman-aot-builder` 目录；v0.1.3 的旧数据在独立的 `webman-aot` 目录。新版安装器不会迁移旧组件缓存；旧版 `webman-aot self-update` 也不会安装 v0.2.1。需要卸载旧版时，使用 [v0.1.3 Release](https://github.com/supdger/webman-aot-builder/releases/tag/v0.1.3) 的旧卸载脚本。卸载新版可能恢复安装前原有的同名命令入口，仍以版本输出为准。

## 常见问题

- **`webman-aot version` 不是 `0.2.1`：**关闭并重开终端或 PowerShell，检查上面给出的命令位置；Windows 用 `Get-Command webman-aot | Select-Object Source`，Mac 用 `command -v webman-aot`。先解决 `PATH` 冲突再构建。
- **下载或 SHA-256 校验失败：**检查下载文件和对应平台的 [SHA256SUMS](https://github.com/supdger/webman-aot-builder/releases/download/v0.2.1/SHA256SUMS)，重新下载；不要用源码 ZIP 代替安装包。
- **`doctor` 不健康：**看具体 `[ERROR]`。`project` 错误先换到自己的 Webman 项目根目录；组件错误按提示检查网络并重跑 `doctor`。完整包也要在项目目录运行 `doctor` 并确认 `Result: healthy`。
- **Linux 上不能运行安装包：**这是开发电脑的构建工具；复制构建出的整个 `dist-aot/` 到 Linux amd64 目标机，并做目标机验收。
