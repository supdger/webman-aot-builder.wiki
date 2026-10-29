# AOT 适配原理

工具在项目的隔离副本生成适配，原项目源码保持原状。无法直接编译的源码不再使构建失败：文件级失败自动归因、标记为解释执行档并在有界次数内重试，该文件原样内嵌由运行时 Zend 解释器执行；工具材料、路径和输出摘要漂移仍会报错。这页面向维护适配与业务源码的开发者。

## 已处理的运行差异

- Webman、Workerman、ThinkORM、Carbon、Symfony 与 SaiAdmin 的编译期
  改写保留本次输入及生成输出完整性校验；旧项目模板不适用时原样交由 TypePHP，不静默排除源码。
- 0.4.5 编译器区分普通 PHP 方法与 Native 转换方法。普通 `toArray()` 保留原签名、参数调用、动态返回及继承合同，不根据方法体或接口 PHPDoc 强制补 `: array`，也不强制转换返回值。Native 转换方法继续验证其必要签名。
- 文件系统路径在 PSR-4/PSR-0 扫描、匹配及缓存身份边界统一分隔符，同一 Windows 文件不产生混合斜杠入口；生产范围和覆盖检查继续保留。编译输入依据已安装且与生产 Composer 锁一致的 PSR-0/PSR-4、classmap 和 autoload files 补齐；按实际目标 SDK 与函数提供顺序准备适用 helper，保留路径、链接和摘要校验。已确认属于 Composer 惰性加载且没有顶部执行副作用的可选 PSR-4 声明，只有在声明图和条件均得到验证后才能延后；真正请求缺失类、trait 或接口时仍保留 PHP 加载错误，不自动安装包或创建空声明。
- 0.4.5 编译器按已验证目标 SDK 函数元数据、原 PHP 命名空间查找与参数入口合同处理适用动态值存储；普通 PHP 已知局部混合值和字符串/动态值按位取反保留原结果、求值次数及错误行为。新增推断保持未知来源、goto、Native 与引用边界；专项宿主运行对照不等于完整 Linux 程序或业务已验收。
- 目标原生类及其方法依据实际 SDK 归档、静态注册和完整合同识别；编译器宿主未加载对应扩展不直接视为目标缺失。函数调用类型预测不提前解析参数，实际调用继续校验参数与作用域。上述专项通过不代表完整项目已生成可执行文件。
- 普通 PHP 构造、析构方法的显式调用保留原返回值，new 与自动析构按 PHP 行为忽略返回值；相关普通 PHP 类的局部赋值保留实际值，typed 调用和 Native 合同继续验证。generator overlay 仅排除无声明 toArray 强制 array 的旧规则，保留已有类型及其他适配规则，不放宽继承合同。
- 0.4.5 保留已识别 switch 的合法 Goto 与最后物理 case 自然结束，Goto 退出 try/catch 时按词法边界执行 finally；catch 局部变量保留实际 PHP scalar/Object 值及异常对象所有权。该切片不代表通用 Return 控制流完整兼容，仍有已知嵌套 finally return 边界未修；前端与宿主专项通过不代表 Linux 目标链接、ELF 或应用运行通过。
- 普通 foreach-list 已知混合局部值保留 PHP 实际值、空迭代与对象所有权；C++ 临时声明的准备不改变实际赋值点，switch 临时值仍需保持 PHP 作用域和释放时机。参数、Native、引用及未知来源边界不因这些局部转换放宽；版本完整构建与目标运行分别验收。
- TypePHP 生成的 Symfony Intl polyfill 会与静态 PHP SDK 的原生 Intl
  函数重复注册。AOT 副本按实际目标 SDK 和已选函数提供者保留仍缺少的补充函数，
  不重复声明已提供的函数；原始 Composer 包不改。
- `webman/captcha` 1.0.5 的五个字体文件是运行资源，已纳入受摘要校验的
  产物清单。缺少字体时，即使服务启动，验证码仍会返回业务错误。
- TypePHP 生成匿名类时会给部分方法补 `mixed` 返回类型；原方法中
  合法的 `return;` 因此需要同时改成等价的 `return null;`。特例
  `parent` 类型必须保留为 PHP 关键字，不能解析成命名空间类名。
  这两处在锁定 TypePHP 0.9.5 源码上以小补丁修正，不改业务或依赖源码。
- Windows 的构建 PHP 可以加载 OPcache，Mac 的构建 PHP 则没有。TypePHP
  原本据此选择不同的匿名类嵌入方式，导致 Windows ELF 带入宿主路径。
  全静态 Linux 目标统一使用源码嵌入；不改变 TypePHP 的普通目标模式。
- TypePHP 曾将构建宿主的 `PHP_EOL` 直接写入生成代码，且会把 Windows
  独有的三个 `sapi_windows_cp_*` 函数当成 Linux 内建函数。全静态目标
  分别固定 Linux 换行值、排除这些 Windows 函数；否则两端会生成不同
  的代码和函数编号。
- 全静态目标的 `PHP_MAXPATHLEN` 和 `T_*` Token 编号不能取构建宿主的
  PHP 值：前者按锁定的 Linux musl SDK 为 4096，后者从目标 SDK 的
  `zend_language_parser.h` 读取。
- TypePHP 扫描目录时必须按统一为 `/` 的路径比较键排序；直接比较本机
  路径会让 Mac 的 `目录/文件` 与 Windows 的 `目录\文件` 排序不同，
  连带改变类注册和稳定编号。此修正只改变编译器的扫描顺序，不拆分
  SaiAdmin 业务源码。
- Linux 全静态目标不得从 Windows 构建 PHP 反射 `sapi_windows_*` 的
  参数和返回信息；这些函数不是目标 Linux PHP 的内建函数。该屏蔽仅在
  `--full-static` 下启用，普通 PHP 与其他 TypePHP 目标模式保持原状。
- `dist-aot/.env` 是部署时外置文件，不从源码项目复制。更改数据库连接
  不需要重编业务 ELF；需重新运行真实接口验收。

## 新代码约束

业务 PHP 不应依赖顶层执行语句、变量变量、`switch` 隐式落空、
非可变参数接收额外参数、动态调用中的隐式引用、
`Closure::bind()`/`bindTo()`/`call()`、动态 `include`/`eval`、
不稳定的魔术静态调用，或同一局部变量跨不兼容类型重赋值。
配置、模板和明确登记的第三方动态文件可以随包；自有业务 PHP 和
已安装插件的业务 PHP 必须直接编译或由可追溯的 AOT 副本替代。
新增插件后应重新执行构建和业务验收，不能把 ELF 生成视为功能成功。
新增插件的直接编译和 Linux / 普通 PHP HTTP 路由对照，证据是在仓库更名前生成，
其固定提交链接沿用当前仓库地址，见
[中立插件验证记录](https://github.com/supdger/webman-aot-builder/blob/2ce04a4c5f6be438bb2c5fb5ff43925b20ab5272/evidence/2026-09-25-neutral-plugin-full-build-runtime.json)。
