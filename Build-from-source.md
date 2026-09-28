# 从源码制作 Webman AOT Builder 安装包

> **历史构包步骤，固定 v0.2.0。** 本页保留旧版源码构包方法，不作为当前安装入口。新安装或旧版升级请使用 [v0.2.3 安装指南](https://github.com/supdger/webman-aot-builder/wiki/Install)。

本页给维护历史版本的人。只想编译自己的 Webman 项目，请使用 [v0.2.3 安装指南](https://github.com/supdger/webman-aot-builder/wiki/Install) 下载当前安装包；不必克隆源码。以下构包说明基于已发布的 [v0.2.0 源码](https://github.com/supdger/webman-aot-builder/tree/v0.2.0)，构包结果是本地新产物，需要自行验收，不能据此声称与 Release 资产逐字节相同。

## 源码能做什么

本仓库提供工具源码、两个平台的安装脚本、打包脚本和
[锁定的运行时版本及 SHA-256](https://github.com/supdger/webman-aot-builder/blob/v0.2.0/installer/runtime.lock.json)。
安装包不是 GitHub 的「Code → Download ZIP」：它还要加入第三方 PHP
运行时。`tools/package-installers.php` 只收录工具运行必需的文件，不会把
整个源码仓库塞进安装包。Mac 和 Windows 安装包都用来**在开发电脑上**
编译 Linux amd64 程序；Windows 安装包不会生成 Windows exe。

Windows 脚本会自动取得所需输入并校验；Mac 仍需按下文准备锁定的运行时
和编译驱动。仅把源码 ZIP 解压不会自动得到可安装的归档。所有输入须符合
锁文件中的 SHA-256；不符时脚本停止，不能用其他版本凑数。

### Windows：从源码一条命令构包并自检

在 Windows x64 上从 [v0.2.0 Release](https://github.com/supdger/webman-aot-builder/releases/tag/v0.2.0) 下载对应版本的源码 ZIP
，解压后打开能直接看到 `tools` 和 `src` 的源码根目录。在文件夹地址栏输入
`powershell` 并回车，然后原样运行：

```powershell
powershell -ExecutionPolicy Bypass -File .\tools\build-windows-installer.ps1
```

如果使用本地 Git 克隆，应切换到 `v0.2.0` 标签对应的源码，再运行上面的命令；不要把后续 `main` 修订与本页固定版本步骤混用。如果目录不是 Git 克隆、更新失败或有本地修改，
不要强行覆盖；改用当前源码 ZIP，解压到**新文件夹**运行。

**不用下载发布安装包或 `SHA256SUMS.txt`，也不用修改命令中的路径和版本。**
首次运行会下载并校验锁定的 Windows PHP、TypePHP 源码与精简编译组件；
精简组件也可用 `-MinimalComponent` 指定已下载且与锁文件摘要一致的本地 ZIP。
以后会复用
摘要符合锁文件的缓存。随后脚本从本仓库源码生成
`dist/source-build/webman-aot-builder-0.2.0-windows-x86_64.zip`，检查 ZIP 内的
文件清单，在一次性目录解压、安装并运行 `webman-aot-builder version`。过程会
显示 `[prepare]`、`[download]`、`[build]`、`[verify]` 状态和耗时；
只有看到 `[OK] Temporary installation runs: webman-aot-builder 0.2.0` 且命令
退出码为 0，才算**工具安装包构建与本机安装自检通过**。一次性安装目录
会清理，不会改你的用户 `PATH`；生成的 ZIP 留在 `dist/source-build/`。

这个自检不依赖 GitHub Release，也**不证明新构建包与已发布包逐文件相同**，
更不等于用它编译 Webman 项目或完成 Linux 业务验收。维护者如果确实要
比较两个本地 ZIP，可以另用可选的 `-Compare` 参数指定参考包；
普通源码构建者不需要这一步。
当前源码生成的 `webman-aot-builder-...` 包与已发布的 v0.1.3
`webman-aot-...` 包属于不同命名代际；用当前源码配合 `-Compare` 对照旧包，
预期会因包内容或文件路径差异而失败。历史 `-CompareRelease` 和逐文件对照
证据只记录当时旧命名源码与发布包的一致性，不是当前改名源码的对照结果；
不要据此改写历史记录，也不要把它们当成本次对照通过的证明。

Mac 安装包仍需下述锁定的 Mac 运行时及编译驱动输入；这条命令只负责
Windows 安装包。
需要把同一精简组件放入 Windows 完整包时，在同一源码目录运行：

```powershell
powershell -ExecutionPolicy Bypass -File .\tools\build-windows-installer.ps1 -Flavor full
```

完整包输出文件名含 `-full-`；轻量包和完整包通过同一个
`toolchain/minimal-components.lock.json` 校验相同组件。首次准备组件需要联网；
已在本地准备过时，两个命令会复用已校验的缓存。

## macOS Apple Silicon：先选你要做的事

**只想在 Mac 上使用工具编译 Webman 项目：**不需要本页的源码构包步骤。
从目标仓库 `supdger/webman-aot-builder` 的 Release 下载已发布的 v0.2.0 安装包；按
[安装步骤](https://github.com/supdger/webman-aot-builder/wiki/Install-0.2.0)解压、安装，再使用
`webman-aot-builder`。已发布的 v0.1.3 历史包仍可从
[旧版 Release](https://github.com/supdger/webman-aot-builder/releases/tag/v0.1.3)取得，
但它安装的是旧命令 `webman-aot`，不是本次构建的新版。

**想从本仓库源码重新制作 Mac 工具安装包：**目前还不是 Windows 那样的
一条命令。最难取得的输入是由 `static-php-cli 2.8.5` 构建、摘要与
[运行时锁文件](https://github.com/supdger/webman-aot-builder/blob/v0.2.0/installer/runtime.lock.json)完全一致的 Mac CLI PHP，
以及它对应的第三方许可文件。本仓库有锁文件、规范化脚本、编译驱动脚本和
打包脚本，**没有从空白 Mac 自动构建该 CLI 并取得许可文件的完整脚本**。
没有这两项输入，下面的打包命令不能成功；不要把已发布安装包中的 PHP
冒充独立源码构建结果。

### 1. 在源码根目录备齐输入

下面的路径都相对于本仓库根目录（能直接看到 `tools/` 和 `src/` 的目录）。
先准备这些文件；它们不会提交进 Git：

| 路径 | 从哪里来 |
| --- | --- |
| `dist/installer-inputs/php-8.4.25.tar.xz` | [`toolchain.lock.json`](https://github.com/supdger/webman-aot-builder/blob/v0.2.0/toolchain.lock.json) 的 `php-source` 官方源码归档 |
| `dist/installer-inputs/v0.9.2.tar.gz` | 同一锁文件的 `typephp-source` 源码归档 |
| `dist/installer-inputs/php-macos-upstream` | 用 `static-php-cli 2.8.5` 在新版锁定的 `/private/tmp/webman-aot-builder-spc-2.8.5` 路径构建的原始 Mac CLI PHP |
| `dist/installer-inputs/source-licenses/` | **同一次** CLI 构建产出的第三方许可文件目录，不能是空目录 |
| `dist/installer-inputs/webman-aot-builder-0.2.0-macos-arm64-components.zip` | 从 [v0.2.0 Release](https://github.com/supdger/webman-aot-builder/releases/tag/v0.2.0) 下载的 Mac 精简组件，由下方命令按锁文件核验摘要。不要把 v0.1.3 旧组件仅改名后当作新版输入 |

前两个公开归档可以直接在源码根目录下载；`curl` 会显示下载进度，后续脚本
仍会核对锁定的 SHA-256：

```sh
mkdir -p dist/installer-inputs
curl -fL --retry 3 \
  https://www.php.net/distributions/php-8.4.25.tar.xz \
  -o dist/installer-inputs/php-8.4.25.tar.xz
curl -fL --retry 3 \
  https://codeload.github.com/swoole/typephp/tar.gz/refs/tags/v0.9.2 \
  -o dist/installer-inputs/v0.9.2.tar.gz
curl -fL --retry 3 \
  https://github.com/supdger/webman-aot-builder/releases/download/v0.2.0/webman-aot-builder-0.2.0-macos-arm64-components.zip \
  -o dist/installer-inputs/webman-aot-builder-0.2.0-macos-arm64-components.zip
```

上方组件归档是 v0.2.0 发布资产；继续前将其摘要与锁文件核对。

Mac CLI 与同次构建的许可文件**不能靠上述下载命令得到**。v0.2.0 构建目标还要求
在 `/opt/webman-aot-builder/compiler-php` 和 `/usr/src/webman-aot-builder` 前缀下
重新构建，并使用 `org.webman-aot-builder.cli-php` 标识；旧 v0.1.3 二进制与锁值
不能只改名后复用。若还没有按新路径重建的 Mac CLI、更新后的摘要锁和同次构建的
许可文件，到这里应停止：[Mac 运行时源码与重链接材料](https://github.com/supdger/webman-aot-builder/wiki/MacOS-Runtime-Source)
包含 v0.2.0 的重链接材料，但它不是现成的安装包构建输入。


### 2. 转换已备齐的 Mac 输入

下面两条命令分别生成 `php-compiler`（只负责转换）和
`php-macos`（规范化后的工具运行时）。Mac 须有 Xcode 命令行工具及脚本
使用的系统构建依赖。`driver-work` 必须是新建的空目录，两个输出文件
必须事先不存在：

```sh
mkdir dist/installer-inputs/driver-work
sh tools/build-macos-compiler-driver.sh \
  dist/installer-inputs/php-8.4.25.tar.xz \
  dist/installer-inputs/php-compiler \
  dist/installer-inputs/driver-work
dist/installer-inputs/php-compiler tools/sanitize-macos-cli-runtime.php \
  dist/installer-inputs/php-macos-upstream \
  dist/installer-inputs/php-macos
```

脚本会检查 PHP 源码、原始 CLI、编译驱动的版本或摘要。摘要不符就停止，
不要关闭校验或换一个“差不多”的 PHP。重复运行前不要覆盖已有输出或
工作目录；换一个干净源码目录重新准备。

### 3. 只制作 Mac 安装包

四项原始输入和两个转换结果都备齐后，在同一源码根目录执行：

```sh
dist/installer-inputs/php-macos -n tools/package-installers.php \
  --platform=macos-arm64 \
  --mac-runtime=dist/installer-inputs/php-macos \
  --mac-compiler-driver=dist/installer-inputs/php-compiler \
  --mac-runtime-license-dir=dist/installer-inputs/source-licenses \
  --php-source-archive=dist/installer-inputs/php-8.4.25.tar.xz \
  --typephp-source-archive=dist/installer-inputs/v0.9.2.tar.gz \
  --minimal-component=dist/installer-inputs/webman-aot-builder-0.2.0-macos-arm64-components.zip \
  --flavor=small \
  --output=dist/installers \
  --revision=source-build
```

要生成完整包，用同一命令把 `--flavor=small` 改成 `--flavor=full`；
其余输入和精简组件不变。`php-macos` 含打包所需的 ZIP 扩展，
不能把上面命令的 PHP 换成不含 ZIP 的 `php-compiler`。

成功后应出现 `dist/installers/webman-aot-builder-0.2.0-macos-arm64.tar.gz`，命令输出
路径、大小和 SHA-256；没有 `[ERROR]` 且退出码为 0 才算打包步骤通过。
`--platform=macos-arm64` 表示**不需要 Windows PHP ZIP，也不会生成 Windows
安装包**。想同时制作两个平台的安装包，另需锁定的 Windows PHP ZIP；
Windows 单独构包请用上面的 Windows 命令。

`dist/` 被 Git 忽略：本机生成归档**不等于已经发布**。公开分发前还须核对
第三方许可，对新归档做安装及构建验收，再由维护者上传到
[新版仓库 Releases](https://github.com/supdger/webman-aot-builder/releases)。
候选归档留在本机 `dist/`，不等于公开发布。

## 精简组件如何维护

组件不是第二套编译器，也不需要另建仓库。维护者只在锁定的 TypePHP、
LLVM、PHPx SDK 或相关依赖确需升级时，用
`tools/build-minimal-component.php` 从已经按 `toolchain.lock.json` 验证
并准备好的本机工具链生成对应平台 ZIP。脚本会再次核对上游原始归档
SHA-256，并只收录已验证编译所需文件。把两个 ZIP 的摘要写入
`toolchain/minimal-components.lock.json` 后，轻量包按此锁下载，完整包
按此锁内置；同一版本的两种包不得使用不同组件。更新组件必须重做
Mac/Windows 安装、SaiAdmin 编译和 Linux 产物验收，不按日历无故重发。

## 验证新安装包

在相应系统上按[安装说明](https://github.com/supdger/webman-aot-builder/wiki/Install-0.2.0)从**新生成的安装包**
安装；安装脚本会自动校验包内文件，不需要另下载 `SHA256SUMS.txt`。
确认 `webman-aot-builder version` 和 `webman-aot-builder doctor`；
再在测试 Webman 项目中执行 `webman-aot-builder build`、
`webman-aot-builder verify`，
最后到 Linux 验证 `dist-aot/`。仅有两个归档文件不等于功能已经验收。
