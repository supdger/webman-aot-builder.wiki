# Webman AOT Builder v0.3.0

Webman AOT Builder v0.3.0 提供统一引导流程：macOS 运行 build.command，Windows 运行 build.cmd，从一个入口选择轻量或完整包，完成下载、SHA 校验、构包自检和安装，再选择项目目录自动 build + verify。

独立 setup 支持自动下载对应平台安装包，校验大小和 SHA-256 后进入安装与项目流程。安装和下载显示阶段、实际进度、失败原因及解决建议；轻量包联网准备组件，完整包可离线准备。Windows 私有 PHP 支持中文安装与项目路径。

修复任意目录层级 .DS_Store 变化引起的源码快照和镜像误报；真实源码变化仍中止构建。

安装和使用：https://github.com/supdger/webman-aot-builder/wiki/Install
源码构建：https://github.com/supdger/webman-aot-builder/wiki/Build-from-source

选择匹配开发机的 macOS Apple Silicon 或 Windows x64 资产。macOS setup ZIP 解开后运行 .command，Windows 运行 setup.cmd。SHA256SUMS 覆盖八项下载资产；GitHub 自动源码 ZIP 不是安装包。

verify 覆盖构建机结构、完整性及静态属性，不代替 Linux 目标机的启动、数据库和业务接口验收。

[正式 Release 与下载资产](https://github.com/supdger/webman-aot-builder/releases/tag/v0.3.0)
