# v0.2.0 下载安装与构建

> **历史版本，已由 v0.2.3 替代。** v0.2.0 的旧命令名与安装入口说明曾造成版本和终端混用。新安装或旧版升级请使用 [v0.2.3 安装指南](https://github.com/supdger/webman-aot-builder/wiki/Install)；下方保留当时步骤和证据，不作为当前安装建议。

Webman AOT Builder 在 **macOS Apple Silicon（arm64）** 或 **Windows x64** 开发电脑上运行，输出给 **Linux amd64** 使用的 `dist-aot/`。先在开发电脑安装工具，再进入自己的 Webman 项目目录构建。无需克隆工具仓库；GitHub 自动生成的 `Source code (zip)` 不是安装包。

## 1. 选安装包

| 开发电脑 | 轻量包（需要联网准备编译组件） | 完整包（内含组件，可离线准备） |
| --- | --- | --- |
| macOS Apple Silicon | [下载 macOS 轻量包](https://github.com/supdger/webman-aot-builder/releases/download/v0.2.0/webman-aot-builder-0.2.0-macos-arm64.tar.gz) | [下载 macOS 完整包](https://github.com/supdger/webman-aot-builder/releases/download/v0.2.0/webman-aot-builder-0.2.0-full-macos-arm64.tar.gz) |
| Windows x64 | [下载 Windows 轻量包](https://github.com/supdger/webman-aot-builder/releases/download/v0.2.0/webman-aot-builder-0.2.0-windows-x86_64.zip) | [下载 Windows 完整包](https://github.com/supdger/webman-aot-builder/releases/download/v0.2.0/webman-aot-builder-0.2.0-full-windows-x86_64.zip) |

首次使用、希望离线安装和准备编译组件，选完整包；磁盘和下载量有限、能联网，选轻量包。完整包安装位置至少需要 **4 GiB** 可用空间。两个平台的 `-components.zip` 是轻量包准备组件的输入，macOS `-php-relink-materials.tar.gz` 是许可证对应的源码与重链接材料；这三种都**不是安装包**。所有资产见 [v0.2.0 Release](https://github.com/supdger/webman-aot-builder/releases/tag/v0.2.0)。

## 2. 校验并安装

安装脚本会校验包内文件。下载前后想核对发布包本身，可用同一 Release 的 [SHA256SUMS.txt](https://github.com/supdger/webman-aot-builder/releases/download/v0.2.0/SHA256SUMS.txt)。以下命令将下载文件放在当前目录；已经通过浏览器下载的用户，先进入下载目录，再跳过对应代码块中的下载那一行，保留其余步骤。

### macOS Apple Silicon

在 Mac 上打开「终端」，只执行所选包对应的一段。以下命令可从任意目录开始：它下载、校验并解压安装包，进入解压目录后运行其中的 `./install.sh`。两种包使用同一个安装脚本；轻量包在有效的 Webman 项目根首次运行 `doctor` 时才会联网准备组件，完整包安装时直接离线准备。

**轻量包：**

```sh
(
  set -e
  package=webman-aot-builder-0.2.0-macos-arm64.tar.gz
  curl -fL --progress-bar "https://github.com/supdger/webman-aot-builder/releases/download/v0.2.0/$package" -o "$package"
  printf '%s  %s\n' d3fc01fd706fc200f07fca489990a4c61ca3ec6c341d5b7714a001654e2917e9 "$package" | shasum -a 256 -c -
  mkdir -p webman-aot-builder-0.2.0-small-install
  tar -xzf "$package" -C webman-aot-builder-0.2.0-small-install
  cd webman-aot-builder-0.2.0-small-install
  ./install.sh
)
```

**完整包：**

```sh
(
  set -e
  package=webman-aot-builder-0.2.0-full-macos-arm64.tar.gz
  curl -fL --progress-bar "https://github.com/supdger/webman-aot-builder/releases/download/v0.2.0/$package" -o "$package"
  printf '%s  %s\n' c49a8d3e4fc482914d5a433fbda5e3f88262327e537baaf59ffa45ed9d450e10 "$package" | shasum -a 256 -c -
  mkdir -p webman-aot-builder-0.2.0-full-install
  tar -xzf "$package" -C webman-aot-builder-0.2.0-full-install
  cd webman-aot-builder-0.2.0-full-install
  ./install.sh
)
```

校验必须输出 `<文件名>: OK`，安装必须输出 `Installation completed in ... seconds.`。安装默认在 `~/Library/Application Support/webman-aot-builder` 放程序，并把命令放在 `~/.local/bin`，写入 `~/.zprofile`。**关闭并重新打开终端**，然后运行：

```sh
webman-aot-builder version
```

如果当前终端暂时找不到命令，可先运行 `~/.local/bin/webman-aot-builder version`，再重开终端确认 `PATH` 生效。安装包只适用于 Apple Silicon Mac；Intel Mac 不受支持。

### Windows x64

在 Windows 上打开 **Windows PowerShell**（不是 CMD），只执行所选包对应的一段。以下命令可从任意目录开始：它下载、校验并解压安装包，进入解压目录后运行其中的 `install.ps1`。两种包使用同一个安装脚本；轻量包在有效的 Webman 项目根首次运行 `doctor` 时才会联网准备组件，完整包安装时直接离线准备。若已经解压，先在资源管理器中打开直接包含 `install.ps1` 的文件夹，在地址栏输入 `powershell` 并回车，然后运行 `powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\install.ps1`。

**轻量包：**

```powershell
$ErrorActionPreference = 'Stop'
$package = 'webman-aot-builder-0.2.0-windows-x86_64.zip'
Invoke-WebRequest -Uri "https://github.com/supdger/webman-aot-builder/releases/download/v0.2.0/$package" -OutFile $package
$expected = '375d75b64af0cfc2941000450ae87109276a02734484dcfa836de960e7612ffa'
$actual = (Get-FileHash -Algorithm SHA256 -LiteralPath $package).Hash.ToLowerInvariant()
if ($actual -ne $expected) { throw "SHA-256 mismatch: $package" }
Write-Output "SHA-256 OK: $package"
$extract = Join-Path $env:TEMP 'webman-aot-builder-0.2.0-small-install'
Expand-Archive -LiteralPath $package -DestinationPath $extract -Force
Set-Location -LiteralPath $extract
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\install.ps1
if ($LASTEXITCODE -ne 0) { throw 'Installation failed.' }
```

**完整包：**

```powershell
$ErrorActionPreference = 'Stop'
$package = 'webman-aot-builder-0.2.0-full-windows-x86_64.zip'
Invoke-WebRequest -Uri "https://github.com/supdger/webman-aot-builder/releases/download/v0.2.0/$package" -OutFile $package
$expected = '0c5f73a7f562582ad73f77594526e508b93865b40fcc063b864389f784d821a5'
$actual = (Get-FileHash -Algorithm SHA256 -LiteralPath $package).Hash.ToLowerInvariant()
if ($actual -ne $expected) { throw "SHA-256 mismatch: $package" }
Write-Output "SHA-256 OK: $package"
$extract = Join-Path $env:TEMP 'webman-aot-builder-0.2.0-full-install'
Expand-Archive -LiteralPath $package -DestinationPath $extract -Force
Set-Location -LiteralPath $extract
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\install.ps1
if ($LASTEXITCODE -ne 0) { throw 'Installation failed.' }
```

安装必须输出 `Installation completed in ... seconds.`。安装默认在 `%LOCALAPPDATA%\webman-aot-builder` 放程序，命令入口为其 `bin\webman-aot-builder.cmd`，并写入用户 `PATH`。**关闭并重新打开 PowerShell**，然后运行：

```powershell
webman-aot-builder version
```

如果当前终端暂时找不到命令，可先运行 `& "$env:LOCALAPPDATA\webman-aot-builder\bin\webman-aot-builder.cmd" version`，再重开终端确认 `PATH` 生效。Windows 安装包用于在 Windows 上**构建 Linux amd64 程序**，不会生成 Windows exe。

## 3. 在自己的 Webman 项目中构建

安装完成后，离开安装包解压目录，进入**自己的 Webman 项目根目录**。该目录应直接包含 `composer.json`、`composer.lock`、`start.php` 和 `app/` 文件夹，且 `composer.lock` 中锁定了 `workerman/webman-framework`。不要在 `webman-aot-builder` 工具源码仓库、`dist/source-build/` 或安装包解压目录运行 `doctor`、`build`、`verify`。

**Windows：**在资源管理器中打开自己的 Webman 项目根目录，在地址栏输入 `powershell` 并回车。新打开的 PowerShell 应显示该项目目录；执行：

```powershell
Get-Location
webman-aot-builder doctor
```

**macOS：**打开「终端」，输入 `cd `（末尾有空格），把自己的 Webman 项目文件夹从 Finder 拖进终端窗口，按回车；执行：

```sh
pwd
webman-aot-builder doctor
```

轻量包首次运行 `doctor` 时，**只有项目检查通过才会开始**联网下载、校验并准备锁定组件；终端会显示 `[repair]` 下载与准备进度。完整包在安装时已离线准备组件。等待 `doctor` 输出 `Result: healthy`，然后在**同一个项目根目录**依次运行：

```text
webman-aot-builder build
webman-aot-builder verify
```

如果这是 SaiAdmin 6.1.5 项目，把上面的构建命令换成 `webman-aot-builder build --profile=saiadmin`，详见 [SaiAdmin 兼容说明](https://github.com/supdger/webman-aot-builder/wiki/SaiAdmin-Compatibility)。`build` 成功后项目目录会出现 `dist-aot/`；`verify` 验证分发包结构与静态属性。把整个 `dist-aot/` 部署到 Linux amd64 目标机后，还要按 [Linux 目标机验收](https://github.com/supdger/webman-aot-builder/wiki/Linux-Acceptance) 检查启动、数据库和业务接口。

如果输出 `[ERROR] project: project profile detection failed`，先检查 `Get-Location`（Windows）或 `pwd`（Mac），回到上述真正的项目根目录，再运行 `doctor`；在错误目录原地重跑或加 `--repair` 都不会开始下载。若项目检查通过但组件下载失败，保留错误原文；网络恢复后在同一项目根目录重跑 `doctor`，已校验的组件可复用，部分下载会尝试续传。网络持续受限时，安装对应平台的完整包。只检查、不自动准备组件可运行 `webman-aot-builder doctor --check`。

## 卸载与从 v0.1.3 切换

回到**v0.2.0 安装包解压目录**运行其中的卸载脚本。默认只移除新版程序与命令入口；加 `--purge` / `-Purge` 才移除新版用户数据（组件和备份）。先备份想保留的数据。

```sh
# macOS：当前目录须直接有 uninstall.sh
./uninstall.sh
```

```powershell
# Windows：当前目录须直接有 uninstall.ps1
powershell -ExecutionPolicy Bypass -File .\uninstall.ps1
```

v0.1.3 用旧命令 `webman-aot` 和旧数据根；v0.2.0 用新命令 `webman-aot-builder` 与独立数据根。安装 v0.2.0 后先运行 `webman-aot-builder version`、`doctor`、`build`、`verify`；需要卸载旧版时再用[旧版 Release](https://github.com/supdger/webman-aot-builder/releases/tag/v0.1.3) 内的旧卸载脚本。旧版 `webman-aot self-update` 不会安装新版。新版安装器不读取、覆盖或迁移旧缓存，也不会删除 Webman 项目或 `dist-aot/`。

## 常见问题

- **找不到 `webman-aot-builder`：**关闭并重新打开终端；Mac 检查 `~/.local/bin/webman-aot-builder`，Windows 检查 `$env:LOCALAPPDATA\webman-aot-builder\bin\webman-aot-builder.cmd`。不要把旧命令 `webman-aot` 当成新版。
- **下载或 SHA-256 校验失败：**检查网络与文件名，重新下载；不要跳过校验，也不要用源码 ZIP 代替安装包。
- **`doctor` 不是 healthy：**先看具体 `[ERROR]` 项。`project` 错误先切换到自己的 Webman 项目根，不能在当前错误目录靠 `--repair` 解决；组件下载错误则检查网络，恢复后在项目根重跑 `doctor`，持续受限时用对应平台完整包。保留错误原文定位失败阶段。
- **当前目录的项目检查失败：**确认直接包含 `composer.json`、`composer.lock`、`start.php`、`app/`，并且 `composer.lock` 锁定 `workerman/webman-framework`；不要把工具源码或安装包解压目录当作 Webman 项目。
- **Linux 上不能运行：**开发电脑安装包不能直接放到 Linux；应复制项目的整个 `dist-aot/`，并按 [Linux 目标机验收](https://github.com/supdger/webman-aot-builder/wiki/Linux-Acceptance) 检查架构、静态链接和业务依赖。
