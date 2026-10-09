# 升级与卸载

查询、删除和升级可分别执行，不需要先安装。首次安装见[安装入口](Install)。

## 查询与删除已安装版本

先查询，再逐项确认删除。查询不下载、不安装运行时；无需为了清理旧安装先安装新工具。不要只运行 PATH 中的 `webman-aot uninstall`：它可能指向旧原生版本或另一个 Composer 包。

### 使用当前正式版独立卸载入口

从[最新正式版](https://github.com/supdger/webman-aot-builder/releases/latest)下载该发行版的 **Source code (zip)**，完整解压到安装根之外的临时目录。只解压，不运行安装器。系统需 PHP 8.1+，进入含 `packages/` 的源码根目录后先确认文件存在。

Windows PowerShell：

```powershell
$aotEntry = Join-Path (Get-Location) 'packages\composer-installer\bin\webman-aot'
if (-not (Test-Path -LiteralPath $aotEntry -PathType Leaf)) { throw '当前目录不是包含卸载入口的工具源码根目录，请检查解压位置。' }
php $aotEntry uninstall --list
```

macOS 终端：

```sh
[ -f ./packages/composer-installer/bin/webman-aot ] || { echo '请进入包含卸载入口的工具源码根目录。'; exit 1; }
php ./packages/composer-installer/bin/webman-aot uninstall --list
```

核对后去掉 `--list`，从同一入口逐项确认删除；不需要 Composer 安装或 `vendor/`。自定义目录可在 `uninstall` 后追加 `--home="实际安装根" --bin-dir="实际命令目录" --state-dir="Composer状态目录"`，目录来源是当初安装或配置时选择的位置，不要猜测路径。

原生安装版本的脚本布局可能不同。不要假定 `%LOCALAPPDATA%\webman-aot-builder\current\app\installer\windows\uninstall.ps1` 存在；文件不存在时 PowerShell 的 `-File` 会直接报错。以上当前正式版独立入口可以查询并清理旧安装，不要求运行旧版本或先升级。

### 已有当前 Composer 入口时的另一种方式

先运行版本查询，与[最新正式版](https://github.com/supdger/webman-aot-builder/releases/latest)核对入口版本。只有确认是当前正式入口后才继续查询；版本不符时，直接使用上方当前正式版独立源码入口，无需先安装或升级来清理旧文件：

```sh
composer global exec -- webman-aot --version
# 确认入口与最新正式版一致后，再查询：
composer global exec -- webman-aot uninstall --list
```

应显示版本、绝对路径、归属判断，并以“仅列出，没有更改”结束。若命令提示不支持 `uninstall`，使用上方独立源码入口；不用先更新或安装包。入口输出同时列出 Composer 入口版本与目标运行时版本，二者含义不同，应分别按当前发行说明核对。

**Windows PowerShell：直接调用 Composer 的 PHP 代理进入逐项确认**，避开旧 PATH 命令及 `.bat` 批处理。需要系统 PHP 8.1+：

```powershell
$aotBin = composer global config bin-dir --absolute
if ($LASTEXITCODE -ne 0) { throw '无法读取 Composer 命令目录，请检查 Composer。' }
$aotEntry = Join-Path $aotBin 'webman-aot'
if (-not (Test-Path -LiteralPath $aotEntry -PathType Leaf)) { throw 'Composer PHP 代理不存在，请使用上方独立源码入口。' }
php $aotEntry uninstall --list
```

核对列表后，在同一个交互式 PowerShell 窗口运行：

```powershell
php $aotEntry uninstall
```

**macOS 终端**同样可以直接调用已有 PHP 代理（系统 PHP 8.1+）：

```sh
aot_bin="$(composer global config bin-dir --absolute)" || exit
[ -f "$aot_bin/webman-aot" ] || { echo 'Composer PHP 代理不存在，请使用上方独立源码入口。'; exit 1; }
php "$aot_bin/webman-aot" uninstall --list
# 核对列表后，在同一个终端执行：
php "$aot_bin/webman-aot" uninstall
```

`composer global exec` 可以查询；若用它卸载却显示“非交互环境不卸载”，表示本次没有删除任何项目。改用上述 PHP 代理直接调用，不要输入 `--yes` 或用管道传入 `y`。`--yes` 只用于资源准备，卸载不接受免确认全删。

### 能查到什么、能删除什么

当前入口可以查询和清理旧安装；删除判断依据是安装结构和本工具的所有权证据，不要求旧文件版本号与当前版本相同。

- **查到**：列表给出找到的安装、运行时、命令和 Composer 包的路径与版本，逐项说明归属。
- **可确认删除**：能够确认属于本工具的项目才进入 `y/N/q` 提示；需要逐项输入 `y`。
- **保留**：归属无法确认的文件不会删除。部分历史 Windows 启动器仍不能被当前入口确认归属，会列出并保留，不能据此承诺所有旧版都能清干净。

查询只覆盖标准位置、PATH 中的命令目录和明确指定的自定义目录；不会扫描整块磁盘。自定义安装须使用上面的目录参数提供实际位置。即使已确认项目都删除，共享工具链、日志、PATH、项目源码与 `dist-aot/` 仍保留；结果中的剩余路径需要逐项核对，不能将退出码 0 理解为所有相关文件都消失。

### 确认与复查

列表只搜索标准位置、PATH 中的命令目录和明确指定的目录，不扫描整块磁盘。确认删除时输入 `y`，回车或 `n` 保留，`q` 结束。需继续使用 Composer 时，对“Composer 全局包”输入 `n`；卸载全局包只处理本工具包，其他全局工具保留。

非交互环境、重定向或 `--non-interactive` 只列出并保留所有项目，退出码 0 不代表已卸载。取消请在确认提示输入 `q`；Ctrl+C 是中断进程，不能作为卸载完成的依据。

结束会显示删除/失败计数及剩余路径，失败返回非零。再次运行 `--list` 确认结果；若 Composer 入口本身已删除，用独立解压的源码入口复查。无法确认归属的文件保留；项目源码、`dist-aot/`、共享工具链、日志和 PATH 保留，旧备份命令不会恢复。

## 升级

升级无需先清理旧版本。

**Composer 安装**，只更新已有的这个包（macOS 和 Windows PowerShell 相同）：

```sh
composer global update supdger/webman-aot-builder --no-scripts
composer global exec -- webman-aot --version
```

更新遵循全局 `composer.json` 的版本约束；若旧约束排除目标版本，须先调整该包约束。`--no-scripts` 跳过自动项目菜单，版本输出用于核对 Composer 入口与目标构建器，不证明运行时已准备或项目已验收。

**原生安装**，从[最新 Release](https://github.com/supdger/webman-aot-builder/releases/latest) 取得同平台工具包，在原安装根执行替换升级；操作见[macOS 指南](Install-macOS)或[Windows 指南](Install-Windows)，自定义安装沿用原安装根和 bin 目录。完成后重新打开终端运行 `webman-aot version` 核对版本。

已有可信签名更新清单及密钥时，也可按[命令参考](Commands)执行 `self-update`；项目没有默认线上更新清单，不能直接运行裸命令期待自动升级。工具升级不会自动重建项目产物，按需要重新构建并验收。
