# 支持平台与兼容性

当前安装与命令指南对应 v0.3.0，固定源码提交 `bfce7dfd4c2cdc7e803767f8cc396dfbe913b751`。

| 项目 | 范围 |
| --- | --- |
| 开发机 | macOS Apple Silicon（arm64）、Windows x64 |
| 输出目标 | Linux amd64（x86_64）、musl 全静态 ELF |
| 已有 Webman 组合 | Webman 2.2.4、Workerman 5.2.2 |
| 已有 SaiAdmin 组合 | SaiAdmin 6.1.5 与锁定 Composer 依赖 |
| 编译材料 | PHP 8.4.25、TypePHP 0.9.2、仓库锁定的静态 SDK |

不声称兼容所有 SaiAdmin、Webman 或第三方插件版本。适配受版本、源文件摘要与生成摘要约束；依赖或源码漂移时应重新适配和验收。Linux 各发行版的已有运行结果与限制见[验证范围](Verification)。Windows 可执行程序、macOS Intel 和 Linux 构建宿主不属于本指南支持范围。

目标项目无需 AOT Composer 插件。按[Webman 构建](Build-Webman)或[SaiAdmin 构建](Build-SaiAdmin)操作；新增插件、更换依赖、修改业务后重新构建并跑项目自己的接口回归。

## 兼容性依据

[锁定的 Webman / Workerman 输入](https://github.com/supdger/webman-aot-builder/blob/v0.3.0/compatibility/locks/webman-workerman-2026-09-25.json)与[TypePHP 补丁清单](https://github.com/supdger/webman-aot-builder/blob/v0.3.0/toolchain/patches/typephp/0.9.2/manifest.json)描述具体输入，不等于广泛版本兼容保证。历史证据不能自动延伸为每台服务器或当前版本的业务验收。
