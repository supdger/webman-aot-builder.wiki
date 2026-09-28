# v0.2.0 发布说明

> **历史版本，已由 v0.2.3 替代。** v0.2.0 的旧命令名与安装入口说明曾造成版本和终端混用。新安装或旧版升级请使用 [v0.2.3 安装指南](https://github.com/supdger/webman-aot-builder/wiki/Install)；下方保留当时步骤和证据，不作为当前安装建议。

Webman AOT Builder v0.2.0 已在 [GitHub Release](https://github.com/supdger/webman-aot-builder/releases/tag/v0.2.0) 发布。当时的 [下载安装指南](https://github.com/supdger/webman-aot-builder/wiki/Install-0.2.0) 保留为历史记录，包含该版安装包、摘要和操作步骤。

## 主要变化

- 产品、仓库、安装包、命令与用户数据根统一为 **Webman AOT Builder**、`supdger/webman-aot-builder`、`webman-aot-builder`。
- macOS Apple Silicon 和 Windows x64 均有轻量包与完整包。完整包携带锁定组件，安装时可离线准备；轻量包首次准备组件需要联网。
- v0.1.3 使用旧命令 `webman-aot`，旧版 `self-update` 不会迁移到 v0.2.0。新版本数据根与旧版分开。
- 构建结果仍是项目的 `dist-aot/`，用于 Linux amd64 目标机。
- macOS PHP CLI 与独立 compiler-driver 按新版路径和标识重新构建。[macOS 运行时源码与重链接材料](https://github.com/supdger/webman-aot-builder/wiki/MacOS-Runtime-Source)单独提供，普通安装者不需要下载。

## 发布资产

| 用途 | 下载 |
| --- | --- |
| macOS Apple Silicon 轻量安装包 | [webman-aot-builder-0.2.0-macos-arm64.tar.gz](https://github.com/supdger/webman-aot-builder/releases/download/v0.2.0/webman-aot-builder-0.2.0-macos-arm64.tar.gz) |
| macOS Apple Silicon 完整安装包 | [webman-aot-builder-0.2.0-full-macos-arm64.tar.gz](https://github.com/supdger/webman-aot-builder/releases/download/v0.2.0/webman-aot-builder-0.2.0-full-macos-arm64.tar.gz) |
| Windows x64 轻量安装包 | [webman-aot-builder-0.2.0-windows-x86_64.zip](https://github.com/supdger/webman-aot-builder/releases/download/v0.2.0/webman-aot-builder-0.2.0-windows-x86_64.zip) |
| Windows x64 完整安装包 | [webman-aot-builder-0.2.0-full-windows-x86_64.zip](https://github.com/supdger/webman-aot-builder/releases/download/v0.2.0/webman-aot-builder-0.2.0-full-windows-x86_64.zip) |
| 摘要清单 | [SHA256SUMS.txt](https://github.com/supdger/webman-aot-builder/releases/download/v0.2.0/SHA256SUMS.txt) |

两个平台的 `-components.zip` 是轻量包准备组件的输入，不是安装包。`-macos-php-relink-materials.tar.gz` 是重链接材料，不是安装包。

## 已验证的边界

- 源码标签 `v0.2.0` 指向已合入 `main` 的提交 `da27614d560776fc8d162dbce6bf3a2622a27579`。四个安装包和两个组件包完成内容及 SHA-256 核对。
- macOS 轻量包与完整包安装、完整包离线准备、中立 Webman `doctor/build/verify`、回滚和卸载已通过。macOS 重链接材料经清单审计及隔离修改重链接自测。
- [Windows Server 2022 CI 运行 36302109981](https://github.com/supdger/webman-aot-builder/actions/runs/36302109981) 通过轻量/完整包内容对照（142/143 个受校验文件）、安装、版本、卸载、旧状态保留、中立 Webman `doctor/build/verify` 和 Linux amd64 musl ELF 回放。Windows 与 Mac smoke ELF SHA-256 相同，为 `95005fdcfa288464fefa5fd88f32886a0ae4cd30f7fa698103a2647a344f56e3`。源码重建的外层 ZIP 摘要与发布 ZIP 不同；比对的是内容，未声称外层 ZIP 逐字节复现。
- 中立 Linux amd64 产物在无网络 Docker 容器中通过静态 ELF 检查和本地 HTTP smoke。这不等于目标裸机或 SaiAdmin 数据库业务路径验收；实际部署应按 [Linux 目标机验收](https://github.com/supdger/webman-aot-builder/wiki/Linux-Acceptance) 执行。
- v0.2.0 没有可供默认 `self-update` 使用的已签名清单和可信签名密钥。请使用以上安装包升级。

更早的 SaiAdmin 与跨宿主测试记录见 [历史验证记录](https://github.com/supdger/webman-aot-builder/wiki/Verification)。这些历史记录有各自的版本、固定提交与验收边界，不能代替 v0.2.0 在用户目标机上的回归。
