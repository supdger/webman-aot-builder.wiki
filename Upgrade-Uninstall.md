# 升级与卸载

查询、删除和升级可分别执行，不需要先安装。首次安装见[安装入口](Install)。

## 查询与删除已安装版本

先找到管理入口，运行列表命令核对版本与绝对路径，再逐项确认删除。

**已有 Composer 入口（0.3.5 及以后）**，任意目录可直接运行：

```sh
composer global exec -- webman-aot uninstall --list
```

核对后运行 `composer global exec -- webman-aot uninstall`。这里使用已安装的 Composer 包，不安装或准备运行时。

**已有原生 0.4.0 及以后安装**，脚本在安装目录内。默认位置的查询命令：

```sh
# macOS 终端
aot_uninstaller="$HOME/Library/Application Support/webman-aot-builder/current/app/installer/macos/uninstall.sh"
sh "$aot_uninstaller" --list
```

```powershell
# Windows PowerShell
$aotUninstaller = Join-Path $env:LOCALAPPDATA 'webman-aot-builder\current\app\installer\windows\uninstall.ps1'
powershell.exe -NoProfile -ExecutionPolicy Bypass -File $aotUninstaller -List
```

核对后运行同一命令，去掉 `--list` 或 `-List`。自定义位置须更改脚本路径，并在 macOS 追加 `--home="实际安装根" --bin-dir="实际命令目录"`，Windows 追加 `-InstallRoot "实际安装根" -BinDir "实际命令目录"`。

**上述入口不存在或旧版本不支持时**，从[最新 Release](https://github.com/supdger/webman-aot-builder/releases/latest) 下载 **Source code (zip)**（0.4.0 或以后），完整解压到安装根之外的临时目录。只解压，不执行安装。系统需 PHP 8.1+；进入含 `packages/` 的源码根目录后查询（macOS 和 Windows PowerShell 均可运行）：

```sh
php ./packages/composer-installer/bin/webman-aot uninstall --list
```

核对后去掉 `--list` 即可逐项确认删除，不需要 Composer 安装或 `vendor/`。自定义目录可在 `uninstall` 后追加 `--home="实际安装根" --bin-dir="实际命令目录" --state-dir="Composer状态目录"`。原生脚本使用已有且摘要受信的私有 PHP；若私有 PHP 不受信或损坏，使用此系统 PHP 入口。

列表显示安装方式、文件中的版本、绝对路径和归属判断，以“仅列出，没有更改”结束；只搜索标准位置和明确指定的目录，不扫描整块磁盘。确认删除时输入 `y`，回车或 `n` 保留，`q` 结束；非交互环境保留所有项目。需继续使用 Composer 时，对“Composer 全局包”输入 `n`。

结束会显示删除/失败计数及剩余路径，失败返回非零；再次查询确认结果。若入口本身已删除，用独立解压的源码入口复查。无法确认归属的文件保留；项目源码、`dist-aot/`、共享工具链、日志和 PATH 保留。旧 0.3.2 原生脚本不支持列表和逐项确认，查询旧安装也使用上面的独立入口。

## 升级

升级无需先清理旧版本。

**Composer 安装**，只更新已有的这个包（macOS 和 Windows PowerShell 相同）：

```sh
composer global update supdger/webman-aot-builder --no-scripts
composer global exec -- webman-aot --version
```

更新遵循全局 `composer.json` 的版本约束；若旧约束排除目标版本，须先调整该包约束。`--no-scripts` 跳过自动项目菜单，版本输出用于核对 Composer 入口与目标构建器，不证明运行时已准备或项目已验收。

**原生安装**，从[最新 Release](https://github.com/supdger/webman-aot-builder/releases/latest) 取得同平台工具包，在原安装根执行替换升级；操作见[macOS 指南](Install-macOS)或[Windows 指南](Install-Windows)，自定义安装沿用原安装根和 bin 目录。完成后重新打开终端运行 `webman-aot version` 核对版本。

已有可信签名更新清单及密钥时，也可按[命令参考](Commands)执行 `self-update`；项目没有默认线上更新清单，不能直接运行裸命令期待自动升级。回滚仅激活已保留的前一代次。工具升级不会自动重建项目产物，按需要重新构建并验收。
