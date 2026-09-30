# 测试与验证范围

## 当前状态

当前处于开发阶段，已有安装和使用失败反馈，完整使用流程尚未验收通过。下方检查只说明对应输入曾完成哪些验证，不能证明当前下载包或自己的项目已正常可用。固定版本、提交和运行记录用于追溯。

## 历史输入与验收层

| 版本 / 输入 | 安装与编译 | 产物静态校验 | Linux 启动与业务 |
| --- | --- | --- | --- |
| 正式 v0.3.0，`bfce7df…` | macOS / Windows 公开 setup 与完整包编译通过；轻量范围见下文 | 自动 `verify` 通过 | 本次引导验收未运行目标 Linux，也未验收数据库接口 |
| v0.3.0 开发候选 | 原生引导功能与失败路径通过 | 候选编译与验证通过 | 不代表正式资产或目标业务通过 |
| 历史锁定 SaiAdmin 输入 | 全量编译、跨宿主摘要比较已有记录 | 同一 ELF 静态检查已有记录 | Ubuntu 24.04 隔离虚拟机四条路径通过；CentOS 7 / Alibaba Cloud Linux 3 仅启动与验证码 |
| 历史 v0.1.x / v0.2.x | 按下方固定证据与对应 Release 查看 | 范围各异 | 不能自动延伸为当前版本或所有目标机通过 |

上述各层的验证结论仅限对应输入与已有证据。操作与业务验收仍按[构建指南](Build-Webman)、[部署指南](Deploy-Linux)及[Linux 进阶验收](Linux-Acceptance)执行。

## v0.3.0 正式资产与引导证据

macOS Apple Silicon 与 Windows x64 的原生私有安装测试覆盖源码入口、轻量 / 完整包选择、独立 setup 下载、摘要与清单校验、新安装版本检查，以及实际 Webman 项目编译后自动 `verify`。开发候选的 [Windows 原生验收](https://github.com/supdger/webman-aot-builder/actions/runs/36411284414) 覆盖三条实际项目构建链、取消、项目失败、HTTP 404、证书失败和损坏摘要处理；此记录证明引导功能，不代表其开发候选包就是正式 v0.3.0 资产。

[v0.3.0 正式 Release](https://github.com/supdger/webman-aot-builder/releases/tag/v0.3.0) 的安装包固定于提交 `bfce7dfd4c2cdc7e803767f8cc396dfbe913b751`。发布后的 [Windows 原生验证](https://github.com/supdger/webman-aot-builder/actions/runs/36429738499) 从公开地址匿名下载精确 setup 和安装包，在独立空缓存中运行 setup：轻量、完整包均安装并检查新版本 0.3.0，完整包编译 109 个文件后自动验证通过。macOS Apple Silicon 同样从公开地址匿名下载 setup ZIP，运行其中的实际 command，在独立空缓存中下载完整包、私有安装 0.3.0，并重新编译 109 个文件后自动验证通过。两平台保留用户 PATH，临时子进程已结束；轻量 macOS 安装复用发布前同字节的原生验证。

`verify` 检查构建产物的结构、完整性和工具报告的目标静态属性。本次引导流程的测试没有在 Linux 目标机启动生成程序，也没有验收数据库或业务接口；这部分按 [Linux 目标机验收](Linux-Acceptance) 执行。下方历史业务证据不自动延伸为 v0.3.0 的业务验收。

## 历史证据

以下表格主要是更名前形成的历史证据，固定提交与 Actions 运行不因仓库改名而变成 v0.2.0 的验收。v0.2.0 的验证摘要见 [历史 Release 记录](https://github.com/supdger/webman-aot-builder/releases/tag/v0.2.0) 和 [Windows CI 运行](https://github.com/supdger/webman-aot-builder/actions/runs/36302109981)。证据文件不进入默认分支的源码下载 ZIP，
也不进入安装包。

| 检查 | 已有证据 | 边界 |
| --- | --- | --- |
| SaiAdmin 全量编译与业务运行 | [编译、覆盖清单及隔离 Linux 四条业务路径](https://github.com/supdger/webman-aot-builder/blob/2ce04a4c5f6be438bb2c5fb5ff43925b20ab5272/evidence/2026-09-25-saiadmin-full-static-business-runtime.json) | 四条路径在 Ubuntu 24.04 隔离虚拟机通过，不是每台目标服务器都通过 |
| Mac / Windows 产物一致 | [跨宿主构建记录](https://github.com/supdger/webman-aot-builder/blob/2ce04a4c5f6be438bb2c5fb5ff43925b20ab5272/evidence/2026-09-25-saiadmin-full-static-business-runtime.json) | 已比较同一项目的 ELF、覆盖和资源摘要；修复运行数据排除后 Windows 未重复全量构建 |
| 两台现有 Linux 目标机 | [CentOS 7 虚拟机](https://github.com/supdger/webman-aot-builder/blob/2ce04a4c5f6be438bb2c5fb5ff43925b20ab5272/evidence/2026-09-25-centos7-vm-saiadmin-runtime.json) · [Alibaba Cloud Linux 3 ECS](https://github.com/supdger/webman-aot-builder/blob/2ce04a4c5f6be438bb2c5fb5ff43925b20ab5272/evidence/2026-09-25-alinux3-ecs-saiadmin-runtime.json) | 同一 ELF 的静态检查、启动和验证码通过；未在两台机器上做数据库登录验收 |
| 历史打包边界 | [运行数据排除与复核](https://github.com/supdger/webman-aot-builder/blob/2ce04a4c5f6be438bb2c5fb5ff43925b20ab5272/evidence/2026-09-25-runtime-export-package-fix.json) | 历史导出数据不再进入候选包 |
| v0.1.0 Windows 安装包 | [公开验收运行记录](https://github.com/supdger/webman-aot-builder/actions/runs/36174257212) | 新包安装、`doctor --repair`、中立 Webman 2.2.4 项目编译及 `verify` 通过；53 个直接编译、6 个 AOT 替代。此运行没有在 Linux 启动生成的程序 |
| v0.1.1 Windows 安装包 | [公开验收运行记录](https://github.com/supdger/webman-aot-builder/actions/runs/36217329199) | Windows Server 2022 上从源码两次构包并对照内容，安装时自动校验 payload，`doctor --repair`、环境健康检查、中立 Webman 2.2.4 项目编译、`verify` 与从项目目录卸载均通过；此运行没有在 Linux 启动生成的程序 |
| v0.1.2 Windows 安装包 | [公开验收运行记录](https://github.com/supdger/webman-aot-builder/actions/runs/36217867854) | 用不同修订标识从源码构包后，仅按公开说明传入 `-Compare` 自动读取参考包标识，逐文件对照通过；安装、组件准备、环境检查、中立 Webman 2.2.4 项目编译、`verify` 和卸载均通过。目标 Linux 运行未在此运行中复测 |
| v0.1.2 源码对照命令 | [Windows 验收运行记录](https://github.com/supdger/webman-aot-builder/actions/runs/36220391835) | GitHub 源码 ZIP 解压后和 Windows Git 检出分别执行固定的 `-CompareRelease` 命令，均自动下载并校验发布包、得到 134 文件 `[MATCH]`；生成包完成安装、版本检查和卸载。此项不重复声称业务或目标 Linux 运行验收 |

表格中的 `webman-aot` 命令是历史 v0.1.0–v0.1.2 验收记录里的旧命令。
当前版本命令为 `webman-aot verify`；它证明包结构和覆盖清单，不等于
目标机业务验收。新增插件、
更换依赖版本或修改业务代码后，应重新编译并执行项目自己的接口回归。

## 合并的历史原生平台记录

以下是旧发行说明中的独立测试记录，只限当时输入，不能延伸为当前安装正常或全部业务通过。

| 当时检查 | 固定记录 | 范围与限制 |
| --- | --- | --- |
| 命名与安装路径迁移后的包对照 | [运行 36302109981](https://github.com/supdger/webman-aot-builder/actions/runs/36302109981) | 轻量/完整包内容、安装卸载、旧状态保留、中立 Webman 构建与静态回放；外层 ZIP 不是逐字节复现 |
| 带空格的安装路径 | [运行 36313146404](https://github.com/supdger/webman-aot-builder/actions/runs/36313146404) | 当时产品树的两种包、安装与构建校验；不代表所有特殊字符路径 |
| 旧代次与同名命令升级 | [候选 36327435709](https://github.com/supdger/webman-aot-builder/actions/runs/36327435709) · [构包 36328243266](https://github.com/supdger/webman-aot-builder/actions/runs/36328243266) | 候选操作与正式构包是不同输入身份，需分开追溯 |
| 空缓存公开轻量包 | [运行 36329786002](https://github.com/supdger/webman-aot-builder/actions/runs/36329786002) | 下载组件、摘要检查、中立项目编译与校验；未代替目标业务 |
| Windows CRLF SaiAdmin 输入 | [候选 36341464889](https://github.com/supdger/webman-aot-builder/actions/runs/36341464889) | 构建与产物验证；不等于全部 SaiAdmin 依赖组合 |
| 后续正式构包与公开空缓存 | [构包 36367331390](https://github.com/supdger/webman-aot-builder/actions/runs/36367331390) · [在线验收 36369197969](https://github.com/supdger/webman-aot-builder/actions/runs/36369197969) | 正式包身份、安装与组件下载的历史结果；运行平台与业务范围按原记录确认 |

历史轻量/完整包的大小和摘要以相应 Release 的资产及校验清单为准；不在常设操作指南复制一份需要逐版同步的资产表。运行时重链接材料的固定摘要是可复现证据，仍保留在专门的[来源页面](MacOS-Runtime-Source)。
