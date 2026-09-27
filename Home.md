# Webman AOT Builder

Webman AOT Builder 在 macOS Apple Silicon 或 Windows x64 开发电脑上，将 Webman 项目构建为 Linux amd64 静态可执行程序。当前版本是 [v0.2.0](https://github.com/supdger/webman-aot-builder/releases/tag/v0.2.0)，命令为 `webman-aot-builder`。

![Webman AOT Builder 构建流程](https://raw.githubusercontent.com/wiki/supdger/webman-aot-builder/assets/build-flow.svg)

**第一次使用：**按 [下载安装与构建](https://github.com/supdger/webman-aot-builder/wiki/Install) 选择安装包、校验、安装，然后在自己的 Webman 项目目录运行 `doctor`、`build` 和 `verify`。不需要克隆源码仓库，也不要下载 GitHub 自动生成的 Source code ZIP 当安装包。

- [下载安装与构建](https://github.com/supdger/webman-aot-builder/wiki/Install)
- [SaiAdmin 兼容说明](https://github.com/supdger/webman-aot-builder/wiki/SaiAdmin-Compatibility)
- [Linux 目标机验收](https://github.com/supdger/webman-aot-builder/wiki/Linux-Acceptance)
- [v0.2.0 发布与验证范围](https://github.com/supdger/webman-aot-builder/wiki/Release-0.2.0)
- [从源码制作安装包](https://github.com/supdger/webman-aot-builder/wiki/Build-from-source)
- [历史验证记录](https://github.com/supdger/webman-aot-builder/wiki/Verification)
- [macOS 运行时源码与重链接材料](https://github.com/supdger/webman-aot-builder/wiki/MacOS-Runtime-Source)

v0.1.3 是旧名称 `webman-aot`；它不会通过 `self-update` 转为 v0.2.0。新版独立安装，数据目录互不覆盖。具体步骤见[从旧版切换](https://github.com/supdger/webman-aot-builder/wiki/Install)。
