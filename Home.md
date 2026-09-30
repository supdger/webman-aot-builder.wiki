# Webman AOT Builder

在开发电脑上，把 Webman / SaiAdmin 后端构建为 Linux amd64 musl 静态程序。目标项目无需安装 AOT Composer 插件。

| 用途 | 平台 |
| --- | --- |
| 安装工具与构建项目 | macOS Apple Silicon、Windows x64 |
| 部署生成的 `dist-aot/` | Linux amd64（x86_64） |

当前指南对应 **v0.3.0**：[下载 Release](https://github.com/supdger/webman-aot-builder/releases/tag/v0.3.0)。先查看[支持平台与兼容性](Compatibility)，再按开发机选择[macOS 安装](Install-macOS)或[Windows 安装](Install-Windows)。

安装后按[构建 Webman](Build-Webman)或[构建 SaiAdmin](Build-SaiAdmin)生成产物，再[部署到 Linux](Deploy-Linux)。本机构建校验和目标机业务验收的边界见[测试与验证范围](Verification)。

遇到问题查[常见问题](Troubleshooting)；维护者查[源码制作安装包](Build-from-source)。旧教程与发行说明保留在[历史版本索引](History)。完整目录见侧栏。
