# Webman AOT Builder

Webman AOT Builder 在 macOS Apple Silicon 或 Windows x64 开发电脑上，将 Webman 项目构建为 Linux amd64 静态可执行程序。当前版本是 [v0.2.3](https://github.com/supdger/webman-aot-builder/releases/tag/v0.2.3)，安装后的命令是 `webman-aot`；用 `webman-aot version` 确认显示 `webman-aot 0.2.3`。

![Webman AOT Builder 构建流程](https://raw.githubusercontent.com/wiki/supdger/webman-aot-builder/assets/build-flow.svg)

**第一次使用：**按 [下载安装与构建](https://github.com/supdger/webman-aot-builder/wiki/Install) 选择轻量包或完整包，校验、安装，在任意目录运行 `doctor` 检查并准备组件，再到**自己的 Webman 项目根目录**运行 `build`、`verify`。轻量包的 `doctor` 会联网准备组件。不需要克隆工具源码仓库，也不要把 GitHub 自动生成的 `Source code (zip)` 当作安装包。

- [v0.2.3 下载安装与构建](https://github.com/supdger/webman-aot-builder/wiki/Install)
- [v0.2.3 发布说明](https://github.com/supdger/webman-aot-builder/wiki/Release-0.2.3)
- [更新日志](https://github.com/supdger/webman-aot-builder/blob/main/CHANGELOG.md)：v0.1.0 至最新正式版的功能、修复与升级影响
- [从 v0.2.3 源码制作工具安装包](https://github.com/supdger/webman-aot-builder/wiki/Build-from-source)
- [SaiAdmin 兼容说明](https://github.com/supdger/webman-aot-builder/wiki/SaiAdmin-Compatibility)
- [Linux 目标机验收](https://github.com/supdger/webman-aot-builder/wiki/Linux-Acceptance)
- [历史验证记录](https://github.com/supdger/webman-aot-builder/wiki/Verification)
- [macOS 运行时源码与重链接材料](https://github.com/supdger/webman-aot-builder/wiki/MacOS-Runtime-Source)

v0.1.3 和 v0.2.3 都使用 `webman-aot` 命令，但新版程序安装在独立的 `webman-aot-builder` 用户数据目录。旧版 `self-update` 不会安装新版；按当前[安装说明](https://github.com/supdger/webman-aot-builder/wiki/Install)安装后，先核对命令位置和版本。

## 历史记录

以下页面仅供历史查阅，不作为新用户安装入口。新安装与旧版升级均请按 [v0.2.3 安装指南](https://github.com/supdger/webman-aot-builder/wiki/Install) 操作。

- [v0.2.2 历史记录](https://github.com/supdger/webman-aot-builder/wiki/Release-0.2.2)
- [v0.2.1 历史记录](https://github.com/supdger/webman-aot-builder/wiki/Release-0.2.1)
- [v0.2.0 历史记录](https://github.com/supdger/webman-aot-builder/wiki/Release-0.2.0)
- [v0.2.0 历史构包记录](https://github.com/supdger/webman-aot-builder/wiki/Build-from-source-0.2.0)
