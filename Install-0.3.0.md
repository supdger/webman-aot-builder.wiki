# v0.3.0：一次启动安装和构建

只需启动一个入口，然后按提示选择包类型、确认安装和输入项目目录。下载、校验、安装、新版本检查、项目构建与验证由工具完成。

## 下载并启动

在 [v0.3.0 Release](https://github.com/supdger/webman-aot-builder/releases/tag/v0.3.0) 下载与你的**开发机**相符的 setup。macOS Apple Silicon 和 Windows x64 是开发机平台，最终项目输出目标为 Linux amd64。

macOS 下载 [setup ZIP](https://github.com/supdger/webman-aot-builder/releases/download/v0.3.0/webman-aot-builder-0.3.0-macos-arm64-setup.zip)。在终端进入下载目录，执行一次：

```sh
unzip -o webman-aot-builder-0.3.0-macos-arm64-setup.zip && sh ./webman-aot-builder-0.3.0-macos-arm64-setup.command
```

Windows 下载 [setup CMD](https://github.com/supdger/webman-aot-builder/releases/download/v0.3.0/webman-aot-builder-0.3.0-windows-x86_64-setup.cmd)。在 PowerShell 进入下载目录，执行一次：

```powershell
.\webman-aot-builder-0.3.0-windows-x86_64-setup.cmd
```

CMD 中执行同名文件即可。后续流程都在这个终端中进行。已有源码时，直接使用 [源码入口](Build-from-source)，无需先下载安装包。

## 按菜单选择

1. 选择 **1 轻量包** 或 **2 完整包**，也可选择 **0 取消**。轻量包下载较少，首次构建联网准备组件；完整包包含组件，安装时可离线准备。首次取得完整安装包仍需下载。
2. 入口自动下载对应包、核对大小和 SHA-256、检查并解压归档。看到“包检查成功，进入安装确认与项目下一步”即可继续回答菜单，无需自己执行校验命令。
3. 检查显示的安装目标、启动命令位置和 PATH 影响，再选择是否安装。安装器自动检查包清单并确认本次新安装版本；看到“安装成功，当前入口可以直接构建项目”表示安装完成。
4. 选择 **1 构建项目**，输入自己的 Webman / SaiAdmin 项目根目录。项目应已完成 Composer 依赖安装，包含 `composer.json`、`composer.lock`、`start.php` 和 `app/`。工具依次构建并验证，选择 **0 结束**则保留已安装工具，稍后再构建。

## 如何判断结果

下载中的字节数、速度、已用时是进度信息，不是报错；服务器未提供总大小时，不会编造完成百分比。每个阶段会报告成功或失败。

看到 **“项目构建与校验成功”** 和 **“产物位置：…/dist-aot”** 表示本机流程完成。整个 `dist-aot/` 是部署产物。下一步按 [Linux 目标机验收](Linux-Acceptance) 部署并验证启动、数据库与业务接口；本机 `verify` 只检查结构、完整性和工具报告的目标静态属性。

失败时入口显示失败阶段、原因、恢复建议和本机日志位置。项目失败后可以选择“重试此目录”“重选目录”或“结束”。网络失败按提示处理 DNS、连接、代理或证书后重启同一入口；已校验缓存可复用。SHA-256 不匹配时重新取得可信安装包，不能继续使用损坏文件。

仍无法解决时，到 [Issues](https://github.com/supdger/webman-aot-builder/issues) 提供错误摘要、开发机平台、包类型和失败阶段。日志保存在本机，不会自动上传；提交前检查个人路径等隐私信息。

## 以后单独构建项目

重新打开终端后，进入自己的项目根目录：

```sh
webman-aot build
webman-aot verify
```

SaiAdmin 使用 `webman-aot build --profile=saiadmin`，适用版本见 [SaiAdmin 兼容说明](SaiAdmin-Compatibility)。这些命令用于后续独立操作；上述引导入口已自动完成本次构建和验证。

v0.2.3 的手工安装步骤保留在 [历史安装指南](Install-0.2.3)。
