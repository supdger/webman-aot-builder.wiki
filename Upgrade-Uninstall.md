# 升级与卸载

查询、删除和升级可分别执行，不需要先安装。首次安装见[安装入口](Install)。

## 查询与删除已安装版本

运行卸载会先列出已识别对象的名称、版本、绝对路径、用途与卸载影响，再逐项询问 `y/N/q`。输入 `y` 只删除当前这一项；回车或 `n` 保留，`q` 结束。仅想查询时加 `--list`，不会询问或删除。两种操作都不下载、不安装运行时，也无需先升级工具。

### 已有 Composer 入口

使用已有 Composer 的 PHP 代理，避免 PATH 指向另一套原生安装，也避免 Windows `.bat` 无法传递交互输入。系统须有可用 PHP。

**Windows PowerShell**：

```powershell
$aotBin = composer global config bin-dir --absolute
if ($LASTEXITCODE -ne 0) { throw '无法读取 Composer 命令目录，请检查 Composer。' }
$aotEntry = Join-Path $aotBin 'webman-aot'
if (-not (Test-Path -LiteralPath $aotEntry -PathType Leaf)) { throw 'Composer PHP 代理不存在；已获取支持卸载的完整源码时，可使用下方备用入口。' }
php $aotEntry uninstall
```

**macOS 终端**：

```sh
php "$(composer global config bin-dir --absolute)/webman-aot" uninstall
```

仅查看列表时，在上面的 `uninstall` 后加 `--list`。若入口缺失或提示不支持 `uninstall`，本次没有开始删除；使用下面已获取的完整源码入口，不需要为了查询或删除先安装或升级工具。

`composer global exec` 可以查询；若用它卸载却显示“非交互环境不卸载”，表示本次没有删除任何项目。改用上述 PHP 代理直接调用，不要输入 `--yes` 或用管道传入 `y`。`--yes` 只用于资源准备，卸载不接受免确认全删。

### 已获取完整源码时的备用入口

仅适用于完整源码中确实包含 `packages/composer-installer/bin/webman-aot`，且该入口支持 `uninstall` 的发行版；不能据此认定任意旧源码或已安装原生目录都有卸载脚本。若没有这样的源码入口，本节命令不能使用。源码可从[最新正式版](https://github.com/supdger/webman-aot-builder/releases/latest)的 **Source code (zip)** 获取，完整解压到安装根之外；只解压，不运行安装器。

系统需满足该源码入口的 PHP 要求。把下面的绝对路径替换为已经解压的完整源码内入口文件，无需切换当前目录，也无需 Composer 安装或 `vendor/`。

Windows PowerShell：

```powershell
php 'C:\实际解压目录\webman-aot-builder\packages\composer-installer\bin\webman-aot' uninstall
```

macOS 终端：

```sh
php '/实际解压目录/webman-aot-builder/packages/composer-installer/bin/webman-aot' uninstall
```

仅查看列表时追加 `--list`。路径不存在时 PHP 会报告无法打开文件；若旧源码提示不支持 `uninstall`，说明该入口不能执行本节操作，不要据此尝试猜测原生安装中的脚本位置。不要假定 `%LOCALAPPDATA%\webman-aot-builder\current\app\installer\windows\uninstall.ps1` 存在。

自定义目录可在 `uninstall` 后追加 `--home="实际安装根" --bin-dir="实际命令目录" --state-dir="Composer状态目录"`，目录来源是当初安装或配置时选择的位置，不要猜测路径。

### 能查到什么、能删除什么

当前入口可以查询和清理旧安装；删除判断依据是安装结构和本工具的所有权证据，不要求旧文件版本号与当前版本相同。

- **查到**：列表给出找到的安装、运行时、命令和 Composer 包的路径与版本，逐项说明归属。
- **可确认删除**：能够确认属于本工具的项目才进入 `y/N/q` 提示；需要逐项输入 `y`。
- **保留**：归属无法确认的文件不会删除。部分历史 Windows 启动器仍不能被当前入口确认归属，会列出并保留，不能据此承诺所有旧版都能清干净。

查询只覆盖标准位置、PATH 中的命令目录和明确指定的自定义目录；不会扫描整块磁盘。自定义安装须使用上面的目录参数提供实际位置。删除独立安装根时，其共享工具链和日志保留；删除 Composer 私有运行时会同时删除其内部工具链、日志及缓存。其他 Composer 包、PATH、项目源码与 `dist-aot/` 保留；结果中的剩余路径需要逐项核对，不能将退出码 0 理解为所有相关文件都消失。

### 确认与复查

列表只搜索标准位置、PATH 中的命令目录和明确指定的目录，不扫描整块磁盘。确认删除时输入 `y`，回车或 `n` 保留，`q` 结束。需继续使用 Composer 时，对“Composer 全局包”输入 `n`；卸载全局包只处理本工具包，其他全局工具保留。

非交互环境、重定向或 `--non-interactive` 只列出并保留所有项目，退出码 0 不代表已卸载。取消请在确认提示输入 `q`；Ctrl+C 是中断进程，不能作为卸载完成的依据。

结束会显示删除/失败计数及剩余路径，失败返回非零。再次运行 `--list` 确认结果；若 Composer 入口本身已删除，用独立解压的源码入口复查。无法确认归属的文件保留；其他 Composer 包、项目源码、`dist-aot/` 和 PATH 保留。独立安装根的共享工具链、日志保留；Composer 私有运行时内部的工具链、日志和缓存随该运行时删除。旧备份命令不会恢复。

## 升级

升级无需先清理旧版本。

**Composer 安装**，在 macOS 终端或 Windows PowerShell 使用同一条命令升级或恢复入口。无需先卸载，也不需要每次修改版本号：

```sh
composer global require "supdger/webman-aot-builder:*" --no-scripts
```

这条命令将本包写回全局 `composer.json` 的直接依赖，并允许 Composer 按当前环境和全局稳定性设置解析兼容版本（默认稳定版）；已有旧版本约束或入口曾被移除时，也使用同一条命令。不要用 `composer global update` 代替：它只按现有依赖声明更新，不能恢复已缺失的本包声明。首次出现 Composer 插件信任询问时，按[安装入口](Install)确认；不需要预先修改信任配置。

`--no-scripts` 跳过自动项目菜单。只有 Composer 成功完成后，再查询入口版本；若失败，先处理 Composer 显示的错误，不继续准备资源。版本输出分别说明 Composer 入口与目标构建器，不表示运行时已更新：

```sh
composer global exec -- webman-aot --version
```

继续使用时运行：

macOS 终端：

```sh
php "$(composer global config bin-dir --absolute)/webman-aot" guide
```

Windows PowerShell：

```powershell
$aotBin = (composer global config bin-dir --absolute).Trim()
if ($LASTEXITCODE -ne 0) { throw '无法读取 Composer 命令目录。' }
php (Join-Path $aotBin 'webman-aot') guide
```

直接 PHP 入口不受 `composer global exec` 默认 300 秒子进程超时限制，适合下载完整包及长时间交互；无需修改 Composer 全局超时。

在菜单选择“1 开始”，已就绪的目标运行时会直接复用。升级时先校验完整包缓存和已下载完成的 `.part`，通过校验就直接使用；没有可用完整包时，若发行包支持轻量升级，会校验旧组件并复用符合新版本要求的文件，只下载程序和必要替换文件。组件缺失或校验不通过会显示原因，再取得完整包。候选环境通过自检后才切换，并再次检查新环境；失败会恢复旧环境，若恢复本身失败则停止并显示保留的备份位置。资源准备成功后进入项目菜单。工具升级不自动重建已有项目产物，按需要重新构建并验收。

**原生安装**，从[最新 Release](https://github.com/supdger/webman-aot-builder/releases/latest) 取得同平台工具包，在原安装根执行替换升级；操作见[macOS 指南](Install-macOS)或[Windows 指南](Install-Windows)，自定义安装沿用原安装根和 bin 目录。完成后重新打开终端运行 `webman-aot version` 核对版本。

已有可信签名更新清单及密钥时，也可按[命令参考](Commands)执行 `self-update`；项目没有默认线上更新清单，不能直接运行裸命令期待自动升级。工具升级不会自动重建项目产物，按需要重新构建并验收。
