# Webman AOT Builder

Webman AOT Builder 在 macOS Apple Silicon 或 Windows x64 开发电脑上，将 Webman / SaiAdmin 项目构建为 Linux amd64 静态可执行程序。

## v0.3.0 一次启动流程

从 [v0.3.0 Release](https://github.com/supdger/webman-aot-builder/releases/tag/v0.3.0) 下载开发机对应的 setup，或启动源码中的 `build.command` / `build.cmd`。选择轻量包或完整包、确认安装、选择项目目录后，工具会自动完成下载、校验、安装、新版本检查、项目构建和 `dist-aot/` 验证。每一步会告诉你状态，结束时显示结果及下一步，失败时显示原因、建议和本机日志位置。

- [安装并构建项目](Install)：下载 setup、启动、包类型选择、成功与失败提示
- [从源码开始](Build-from-source)：获取 v0.3.0 源码并启动一个入口
- [验证范围](Verification)：开发机验证与 Linux 业务验收的区别
- [SaiAdmin 兼容说明](SaiAdmin-Compatibility)：适用范围与项目要求
- [Linux 目标机验收](Linux-Acceptance)：部署后检查启动、数据库与业务接口
- [更新日志](https://github.com/supdger/webman-aot-builder/blob/main/CHANGELOG.md)

历史步骤保留在 [v0.2.3 安装指南](Install-0.2.3) 与 [v0.2.3 源码构建指南](Build-from-source-0.2.3)。
