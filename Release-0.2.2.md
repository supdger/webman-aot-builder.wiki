# Webman AOT Builder v0.2.2

> **历史版本，已由 v0.2.3 替代。已知问题：** Windows Git 正常检出为 CRLF 时，SaiAdmin 的 `support/bootstrap.php` 摘要检查会误拒构建；v0.2.3 已修复。新安装或旧版升级请使用 [v0.2.3 安装指南](https://github.com/supdger/webman-aot-builder/wiki/Install)；下方保留当时步骤和证据，不作为当前安装建议。

[v0.2.2 Release](https://github.com/supdger/webman-aot-builder/releases/tag/v0.2.2) 提供 macOS Apple Silicon 与 Windows x64 的轻量包、完整包和 [SHA256SUMS](https://github.com/supdger/webman-aot-builder/releases/download/v0.2.2/SHA256SUMS)。当时的 [v0.2.2 安装指南](https://github.com/supdger/webman-aot-builder/wiki/Install-0.2.2) 保留为历史记录。公开 Release 中八个资产的名称、大小和 SHA-256 已与正式构包文件核对；安装指南的四个安装包摘要与公开资产一致。

## 这一版的变化

- `webman-aot doctor` 检查开发机与工具链，可从任意目录运行。轻量包的普通 `doctor` 会自动下载并准备缺失组件；`doctor --check` 和 `doctor --json` 只检查，`doctor --repair` 显式准备。
- `webman-aot build` 仍须在自己的 Webman 项目根目录运行；目录不符时会指出当前目录及缺失的项目结构。
- `webman-aot verify` 默认检查当前目录的 `dist-aot/`，也可用 `--path=目录` 指定分发目录。
- 安装后的命令仍为 `webman-aot`，版本输出应为 `webman-aot 0.2.2`。v0.2.1 的说明保留在 [历史安装指南](https://github.com/supdger/webman-aot-builder/wiki/Install-0.2.1)。

## 验证记录

- [Windows 候选 CI](https://github.com/supdger/webman-aot-builder/actions/runs/36327435709) 在 `d992d9a` 上通过：用短命令验收轻量包和完整包，并检查旧版 Builder generation 升级及同名旧命令的默认 `PATH` 顺序。该次运行包含候选包的安装与 `doctor/build/verify` 路径。
- [Windows 正式构包 CI](https://github.com/supdger/webman-aot-builder/actions/runs/36328243266) 的 workflow head 为 `d987e7a`，构包步骤明确检出最终 main `0f52bac`；该运行核对锁定组件，构建、检查并上传轻量包与完整包。
- macOS 候选轻量包预置同摘要的组件归档后，从非项目目录完成组件准备（`7611/7611`）、`doctor` 健康，并在 Webman 项目完成 `build`（`109/109`）及 `verify`；候选完整包离线安装后在非项目目录 `doctor` 健康，也完成项目 `build/verify`。正式 macOS 两包的 payload manifest 与已验候选相同；正式完整包复测离线安装和非项目目录 `doctor` 健康。正式完整包未重新跑项目 `build/verify`。
- macOS 公开轻量包在干净用户目录中从 Release 下载并通过 SHA-256 校验；随后从非项目目录运行普通 `doctor`，在线下载组件（SHA-256 `d37c3b818d0dd93aea7442f58d3ddc618b669d3f585c7b23a99580d2e59f63ab`）、解压 `7611/7611` 个文件并显示 `Result: healthy`。接着在中立 Webman 项目完成 `build`（`109/109`）和 `verify`（14 个文件）。
- [Windows 公开轻量包在线验收 CI](https://github.com/supdger/webman-aot-builder/actions/runs/36329786002) 通过：从公开 Release 下载轻量包并核对 SHA-256，在非项目目录用 PowerShell 安装、运行普通 `doctor`，在线下载组件（SHA-256 `cca96e4878fc0850eb9525f62ef84bd26528397fcdf4732ca866818b3c814eae`）、解压 `7693/7693` 个文件并显示健康；随后中立 Webman 项目 `build` 完成 `109/109`，`verify` 检查 14 个文件。

## 验收边界

上述公开下载和在线组件准备验收覆盖 macOS、Windows 的**轻量包**；完整包的候选安装与构建路径、正式包构包或本机安装结果见上文。`verify` 检查构建分发包的结构与静态属性；Linux amd64 目标机的启动、数据库和业务接口仍须按 [Linux 目标机验收](https://github.com/supdger/webman-aot-builder/wiki/Linux-Acceptance) 单独检查。
