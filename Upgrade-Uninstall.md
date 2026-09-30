# 升级与卸载

## 默认安装位置

| 开发机 | 私有数据目录 | 命令入口 |
| --- | --- | --- |
| macOS Apple Silicon | `~/Library/Application Support/webman-aot-builder` | `~/.local/bin/webman-aot` |
| Windows x64 | `%LOCALAPPDATA%\webman-aot-builder` | `%LOCALAPPDATA%\webman-aot-builder\bin\webman-aot.cmd` |

入口会显示安装位置和 PATH 影响；自定义安装应沿用自己的根目录与 bin 参数。私有目录包含 `current`、`versions`、`toolchains`、`cache`、`logs` 等，不是业务项目目录。

## 升级

更换工具包前先查看[开发状态](History)和所选发布记录中的修复范围；公开包不等于已正常可用，不能把升级当作未经验证的解决办法。需要测试另一个包时，从[下载与发布记录](https://github.com/supdger/webman-aot-builder/releases)取得同平台 setup，按[安装入口](Install)确认安装，完成后重新打开终端运行 `webman-aot version` 核对所选包身份。项目产物不会因为工具升级自动重新构建；按需要重新构建并验收。

签名更新命令见[命令参考](Commands)。它需要实际可信 HTTPS 更新清单和可信密钥，缺少配置会报 `update manifest URL is not configured`。回滚只激活已有前代次；没有前代次时不能保证回滚可用。

## 卸载

先取得与安装平台相同、对应实际安装工具的安装包（轻量或完整），解压至临时目录。进入**直接包含卸载脚本**的解压目录；setup 本身不是卸载脚本。

macOS 终端：

```sh
sh ./uninstall.sh
```

Windows PowerShell：

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\uninstall.ps1
```

默认移除工具程序与所属命令入口，保留缓存、组件等用户数据；不会删除 Webman 项目或 `dist-aot/`。确实要清除该工具用户数据时，macOS 加 `--purge`，Windows 加 `-Purge`。自定义位置需分别提供 `--home` / `--bin-dir` 或 `-InstallRoot` / `-BinDir`；不要指向共享目录。

看到 `Webman AOT Builder uninstalled.` 表示脚本完成。重新打开终端检查命令查找结果；若工具安装前已有同名命令，卸载会尝试恢复原入口，不能仅以同名命令仍存在判断卸载失败。
