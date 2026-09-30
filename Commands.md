# 命令参考（v0.3.0）

下表适用于 macOS Apple Silicon 终端和 Windows x64 PowerShell / CMD，工具已安装且入口可用。普通使用者保留原生阶段和错误输出；`--json` / `--format=json` 供机器读取。

| 命令 | 执行目录 | 结果与副作用 |
| --- | --- | --- |
| `webman-aot help` | 任意目录 | 显示命令和用户数据位置 |
| `webman-aot version` | 任意目录 | 显示 CLI 版本 |
| `webman-aot doctor --check` | 任意目录 | 检查宿主与工具链，不准备缺少组件 |
| `webman-aot doctor` | 任意目录 | 检查环境，必要时下载校验并准备组件 |
| `webman-aot doctor --repair` | 任意目录 | 显式修复工具链，可能下载与写入私有数据目录 |
| `webman-aot build` | 目标项目根目录 | 自动识别 profile，编译并校验 `dist-aot/` |
| `webman-aot build --profile=webman` | Webman 根目录 | 指定 Webman profile |
| `webman-aot build --profile=saiadmin` | SaiAdmin 后端根目录 | 指定 SaiAdmin profile |
| `webman-aot verify --path=dist-aot` | 项目根目录 | 独立检查包结构、覆盖与完整性 |
| `webman-aot verify --path=/实际目录 --deployed` | 任意目录 | 校验部署模式下允许变化的外置资源边界 |
| `webman-aot self-update --manifest=<HTTPS地址>` | 任意目录 | 从可信签名更新清单更新 CLI |
| `webman-aot self-update --rollback` | 任意目录 | 激活已保留的前一 CLI 代次 |
| `webman-aot toolchain update --manifest=<HTTPS地址>` | 任意目录 | 更新可信工具链代次 |
| `webman-aot toolchain update --rollback` | 任意目录 | 回滚已保留的工具链代次 |

构建命令不接受 `--path`、`--output` 或通用 `--config`；应先切换至目标项目根目录。`verify` 不指定路径时检查当前目录的 `dist-aot/`。更新地址需由维护者提供，不能仅运行裸 `self-update` 就假定有默认线上更新清单；可通过 `WEBMAN_AOT_BUILDER_UPDATE_MANIFEST_URL` 配置，可信密钥文件参数为 `--trusted-keys=<文件>`。升级步骤见[升级与卸载](Upgrade-Uninstall)。

Linux 运行命令是产物目录的 `./start.sh [--daemon]`、`./stop.sh`，见[部署指南](Deploy-Linux)。
