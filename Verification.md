# 测试与验证范围

## 当前状态

当前处于开发阶段。实际安装包的安装、构建与续编已完成下方验证，Linux 数据库和业务流程尚未完整验收。固定提交、包摘要和运行记录用于追溯；自己的项目仍须执行接口回归。

## 0.4.6 临时工作区清理修复

[0.4.6 Release](https://github.com/supdger/webman-aot-builder/releases/tag/v0.4.6) 于 2026-10-10（UTC）正式公开，Packagist 已列出 `v0.4.6`。安装与升级沿用[固定入口](Upgrade-Uninstall)，不需要先卸载旧版本。

0.4.5 用户日志显示编译和链接成功，后续删除临时工作区时出现 `Directory not empty`，整轮构建仍失败。0.4.6 对文件和目录删除及可复现的目录枚举后新增文件竞态做有界重扫和重试；最多六次，持续写入、权限不足、文件删除失败及不安全目录仍拒绝并提示原因。专项覆盖短暂新增 .DS_Store、持续普通文件写入、实际权限失败、外部链接和被替换的清理根；既有续编工作区回归保持。

本次构建命令由平台原生机制监督本任务进程；正常成功须等本任务子进程退出，异常残留经有界收尾后明确失败，原失败码或取消异常保留。macOS 使用随包组件，Windows 使用系统原生 Job，不强杀外部程序。最终同源修订 `339fca369fd5c07fa03b5eb6b91bf9962973947e` 的 macOS 轻量/完整包各自实际通过包内八个生命周期场景和 Workspace；Windows [最终包 CI](https://github.com/supdger/webman-aot-builder/actions/runs/38065992300) 的完整包实际通过十个场景和 Workspace，轻量包隔离安装通过，且两包 197 个共有 app/runtime 文件逐字节相同。Windows 未宣称两个包各自重复实跑十项。双平台包内证明经过独立核对；正式公开资产已按大小和 SHA-256 冻结，公开 macOS 消费结果见下方，Windows 项目消费保持草稿资产的实际范围。POSIX 打开 FD 的 unlink 行为与 Windows 句柄限制分别验证，不将外部持续占用写成必能删除。

[Windows 草稿资产实际项目消费 CI](https://github.com/supdger/webman-aot-builder/actions/runs/38067362451) 已通过：110 个总编译单元、109 个 checkpoint 单元，首轮、重复、损坏缓存、源码变化及全量重建五轮全部退出 0，复用分别 0、109、107、108、0。强制中断后入口重试复用 10 个完成单元、重编其余 100 个，退出 0 且无本任务进程残留，持久 PATH 不变。此项保持草稿资产消费范围，不宣称 Windows 正式公开资产另跑了一轮。

macOS 的独立消费者通过 Packagist 干净安装正式 0.4.6 Composer 入口，并实际下载公开完整包完成私有安装（setup 286.489 秒、退出 0）。另以真实隔离 0.4.5 运行时执行自动升级，正式小包准备与切换 32.688 秒退出 0，校验复用 7,620 个文件（865,520,900 字节），没有组件下载。两套激活环境均 ready 为 0.4.6，公开 Composer ZIP 的 13 个成员、生产源码和原生 helper 身份核对一致，实际加载的 ProcessOutput 保留退出码 7；51 个编译器补丁和 48 个 after 摘要匹配。公开 Composer 父超时 1 秒、PTY 菜单等待 2 秒的引导退出 0。全部使用独立临时安装，不改用户宿主。

本次不改变编译器链、组件 ABI 或项目源码，用户失败目录与宿主安装未动，也不据编译成功声称失败目录已有可用产物。升级后仍通过原构建入口重试，使用实际完成结果判断。此处区分源码、实际包内验证与公开消费；正式 macOS 消费、双平台包内专项与 Windows 草稿项目消费均按上述实际范围通过。下方 0.4.5 公开记录保留原版本和范围。

## 0.4.5 发布与已有源码验证

[0.4.5 Release](https://github.com/supdger/webman-aot-builder/releases/tag/v0.4.5) 于 2026-10-10（UTC）正式公开，Packagist 已列出 `v0.4.5`。安装与升级继续使用现有[固定入口](Upgrade-Uninstall)，无需先卸载旧环境。

0.4.4 标签保持原样，其 Release 保留草稿，未作为正式发行入口；测试包改为 0.4.5。Windows 实际包消费发现的插件源码补齐问题位于文件系统路径规范化边界，0.4.5 统一 PSR-4/PSR-0 扫描与匹配分隔符，保留生产范围与覆盖校验。下面的完整编译证据来自此前 0.4.4 源码候选，按原输入和版本保留；本版 Windows 原生包消费已通过下述 CI；公开 Release、Composer 消费与目标业务按各自证据判断。

[Windows 公开包消费者 CI 38056619307](https://github.com/supdger/webman-aot-builder/actions/runs/38056619307) 在实际 Windows runner 的隔离目录安装 0.4.5 轻量/完整包，路径含中文和空格，使用安装后的入口构建和校验项目，持久 PATH 保持不变。构包修订为 `c277ffd3ff51418ac14328e138054b919304306f`，消费者脚本修订为正式发布提交 `a5bfd05f20516930837e40e4e72ca7ede5f9f105`。本次校验作用域为构建宿主结构与完整性，CI 匿名取得正式 Release 的同版公开资产；不能据此声称用户自己的项目、Linux 应用或业务已验收。

项目共 110 个编译单元，其中 109 个支持 checkpoint，SDK 的 `core/closure.cc` 不写 checkpoint。首轮、原输入重试、损坏对象及记录、修改源码、全量重建五轮均退出 0，复用分别为 0、109、107、108、0。另强制终止构建父进程及记录到的子进程后，入口重试复用 16 个已完成单元、重编其余 94 个并完成链接；并发请求安全拒绝，最后没有残留本次进程。

macOS 的隔离消费者已通过 Packagist 安装 0.4.5 Composer 入口，并实际取得正式公开完整包、安装及校验私有 0.4.5 运行时；组件补丁身份为 51 个补丁和 48 个 after 摘要。该安装验证使用独立临时目录，不升级用户现有宿主。旧 0.4.3 实际完整运行时安装后，公开 Composer 入口升级至 0.4.5，准备阶段下载 9,536,535 字节的同版小包，复用校验通过的 7,592 个文件（864,177,882 字节），应用包内 28 个必要替换文件，没有重新下载完整组件包。切换后运行时版本、自检及前端检查通过。已启用插件的公开 Composer 入口在父超时 1 秒、引导等待 2 秒的实际测试中退出 0；禁用插件的同环境负对照在约 1 秒后超时并非零退出，保持 Composer 原限制。公开 Composer 安装、版本查询及 guide 入口均经过独立消费者实际执行，未替换用户本机安装。

在 macOS Apple Silicon 隔离目录，保留实际项目的生产 Composer 锁和原项目源码，使用 0.4.4 修复所对应的编译器链完成 2,036 个前端转换及参数信息生成、1,890 个 Linux 目标 C++ 单元、静态链接和产物完整性校验。构建全过程 615.792 秒，编译器过程 593.1 秒；耗时只代表本次输入和机器。

最终 `server` 为 202,168,632 字节的 Linux x86_64 ELF，SHA-256 为 `d03bd693e9e5f0759f08a19c61057f47b02d76e4b5b648db17983586929e9e28`，没有 PT_INTERP、PT_DYNAMIC 或 NEEDED 依赖。隔离产物校验覆盖 40 个文件、82 个直接编译文件及 11 个 shadow 文件；原项目 `composer.json`、`composer.lock`、`vendor/composer/installed.json` 摘要保持不变。该结果是源码候选及隔离产物验证，不能替代公开安装包的干净安装或目标应用验收。

Composer 父入口超时修复在实际 macOS PTY 上通过父 1 秒、菜单等待 2 秒正反例；其他命令及禁用插件仍保持原限制。正常等待、半行、EOF、终端读取故障和父入口结束的专项回归通过。编译转换的关键动态值、可选声明、函数查找、原生合同、作用域与所有权边界经过普通 PHP 与独立宿主 C++ 进程对照；这些宿主进程不是 Linux ZTS 跨请求运行。

Linux 原生应用、数据库和业务请求尚未验证，用户 Windows 真机完整项目流程也未验。仍有已知旧的嵌套 finally return 控制流缺口：inner finally 中 return 时，外层 finally 在部分转换结果中未执行；本轮合法 Goto/finally 修复不等于通用 Return 控制流修复。不宣称所有项目或全部 PHP 写法兼容。正式测试包状态见 [0.4.5 Release](https://github.com/supdger/webman-aot-builder/releases/tag/v0.4.5)。

## 实际完整包续编验证

2026-10-01，作者 Agent 在 macOS Apple Silicon 隔离目录安装实际原生完整包，然后通过安装后的启动器运行中立 Webman 109 单元项目。固定原生构包修订为 `f3609c91bdcbb4b51b7edd88aa16ffa51c6ae8ba`；安装后没有覆盖为源码副本。

| 操作 | 已复用 / 总单元 | 命令全过程耗时 | 结果 |
| --- | --- | --- | --- |
| 首轮构建 | 0/109 | 33.65 秒 | 全编、链接及产物校验通过 |
| 同输入重试 | 109/109 | 20.40 秒 | 复用后重新链接及产物校验通过 |
| 损坏对象及完成记录 | 107/109 | 22.19 秒 | 两单元重编，产物校验通过 |
| 源码变化 | 108/109 | 23.69 秒 | 变更单元重编，产物校验通过 |
| `build --fresh` | 0/109 | 30.78 秒 | 全编及产物校验通过 |

该包名为 `webman-aot-builder-0.4.0-full-macos-arm64.tar.gz`，大小 264,120,501 字节，SHA-256 为 `ad24551775525cb0f75a15db747186fa13ae4687dcd9af6acbbb491e0a297f3c`。首轮与同输入重试的 ELF SHA-256 均为 `6ed6a272f74d2a3afd470c16213f78644e5945954804f7df063385df3af45708`。

这些是本地实际完整包安装与构建记录，不等于公开资产匿名下载、Composer 0.4.0 自动准备、Windows 0.4.0 真机续编、PHP 8.1 或 Linux 业务验收。独立验收、Windows CI 和公开发布状态须按各自固定记录补充；不能将源码候选检查记成正式包验证。耗时因输入和机器而异，没有承诺所有项目加速比例。

## Windows 原生 CI

[固定源码运行 36894653041](https://github.com/supdger/webman-aot-builder/actions/runs/36894653041) 在 Windows Server 2022 runner 上实际安装同版轻量/完整包，安装与项目路径包含中文和空格。原生包仍由 `f3609c91bdcbb4b51b7edd88aa16ffa51c6ae8ba` 构建，消费者辅助脚本固定于 `726495246b6b7e96de2ffe1c9129a696eba1d662`。

| 操作 | 复用 / 总单元 | 全过程耗时 | 结果 |
| --- | --- | --- | --- |
| 首轮构建 | 0/109 | 49.50 秒 | 全编、链接及产物校验通过 |
| 同输入重试 | 109/109 | 21.46 秒 | 重新链接及产物校验通过 |
| 损坏对象及完成记录 | 107/109 | 21.74 秒 | 两单元重新编译 |
| 源码变化 | 108/109 | 28.55 秒 | 变更单元重新编译 |
| 全量重建 | 0/109 | 49.87 秒 | 全编及产物校验通过 |
| 强制中断编译进程树后重试 | 14/109 | 见原生日志 | 重编剩余95单元、重新链接、校验并发布产物 |

强制中断场景先结束构建父进程（此时6项已完成、7个旧子进程仍活），再按记录的PID和创建时间结束本任务旧native子树（此时14项已完成），然后立即从安装后的公共 `webman-aot.cmd` 重试。新attempt与旧attempt不同；同项目并发构建安全拒绝，退出码78。任务进程清理检查为空，用户与系统PATH保持不变。

另一次只结束父进程的[实际恢复记录](https://github.com/supdger/webman-aot-builder/actions/runs/36891550954)显示旧子进程继续完成全部对象，重试合法复用109/109并重新链接、校验成功；该运行最后的测试要求部分复用，因此整轮CI状态为失败。本节正式通过记录使用上方固定运行。Windows CI 是原生runner执行；用户Windows物理机续编、PHP8.1流程与Linux业务验收仍未完成。

## 源码候选续编验证

以下是 2026-10-01 在 macOS 的受控源码候选验证；正式发行安装和公开资源下载须另列实际完成记录，不能用此处源码结果替代。

| 检查 | 已观察结果 | 范围 |
| --- | --- | --- |
| 首轮与不改输入重试 | 首轮全编 109 单元；重试复用 109/109，重新链接，ELF SHA-256 一致 | 同一中立 Webman fixture，非所有 Webman / SaiAdmin 项目 |
| 中断恢复 | 强制终止父进程后，重试复用已提交的完整对象、重编其余单元 | macOS 实际进程；旧子进程写独立attempt，完整对象经摘要校验后复用 |
| 损坏缓存 | 损坏对象或截断完成记录不能复用，对应单元重新编译 | 对象与元数据失效；不代表任意磁盘损坏可恢复 |
| 输入变化 | 源码变化触发对应重编；工具链、头文件、SDK 配置及 flags 字节变化触发缓存失效检查 | 实际文件及子进程验证，不等于每种 ABI 组合均编译验收 |
| 全量重建 | `--fresh` 复用 0/109，重新编译并验证产物 | 不清理旧缓存及失败 attempt |
| 失败与重试 | 文件级失败归因后自动降级解释执行并发布产物；整轮失败不发布新产物，修复后重建成功 | 失败文件与原因记录于产物清单；整轮失败保留原始错误及退出码 |

Windows 0.4.0 真机硬退出恢复与 PHP 8.1 原生流程尚未验证。上述候选结果不证明公开安装、Composer 自动取得 0.4.0 资源或 Linux 启动、数据库及业务接口验收。候选与正式资产身份、安装证据以发布时固定的提交及下载摘要补充；操作见[安装入口](Install)与[源码构建指南](Build-from-source)。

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
