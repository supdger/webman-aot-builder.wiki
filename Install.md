# 安装入口

当前安装流程用于开发验证，已知使用问题见[开发状态](History)。根据开发机选择[macOS Apple Silicon 安装](Install-macOS)或[Windows x64 安装](Install-Windows)。两平台均构建 Linux amd64 产物。

安装引导可直接构建一个项目。以后独立构建时，使用[Webman 指南](Build-Webman)或[SaiAdmin 指南](Build-SaiAdmin)。安装位置、升级和卸载见[升级与卸载](Upgrade-Uninstall)。

发布记录与历史验证边界见[开发状态与历史记录](History)。本页保留原 `Install` 地址。


## 选择一种开始方式

三种方式均先准备目标项目的 Composer 依赖和 `vendor/`，最后选择包含 `composer.json`、`composer.lock`、`start.php`、`app/` 的后端根目录；构建和本机校验成功后显示 `dist-aot/` 位置。

- **方式一：Composer**：开发机有 PHP 8.1+、Composer 2.5.3+；按本页下方命令安装 `supdger/webman-aot-builder`，首次信任后自动识别系统、准备运行时，再选择项目。
- **方式二：安装包**：从[最新 Release](https://github.com/supdger/webman-aot-builder/releases/latest)取得对应开发机 setup。Mac setup ZIP 解压后双击 `.command`；Windows 双击 setup `.cmd`；选轻量/完整包、安装并选择项目。见[Mac 安装](Install-macOS)或[Windows 安装](Install-Windows)。
- **方式三：源码编译**：同样的开发机；锁定材料需联网；在 GitHub 仓库 Code → Download ZIP 后解压，进入含 `build.command`、`build.cmd` 的源码根目录。Mac 运行 `sh ./build.command`，Windows PowerShell 运行 `.\build.cmd`；构包校验后确认安装并选择项目。详见[源码构建指南](Build-from-source)。

## 方式一：Composer

包名为 `supdger/webman-aot-builder`，入口 0.4.3 使用锁定的 0.4.3 完整运行时。开发机需系统 PHP 8.1+、Composer 2.5.3+，以及 macOS curl/tar 或 Windows curl.exe/PowerShell 5.1。PHP 8.4/Composer 2.9.5/macOS 已验证；配套原生运行时的 Windows CI 安装与续编已通过，详见[验证记录](Verification)。PHP 8.1 和 Windows 真机续编仍未验收。

在 macOS 终端或 Windows PowerShell 运行同一条安装命令：

```sh
composer global require supdger/webman-aot-builder
```

首次 Composer 询问是否信任 `supdger/webman-aot-builder` 插件时输入 `y`。这是 Composer 自己的信任确认；包安装与自动加载完成后，程序自动识别系统并打开资源菜单，随后进入已有项目流程。重复运行这条普通安装命令也会打开菜单，已保存信任后不重复询问。

若选择 `n` 或 `d`，仅安装普通入口，之后可以用下方命令主动启动。非交互、CI、`--no-plugins`、`--no-scripts`、`--dry-run`、`--no-update`、`--no-install` 不自动启动；其他包、局部项目和其他 Composer 命令也不会自动打开菜单。

已安装者，或下次使用时，只运行同一条命令：

```sh
composer global exec -- webman-aot guide
```

不需要查找代理路径、区分资源架构或修改 PATH；已配置 Composer 命令目录的终端也可直接运行 `webman-aot`。菜单可选开始、导入完整包或结束；开始会复用已就绪资源，首次显示真实下载、校验和安装进度，准备成功后直接进入项目菜单。

下载中断、超时或按 Ctrl+C 取消后，未完成内容保存在私有状态目录的 `cache/*.part`。再次运行上面的命令并选择开始，会显示已有字节数并继续下载；单次流程最多自动重试 2 次，每次也从已有位置继续。下载没有固定总时长截止，连接超过 20 秒或连续 120 秒几乎没有数据才超时。完整包通过大小和 SHA-256 校验后才解包，损坏内容会清除；服务器拒绝续传时会明确提示并从头下载。下载失败后仍可选择导入本地完整包。

断点续传从 [Composer 入口 0.4.2](https://github.com/supdger/webman-aot-builder/releases/tag/v0.4.2) 开始提供。已有 Composer 用户运行 `composer global update supdger/webman-aot-builder` 更新入口，再运行上面的引导命令；如果原约束精确固定旧版本，先调整约束。旧入口已经删除的部分下载无法恢复。

输入或拖入已完成 `composer install` 的 Webman 项目完整路径，须包含 `composer.json`、`composer.lock`、`start.php` 和 `app/`。构建后自动校验并显示 `dist-aot/`；失败保留本机日志和原退出码，可重试或重选。项目流程结束会单独说明结果和退出码，Composer 包安装已完成，后续安全审计照常执行。菜单本机校验不代表 Linux 部署或数据库、登录等业务验收。

网络失败会显示所需完整包文件名与链接，可在同一流程输入/拖入完整路径，或回车检查常规 Downloads。入口 0.4.3 的完整包来自 [v0.4.3](https://github.com/supdger/webman-aot-builder/releases/tag/v0.4.3)，文件为 `webman-aot-builder-0.4.3-full-macos-arm64.tar.gz` 或 `webman-aot-builder-0.4.3-full-windows-x86_64.zip`；程序自动选择当前开发机，导入时验证大小、SHA-256、版本和平台。`components.zip` 不是完整安装包。

私有目录为 macOS `~/Library/Application Support/webman-aot-composer` 或 Windows `%LOCALAPPDATA%/webman-aot-composer`，不会覆盖旧安装或修改 PATH；已有无本入口所有权的目录拒绝接管。非终端无参不交互、不下载、不写状态。显式 guide 只在打开真实连接的控制台后恢复交互；`--non-interactive`、`COMPOSER_NO_INTERACTION=1`、`CI=1` 禁止恢复。

需要自定义构建参数时，在项目目录使用 `webman-aot build`；SaiAdmin 使用 `--profile=saiadmin`，或通过官方 `composer global exec -- webman-aot build --profile=saiadmin`。自动化环境可先准备：

```sh
webman-aot setup --yes --non-interactive
# 或导入已下载完整包
webman-aot setup --archive="/完整安装包路径" --non-interactive
```

隔离目录使用 `--state-dir="目录"`，guide/setup 的选项可放在命令后；doctor/build 的全局选项须前置。版本查询不联网，只说明入口与目标运行时，不代表资源已就绪。旧入口 0.4.2 绑定 0.4.1 运行时，升级到 0.4.2 时不要求重装已准备好的 0.4.1 运行时。入口 0.4.3 则绑定 0.4.3；运行时正式资产和校验清单以 [v0.4.3 Release](https://github.com/supdger/webman-aot-builder/releases/tag/v0.4.3) 为准，不能用旧版本包替代。旧 Composer 0.3.7 仍绑定旧 0.3.2 运行时。

## 0.4.0：项目失败后继续编译

本节随正式 [v0.4.0](https://github.com/supdger/webman-aot-builder/releases/tag/v0.4.0) 发布生效。0.4.0 Composer 入口使用对应的 0.4.0 完整运行时；旧 Composer 0.3.7 仍绑定 0.3.2，旧原生安装不会自动获得续编功能。已有用户升级可明确指定：

```sh
composer global require supdger/webman-aot-builder:^0.4.0
```

项目需先准备 Composer 依赖及 `vendor/`，选择含 `composer.json`、`composer.lock`、`start.php` 和 `app/` 的后端根目录。构建失败时先处理显示的错误，之后选择 `1 继续编译`；已完成且输入与完整性校验通过的单元会复用，其余单元从头编译。选择 `2` 可重选目录，`3` 全量重建此目录，`0` 结束。下次仍可运行 `composer global exec -- webman-aot guide`。

需要单独执行时，在项目根目录运行 `webman-aot build`，SaiAdmin 可加 `--profile=saiadmin`；`webman-aot build --fresh` 会重新编译全部单元。`--fresh` 保留旧缓存和失败目录，不释放磁盘空间。每次仍重新链接并校验产物，以本轮构建与自动校验成功、显示 `dist-aot/` 为完成依据。缓存、输入变化及磁盘影响见[源码构建指南](Build-from-source)，平台边界见[测试与验证范围](Verification)。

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


需要先清理多个历史版本再使用 Composer 时，按[升级与卸载](Upgrade-Uninstall)先查询、再从已核对的 PHP 入口逐项确认旧原生项，保留 Composer 全局包。无需先安装或更新工具；入口缺失时可直接使用独立解压的源码。原生 0.3.2 完整包不支持逐项卸载，不能假定安装目录中存在新版卸载脚本。
