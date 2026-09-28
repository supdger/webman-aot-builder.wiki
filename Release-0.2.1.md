# Webman AOT Builder v0.2.1

> **历史版本，已由 v0.2.3 替代。** 新安装或旧版升级请使用 [v0.2.3 安装指南](https://github.com/supdger/webman-aot-builder/wiki/Install)；下方保留当时步骤和证据，不作为当前安装建议。

[v0.2.1 Release](https://github.com/supdger/webman-aot-builder/releases/tag/v0.2.1) 提供 macOS Apple Silicon 和 Windows x64 的轻量包、完整包。当时的[下载安装与构建说明](https://github.com/supdger/webman-aot-builder/wiki/Install-0.2.1)保留为历史记录，分别写明「终端」和 PowerShell 的下载、校验、安装、卸载命令，以及安装包目录和 Webman 项目目录的区别。

## 这一版的变化

- 安装后的短命令为 `webman-aot`，版本输出为 `webman-aot 0.2.1`。v0.1.3 也使用这个短命令；安装后需检查版本和命令路径。新版用户数据仍在独立的 `webman-aot-builder` 目录。
- 轻量包在有效 Webman 项目根目录首次运行 `webman-aot doctor` 时联网下载、校验并准备编译组件；完整包在安装时离线准备组件。两种包随后都按 `doctor` 显示 `Result: healthy` → `build` → `verify` 的顺序使用。
- 安装与编译器路径处理已覆盖 macOS 用户数据目录中的空格，以及 Windows 用户数据目录中的空格和项目目录里同名编译器文件的情况。

## 安装包

| 开发电脑 | 轻量包 | 完整包 |
| --- | --- | --- |
| macOS Apple Silicon | [webman-aot-builder-0.2.1-macos-arm64.tar.gz](https://github.com/supdger/webman-aot-builder/releases/download/v0.2.1/webman-aot-builder-0.2.1-macos-arm64.tar.gz) | [webman-aot-builder-0.2.1-full-macos-arm64.tar.gz](https://github.com/supdger/webman-aot-builder/releases/download/v0.2.1/webman-aot-builder-0.2.1-full-macos-arm64.tar.gz) |
| Windows x64 | [webman-aot-builder-0.2.1-windows-x86_64.zip](https://github.com/supdger/webman-aot-builder/releases/download/v0.2.1/webman-aot-builder-0.2.1-windows-x86_64.zip) | [webman-aot-builder-0.2.1-full-windows-x86_64.zip](https://github.com/supdger/webman-aot-builder/releases/download/v0.2.1/webman-aot-builder-0.2.1-full-windows-x86_64.zip) |

校验文件：[SHA256SUMS](https://github.com/supdger/webman-aot-builder/releases/download/v0.2.1/SHA256SUMS)。四个安装包的 SHA-256 在[安装指南](https://github.com/supdger/webman-aot-builder/wiki/Install-0.2.1)的对应命令中逐一核对。`-components.zip` 供轻量包准备组件，`-php-relink-materials.tar.gz` 是 macOS 运行时源码与重链接材料；都不是安装包。

## 验证范围

- [Windows Server 2022 CI 运行 36313146404](https://github.com/supdger/webman-aot-builder/actions/runs/36313146404) 在 0f03019 产品树上通过了轻量包、完整包的安装、`doctor/build/verify`，以及带空格的安装路径和项目目录同名编译器文件检查。
- macOS 在同一产品树的实包安装和 Webman 构建路径已验证。v0.2.1 Release tag 指向合并提交 `252e1124a71e9c338d5be529e2cf78bc2d986008`；发布资产的摘要已与本地最终构包文件逐一核对。
- macOS 公共轻量包已在无组件缓存环境完成在线准备：`doctor` 从 v0.2.1 Release 下载组件，摘要为 `d37c3b818d0dd93aea7442f58d3ddc618b669d3f585c7b23a99580d2e59f63ab`，解压 `7611/7611` 个文件并显示 `Result: healthy`；随后 `build` 完成 `109/109`，`verify` 检查 14 个文件。Windows 公共轻量包的实际在线下载路径仍未单独验收。

`verify` 检查构建出的 `dist-aot/` 结构与静态属性。将整个目录部署到 Linux amd64 后，还须按 [Linux 目标机验收](https://github.com/supdger/webman-aot-builder/wiki/Linux-Acceptance)检查启动和业务路径。历史 v0.2.0 的说明和证据见[发布记录](https://github.com/supdger/webman-aot-builder/wiki/Release-0.2.0)与[旧版安装说明](https://github.com/supdger/webman-aot-builder/wiki/Install-0.2.0)。
