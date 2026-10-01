# 安装入口

当前安装流程用于开发验证，已知使用问题见[开发状态](History)。根据开发机选择[macOS Apple Silicon 安装](Install-macOS)或[Windows x64 安装](Install-Windows)。两平台均构建 Linux amd64 产物。

安装引导可直接构建一个项目。以后独立构建时，使用[Webman 指南](Build-Webman)或[SaiAdmin 指南](Build-SaiAdmin)。安装位置、升级和卸载见[升级与卸载](Upgrade-Uninstall)。

发布记录与历史验证边界见[开发状态与历史记录](History)。本页保留原 `Install` 地址。


## Composer 全局入口（0.3.5）

Composer 入口与仓库标签共用 0.3.5，使用固定的 0.3.2 完整运行时；可安装版本以 [Packagist 包页面](https://packagist.org/packages/supdger/webman-aot-builder)为准。支持 macOS Apple Silicon / Windows x64 构建宿主，需要系统 PHP 8.1+ 和 Composer；macOS 还需 curl/tar，Windows 需 curl.exe 和 Windows PowerShell 5.1。新入口已在 PHP 8.4/macOS 验证，PHP 8.1 与 Windows 真机验收尚未完成。

工具归属为 supdger，SaiAdmin 表示业务兼容生态。已安装旧 `saiadmin/webman-aot-builder` 时，先 `composer global remove saiadmin/webman-aot-builder`，再安装下面的正确包；[迁移与清理步骤](Upgrade-Uninstall)。

```sh
composer global require supdger/webman-aot-builder:^0.3.5
composer global config bin-dir --absolute
```

将输出的 bin 目录加入终端 PATH。已有旧版同名命令时，Composer bin 目录须放在旧目录之前；也可直接使用代理完整路径。先确认新入口版本：

macOS：

```sh
aot_bin="$(composer global config bin-dir --absolute)"
"$aot_bin/webman-aot" --version
```

Windows PowerShell：

```powershell
$aotBin = (composer global config bin-dir --absolute).Trim()
& (Join-Path $aotBin 'webman-aot.bat') --version
```

应显示入口 0.3.5、目标构建器 0.3.2；`--version` 不联网，也不表示运行时已安装。0.3.5 是仓库标签和 Composer 命令入口版本，完整运行时固定为已验收的 0.3.2，不重打旧版资源。Composer 默认取得原 Release 的小入口 ZIP，`--prefer-source` 会取得整个源码仓库。仅入口的补充发行不设为 latest，原 setup 完整资源入口继续保留。

在包含 `composer.json`、`composer.lock`、`start.php` 的项目根目录运行 `webman-aot build`；SaiAdmin 使用 `webman-aot build --profile=saiadmin`。项目依赖需先安装。首次交互执行会准备完整运行时，显示下载、校验和安装进度，准备成功后在原目录执行原参数。后续可运行 `webman-aot doctor` 检查环境。

网络连续失败时入口显示对应完整包文件名与下载链接，下载后按回车检查常规 Downloads，或拖入完整路径；自定义下载目录请明确输入。也可离线准备：

```sh
webman-aot setup --archive="/完整安装包路径" --non-interactive
```

完整包必须来自 [v0.3.2](https://github.com/supdger/webman-aot-builder/releases/tag/v0.3.2)，文件为 `webman-aot-builder-0.3.2-full-macos-arm64.tar.gz` 或 `webman-aot-builder-0.3.2-full-windows-x86_64.zip`；入口校验固定大小、SHA-256、版本和平台。`components.zip` 不是安装器，不能替代完整包。无镜像自动切换，也不提供编译断点续跑。

默认私有目录为 macOS 的 `~/Library/Application Support/webman-aot-composer` 或 Windows 的 `%LOCALAPPDATA%/webman-aot-composer`，不会覆盖旧安装、不改系统 PATH。需要隔离目录时使用 `webman-aot setup --state-dir="目录" --archive="完整包路径" --non-interactive`；后续命令的全局选项须前置：`webman-aot --state-dir="目录" --non-interactive doctor`。已有运行时但没有本入口所有权标记的目录会被拒绝接管。

非交互环境缺资源会清晰退出而不等待输入；可以先执行 `webman-aot setup --yes --non-interactive` 在线准备，或用上述离线包命令。

## v0.3.2 选包与结果

文件名中 `macos-arm64` / `windows-x86_64` 表示**开发机**；最终产物目标为 Linux amd64。第一次安装优先选 setup，运行后按菜单选轻量包或完整包、确认安装，再输入已完成 Composer 依赖安装的项目根目录。

| 文件名后缀或资产 | 用途 |
| --- | --- |
| `macos-arm64-setup.zip` | macOS Apple Silicon 推荐入口；解压运行 `.command`。 |
| `windows-x86_64-setup.cmd` | Windows x64 推荐入口；运行 `.cmd`。 |
| 不含 `full` 的平台安装包 | 轻量包；首次准备编译组件需要联网。 |
| 含 `full` 的平台安装包 | 完整包，内置编译组件；项目 Composer 依赖与构建文件须预先准备，不等于业务完全离线。 |
| `components.zip` | 工具自动获取的编译组件，不能独立安装工具。 |
| `derived-linux-x86_64-sdk.tar.xz` | 本项目重建的 Linux 目标 SDK，供维护者源码重建；普通用户不用单独下载。 |
| `SHA256SUMS` | 九项下载资产的校验清单；setup 自动校验所选安装包。 |
| GitHub `Source code` | 工具源码，直接安装请选择 setup 或安装包。 |

资产与公开状态以 [v0.3.2 Release](https://github.com/supdger/webman-aot-builder/releases/tag/v0.3.2) 为准。

构建会显示阶段及编译器的实际文件计数。持续无输出时显示存活状态、已用时间和无输出时长，工作进度仍未知，不能推断卡死或预计完成时间。成功时显示 `dist-aot/` 位置；失败保留原始错误、耗时、退出码和本机日志位置，可重试、重选项目或结束。本机校验不能代替 Linux 的启动、数据库与业务验收。

## macOS 首次双击被系统拦截

首次双击 `setup.command` 或 `install.command`，可能看到“未打开”或“Apple 无法验证”提示。先确认文件来自本项目 [正式发行页](https://github.com/supdger/webman-aot-builder/releases/latest)，并用同一版本的 `SHA256SUMS` 核对下载文件，然后按以下步骤操作：

1. 在提示窗口点 **“完成”**，保留文件，不要点“移到废纸篓”。

   ![首次打开 install.command 时，点“完成”保留文件](https://raw.githubusercontent.com/supdger/webman-aot-builder/main/docs/images/macos-install-unverified.png)

2. 打开苹果菜单 → **系统设置 → 隐私与安全性**，向下滚动到 **“安全性”**。
3. 找到“已阻止 `install.command`（或 `setup.command`）”的提示，确认文件名后点 **“仍要打开”**。

   ![在“隐私与安全性”的“安全性”中，为 install.command 点“仍要打开”](https://raw.githubusercontent.com/supdger/webman-aot-builder/main/docs/images/macos-install-open-anyway.png)

4. 按系统提示再次确认“打开”或“仍要打开”，并完成登录密码或 Touch ID 验证。若终端未自动出现，回到解压目录，再双击同一个 `.command`。
5. 终端打开后，按安装器提示继续。

若找不到“仍要打开”，重新双击一次文件，再回到该设置页面；该按钮通常只在尝试打开后约一小时内显示。详见 [Apple 官方说明](https://support.apple.com/zh-cn/102445)。以上步骤适用于“无法验证”提示；若提示“将损坏你的电脑”或“文件已损坏”，请停止安装，重新下载并核对校验值。


需要先清理多个历史版本再使用 Composer 时，按[升级与卸载](Upgrade-Uninstall)运行 Composer 代理的完整路径；逐项确认旧原生项，保留 Composer 全局包。原生 0.3.2 完整包没有本次新增的逐项卸载命令。
