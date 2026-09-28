# Webman AOT Builder v0.2.3

[v0.2.3 Release](https://github.com/supdger/webman-aot-builder/releases/tag/v0.2.3) 提供 macOS Apple Silicon 与 Windows x64 的轻量包、完整包和 [SHA256SUMS](https://github.com/supdger/webman-aot-builder/releases/download/v0.2.3/SHA256SUMS)。首次使用请按 [v0.2.3 安装指南](https://github.com/supdger/webman-aot-builder/wiki/Install) 选择开发机平台和包类型，校验下载文件，再安装。公开 Release 的八个资产名称、大小与 SHA-256 已与正式构包文件核对，安装指南中的四个安装包摘要与公开资产一致。

## 这一版的变化

- 修复 SaiAdmin 6.1.5 在 Windows Git 工作区下的 `support/bootstrap.php` 换行兼容问题。Git 索引为 LF、工作区由 `core.autocrlf=true` 检出为 CRLF 时，构建器在隔离构建镜像中规范化这一已知的 CRLF 换行，再进行受摘要约束的适配。无需修改项目源码或全局 Git 设置。其他源码差异与未知版本仍拒绝静默适配。
- `webman-aot doctor` 继续检查开发机与工具链，可从任意目录运行。轻量包普通 `doctor` 自动准备缺失组件；`doctor --check` 和 `doctor --json` 只检查。`build` 仍须在自己的 Webman 项目根目录运行。
- 安装后的命令仍为 `webman-aot`，版本输出应为 `webman-aot 0.2.3`。[v0.2.2 安装指南](https://github.com/supdger/webman-aot-builder/wiki/Install-0.2.2) 和 [发布记录](https://github.com/supdger/webman-aot-builder/wiki/Release-0.2.2) 保留历史版本说明。

## 验证记录

- 正式源码为 main `70b1344`。
- [Windows 候选回归 CI](https://github.com/supdger/webman-aot-builder/actions/runs/36341464889) 完成原始 CRLF SaiAdmin 项目的 `build/verify`，记录为 2,057 个文件、88 个受管理文件；该次验收的应用代码与正式 main 逐字节一致。
- [Windows 正式资产 CI](https://github.com/supdger/webman-aot-builder/actions/runs/36367331390) 已成功。Windows 正式轻量包为 7,864,053 字节，SHA-256 为 `726257b061404debf3502dc26262c15a923124b4a8f5bf728f594fd4288aa95d`；完整包为 342,615,119 字节，SHA-256 为 `271e9499fd4042ab031dca675b02ff2fae90ac925d6fcb6660f417ae58182e49`。
- macOS 正式轻量包为 8,524,619 字节，SHA-256 为 `03f2e21112ca70e207f94b9962b7fa542531470cb9b7d9df731e90d22b3cfb52`；完整包为 265,181,452 字节，SHA-256 为 `5784b163aeb6b1c5f9f038c46bdc29eac95ef769fc82439a34a7d206086a9774`。
- macOS 正式两包分别在隔离安装目录完成安装、`version` 和任意目录的普通 `doctor`，均显示健康。轻量包预置了同 SHA-256 的组件归档；完整包离线安装。此记录不包含公开下载后的空缓存在线组件准备。
- Windows 正式资产 CI 的 8 项检查全部通过：两包分别校验 138/139 个 payload 文件，在含空格的路径安装，检查 `version` 并从非项目目录运行普通 `doctor`。轻量包预置组件，完整包离线安装。
- 独立验收核对了全部 7 个资产的实际 SHA-256 与大小、四个安装包的 revision/main 信息，以及 125 个应用文件与正式 main 的逐字节一致性。
- macOS 公开的四个归档与 SHA256SUMS 已下载，大小和摘要均与正式清单一致。公开轻量包在新的隔离安装目录和零文件组件缓存中完成安装。在非项目目录 `/private/tmp` 用短命令确认 `version` 为 0.2.3 后，普通 `webman-aot doctor`（不加 `--repair`）自动下载公开 v0.2.3 macOS 组件，校验 7,611/7,611 个文件并显示 `Result: healthy`。安装后的 125 个应用文件仍与正式 main 逐字节一致。
- [Windows 公开轻量包在线验收 CI](https://github.com/supdger/webman-aot-builder/actions/runs/36369197969) 在 2 分 24 秒内通过：公开的两个 Windows 安装包、组件与 SHA256SUMS 均匹配正式大小和摘要；轻量包新安装时组件缓存为空且未预置组件，普通 `webman-aot doctor`（不加 `--repair`）实际下载公开 v0.2.3 Windows 组件。版本为 0.2.3，`doctor` 显示健康。

## 验收边界

上述记录覆盖隔离环境中的原生安装与候选 CRLF 构建，不等同于用户本机或目标 Linux 的运行验收。macOS 与 Windows 的公开轻量包已验证空缓存普通 `doctor` 在线组件准备；完整包的隔离离线安装结果见上文。

`verify` 检查构建分发包的结构与静态属性；Linux amd64 目标机的启动、数据库和业务接口仍须按 [Linux 目标机验收](https://github.com/supdger/webman-aot-builder/wiki/Linux-Acceptance) 单独检查。
