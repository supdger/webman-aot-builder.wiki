# 从 v0.2.3 源码制作工具安装包

本页给需要修改或自行打包 Webman AOT Builder 的维护者。普通用户编译自己的 Webman / SaiAdmin 项目，请按 [v0.2.3 安装指南](https://github.com/supdger/webman-aot-builder/wiki/Install) 使用已发布安装包。

下列步骤固定到公开 `v0.2.3` tag，对应提交 `70b1344d18ea137f9d3c72fcee80c2c4b2885282`。必须从源码根目录执行，该目录直接包含 `tools/`、`src/` 和锁文件。两平台都需要 Git 和网络；新建源码目录，不覆盖已有工作区。构包前会检查提交和工作区：有本地修改时停止。本地修改后的自制包不等同于官方发布包，不能只靠相同版本或 revision 宣称一致。

本页制作的是**工具安装包**，尚未构建你的业务项目。它复用公开、受摘要锁定的第三方 PHP 和编译组件，**不代表从空白电脑重新编译所有 PHP 依赖**。旧版步骤保留在 [v0.2.0 历史构包记录](https://github.com/supdger/webman-aot-builder/wiki/Build-from-source-0.2.0)。

## Windows x64：Windows PowerShell

需要 Windows x64、Git，以及系统提供的 `curl.exe` 和 `C:\Windows\System32\tar.exe`。脚本会在源码所在磁盘创建临时目录，该磁盘须可写；完整包的临时安装至少需要 4 GiB 可用空间。无需预装 PHP。

在准备存放源码的普通文件夹打开 **Windows PowerShell**，执行：

```powershell
$ErrorActionPreference = 'Stop'
git clone --branch v0.2.3 --depth 1 https://github.com/supdger/webman-aot-builder.git webman-aot-builder-0.2.3-source
if ($LASTEXITCODE -ne 0) { throw 'Source clone failed.' }
Set-Location -LiteralPath .\webman-aot-builder-0.2.3-source
Get-Location
$revision = git rev-parse HEAD
if ($LASTEXITCODE -ne 0) { throw 'Unable to read source revision.' }
$revision = $revision.Trim()
if ($revision -ne '70b1344d18ea137f9d3c72fcee80c2c4b2885282') { throw "Unexpected source revision: $revision" }
$changes = @(git status --porcelain)
if ($LASTEXITCODE -ne 0) { throw 'Unable to check source status.' }
if ($changes.Count -ne 0) { throw 'Source has local changes; use a fresh v0.2.3 checkout for these steps.' }
Write-Output "[source] Clean v0.2.3 source: $revision"
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\tools\build-windows-installer.ps1 -Revision $revision
if ($LASTEXITCODE -ne 0) { throw 'Windows source build failed.' }
```

脚本自动下载并校验以下输入，已验证的文件会保存在 `dist\installer-inputs` 并可复用：

- 官方 Windows PHP 8.4.25 ZIP，地址和摘要见 [`installer/runtime.lock.json`](https://github.com/supdger/webman-aot-builder/blob/v0.2.3/installer/runtime.lock.json)。
- TypePHP 0.9.2 源码，地址和摘要见 [`toolchain.lock.json`](https://github.com/supdger/webman-aot-builder/blob/v0.2.3/toolchain.lock.json)。
- [v0.2.3 Windows 精简组件](https://github.com/supdger/webman-aot-builder/releases/download/v0.2.3/webman-aot-builder-0.2.3-windows-x86_64-components.zip)，摘要见 [`toolchain/minimal-components.lock.json`](https://github.com/supdger/webman-aot-builder/blob/v0.2.3/toolchain/minimal-components.lock.json)。

看到 `[OK] Temporary installation runs: webman-aot 0.2.3` 和 `[OK] Windows installer source build finished in ... seconds.`，且命令退出成功，才表示构包及临时安装版本自检通过。输出为 `dist\source-build\webman-aot-builder-0.2.3-windows-x86_64.zip`；脚本也打印 ZIP 的 SHA-256。临时安装不改用户 `PATH`，结束时清理本次临时目录。

需要完整包时，在**同一个 PowerShell 和源码根目录**继续执行，复用上面的 `$revision`：

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\tools\build-windows-installer.ps1 -Flavor full -Revision $revision
if ($LASTEXITCODE -ne 0) { throw 'Windows full source build failed.' }
```

输出文件名为 `webman-aot-builder-0.2.3-full-windows-x86_64.zip`。下载失败时看原始错误，网络恢复后重跑同一构包命令；脚本复用校验通过的输入，并在上游支持时续传未完成下载。

## macOS Apple Silicon：macOS「终端」

需要 macOS arm64、Git、系统 `curl`、`tar` 和 `shasum`。以下流程使用公开 v0.2.3 重链接材料里已锁定的 PHP 程序和许可文件，**不需要先自行构建 CLI PHP 或编译驱动**。

在准备存放源码的文件夹打开 **macOS「终端」**，执行；成功后终端位于新源码根目录：

```sh
git clone --branch v0.2.3 --depth 1 https://github.com/supdger/webman-aot-builder.git webman-aot-builder-0.2.3-source &&
cd webman-aot-builder-0.2.3-source &&
pwd
```

若克隆失败就停止，处理 Git 的错误后再试，不要在其他目录执行后续命令。在该源码根目录运行下面的**轻量包**步骤：

```sh
(
  set -e
  revision=$(git rev-parse HEAD)
  [ "$revision" = '70b1344d18ea137f9d3c72fcee80c2c4b2885282' ] || { echo "Unexpected source revision: $revision" >&2; exit 1; }
  changes=$(git status --porcelain)
  [ -z "$changes" ] || { echo 'Source has local changes; use a fresh v0.2.3 checkout for these steps.' >&2; exit 1; }
  echo "[source] Clean v0.2.3 source: $revision"
  mkdir -p dist/installer-inputs
  curl -fL --progress-bar https://github.com/supdger/webman-aot-builder/releases/download/v0.2.3/webman-aot-builder-0.2.3-macos-php-relink-materials.tar.gz -o dist/installer-inputs/macos-php-relink-materials.tar.gz
  printf '%s  %s\n' 380880904e1aaa444d1c3485eb0a2733d47bc4fd8ec6e2fd7499ed45d384eeda dist/installer-inputs/macos-php-relink-materials.tar.gz | shasum -a 256 -c -
  curl -fL --progress-bar https://github.com/supdger/webman-aot-builder/releases/download/v0.2.3/webman-aot-builder-0.2.3-macos-arm64-components.zip -o dist/installer-inputs/webman-aot-builder-0.2.3-macos-arm64-components.zip
  printf '%s  %s\n' d37c3b818d0dd93aea7442f58d3ddc618b669d3f585c7b23a99580d2e59f63ab dist/installer-inputs/webman-aot-builder-0.2.3-macos-arm64-components.zip | shasum -a 256 -c -
  curl -fL --progress-bar https://github.com/swoole/typephp/archive/refs/tags/v0.9.2.tar.gz -o dist/installer-inputs/v0.9.2.tar.gz
  printf '%s  %s\n' 7e5fe3549397e819c20b82c4586af5cad7cb03d6743d86fbca5094d629894902 dist/installer-inputs/v0.9.2.tar.gz | shasum -a 256 -c -
  materials=dist/installer-inputs/macos-runtime-materials
  echo '[extract] Preparing locked Mac runtime and license inputs ...'
  mkdir "$materials"
  tar -xzf dist/installer-inputs/macos-php-relink-materials.tar.gz -C "$materials"
  runtime="$materials/webman-aot-builder-v0.2.0-release/artifacts"
  echo '[build] Packaging v0.2.3 macOS light installer ...'
  "$runtime/php-macos" -n tools/package-installers.php \
    --platform=macos-arm64 \
    --mac-runtime="$runtime/php-macos" \
    --mac-compiler-driver="$runtime/php-compiler" \
    --mac-runtime-license-dir="$materials/webman-aot-builder-spc-2.8.5/buildroot/source-licenses" \
    --php-source-archive="$materials/webman-aot-builder-spc-2.8.5/downloads/php-8.4.25.tar.xz" \
    --typephp-source-archive=dist/installer-inputs/v0.9.2.tar.gz \
    --minimal-component=dist/installer-inputs/webman-aot-builder-0.2.3-macos-arm64-components.zip \
    --flavor=small \
    --output=dist/source-build \
    --revision="$revision"
)
```

重链接材料中的 `webman-aot-builder-v0.2.0-release` 是保留的第三方运行时材料目录名；这些输入的实际摘要仍匹配 v0.2.3 的运行时锁。本次工具源码与输出版本取自上面固定的 **v0.2.3** checkout，不是旧版工具源码。

成功时命令输出 JSON，`revision` 应为 `70b1344d18ea137f9d3c72fcee80c2c4b2885282`，`packages` 中包含归档路径、大小和 SHA-256。轻量包为 `dist/source-build/webman-aot-builder-0.2.3-macos-arm64.tar.gz`。摘要或构包失败就停止，保留原始错误；材料解压目录须是新目录，不覆盖已有输入。

需要完整包时，在**同一个源码根目录**执行下面的完整命令；复用已经下载并解压的输入，不重复下载或解压：

```sh
(
  set -e
  revision=$(git rev-parse HEAD)
  [ "$revision" = '70b1344d18ea137f9d3c72fcee80c2c4b2885282' ] || { echo "Unexpected source revision: $revision" >&2; exit 1; }
  changes=$(git status --porcelain)
  [ -z "$changes" ] || { echo 'Source has local changes; use a fresh v0.2.3 checkout for these steps.' >&2; exit 1; }
  materials=dist/installer-inputs/macos-runtime-materials
  runtime="$materials/webman-aot-builder-v0.2.0-release/artifacts"
  echo '[build] Packaging v0.2.3 macOS full installer ...'
  "$runtime/php-macos" -n tools/package-installers.php \
    --platform=macos-arm64 \
    --mac-runtime="$runtime/php-macos" \
    --mac-compiler-driver="$runtime/php-compiler" \
    --mac-runtime-license-dir="$materials/webman-aot-builder-spc-2.8.5/buildroot/source-licenses" \
    --php-source-archive="$materials/webman-aot-builder-spc-2.8.5/downloads/php-8.4.25.tar.xz" \
    --typephp-source-archive=dist/installer-inputs/v0.9.2.tar.gz \
    --minimal-component=dist/installer-inputs/webman-aot-builder-0.2.3-macos-arm64-components.zip \
    --flavor=full \
    --output=dist/source-build \
    --revision="$revision"
)
```

输出为 `dist/source-build/webman-aot-builder-0.2.3-full-macos-arm64.tar.gz`；JSON 中的 revision 仍应为同一固定提交。

## 验证本地新包

构包成功不等于业务项目可用，也不保证归档字节与正式 Release 相同。以下从**源码根目录**解压自己刚生成的轻量包并安装到默认位置；包内安装脚本校验本包的 `payload-manifest.sha256`。不要重新下载官方安装包，也不要拿正式 Release 的外层 ZIP/tar.gz 摘要去校验自制包。需要完整包时，把以下 `$package` / `package` 文件名改为上文对应的 `-full-` 文件名。解压目录必须未存在；验证另一个包时，为 `$extract` / `extract` 指定一个新目录，不覆盖上次内容。

**Windows PowerShell：**

```powershell
$ErrorActionPreference = 'Stop'
$package = '.\dist\source-build\webman-aot-builder-0.2.3-windows-x86_64.zip'
$extract = '.\dist\source-install-windows'
if (Test-Path -LiteralPath $extract) { throw "Extraction directory already exists: $extract. Choose a new directory; do not merge package contents." }
Write-Output "[extract] Extracting local package: $package"
Expand-Archive -LiteralPath $package -DestinationPath $extract -Verbose
$installScript = Join-Path $extract 'install.ps1'
powershell.exe -NoProfile -ExecutionPolicy Bypass -File $installScript
if ($LASTEXITCODE -ne 0) { throw 'Local package installation failed.' }
```

**macOS「终端」：**

```sh
(
  set -e
  package=dist/source-build/webman-aot-builder-0.2.3-macos-arm64.tar.gz
  extract=dist/source-install-macos
  echo "[extract] Extracting local package: $package"
  mkdir "$extract"
  tar -xzvf "$package" -C "$extract"
  "$extract/install.sh"
)
```

安装成功应显示 `Installation completed in ... seconds.`。安装后的命令位置、`PATH` 与版本检查按 [当前安装指南](https://github.com/supdger/webman-aot-builder/wiki/Install) 的安装后说明核对；该链接不用于下载或验证自制包的外层摘要。

安装后用 `webman-aot version` 确认 0.2.3，在任意目录运行普通 `webman-aot doctor`。轻量包自动准备缺失组件，无需 `--repair`；完整包离线准备。再到**自己的 Webman 项目根目录**运行 `webman-aot build` 和 `webman-aot verify`。Linux 目标机启动与业务接口仍须单独验收。

本页 macOS 轻量包步骤已从新建的固定 tag checkout 和公开输入实际构包，核对 137 个 payload 摘要，并通过隔离安装和 0.2.3 版本检查。本轮未重复执行 Windows 源码构包或 macOS 完整包命令；Windows 复用同脚本和锁定输入的 [正式构包 CI 记录](https://github.com/supdger/webman-aot-builder/actions/runs/36367331390)，完整包的既有构包与安装结果见 [v0.2.3 验证范围](https://github.com/supdger/webman-aot-builder/wiki/Release-0.2.3)。这些记录不代表每次本地源码构包都已通过。
