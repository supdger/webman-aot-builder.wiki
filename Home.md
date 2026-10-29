# Webman AOT Builder

工具用于在开发电脑上把 Webman / SaiAdmin 后端构建为 Linux amd64 musl 静态程序。目标项目无需安装 AOT Composer 插件。

当前处于开发阶段，已有安装和使用失败反馈，完整使用流程尚未验收通过。已有检查及其适用范围见[测试与验证范围](Verification)。

| 用途 | 平台 |
| --- | --- |
| 安装工具与构建项目 | macOS Apple Silicon、Windows x64 |
| 部署生成的 `dist-aot/` | Linux amd64（x86_64） |

当前版本为 0.5.x（TypePHP 0.9.5、单文件失败自动降级解释执行）；验证边界见[测试与验证范围](Verification)，升级已有入口见[升级与卸载](Upgrade-Uninstall)。

公开包在[下载与发布记录](https://github.com/supdger/webman-aot-builder/releases)查找。先查看[支持平台与兼容性](Compatibility)，再按开发机选择[macOS 安装](Install-macOS)或[Windows 安装](Install-Windows)。

安装后按[构建 Webman](Build-Webman)或[构建 SaiAdmin](Build-SaiAdmin)生成产物，再[部署到 Linux](Deploy-Linux)。本机构建校验和目标机业务验收的边界见[测试与验证范围](Verification)。

遇到问题查[常见问题](Troubleshooting)；维护者查[源码制作安装包](Build-from-source)。已有记录与状态见[开发状态与历史记录](History)。完整目录见侧栏。
