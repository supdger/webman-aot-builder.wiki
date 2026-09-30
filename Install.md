# 安装入口

当前安装流程用于开发验证，已知使用问题见[开发状态](History)。根据开发机选择[macOS Apple Silicon 安装](Install-macOS)或[Windows x64 安装](Install-Windows)。两平台均构建 Linux amd64 产物。

安装引导可直接构建一个项目。以后独立构建时，使用[Webman 指南](Build-Webman)或[SaiAdmin 指南](Build-SaiAdmin)。安装位置、升级和卸载见[升级与卸载](Upgrade-Uninstall)。

发布记录与历史验证边界见[开发状态与历史记录](History)。本页保留原 `Install` 地址。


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
