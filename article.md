# rpi——受 Pi（a coding agent）启发而创建的 Rust 原生 Agent

大家好，这是 bigfish1913/pi-rust 项目在 Reddit 上的第一个帖子，也可以说是本项目的里程碑。本篇将全面介绍 pi-rust（rpi）的生态及技术实现。如果你对项目不了解，相信这篇帖子会对你有所帮助。

## 一、简介

rpi 是一个 Rust 原生的高性能编程 agent。维护者最早就是把 Pi 用 Rust 重写了一遍，摸着老前辈过河。随着项目发展，它长出了自己的插件系统和执行设施。实际上，它跟 TypeScript 那套已经没有代码上的关系。

和开源社区的其他 agent 实现相比，rpi 具有 3R 特性：

- Rust：使用高性能编程语言开发，甚至桌面端也跟进社区前沿，采用 GPUI 实现。

- Rich：rpi 使用应用二进制接口（ABI）实现插件系统，目前官网已发布 54 个包（其中 46 个扩展：官方 36 个、社区 10 个；另有技能 4 个、桌面插件 2 个、Agent Package 2 个），官方开发和社区贡献都有，开发氛围浓厚（官网实时接口 `/api/packages`，2026-12-20 查询；仓库 `catalog/packages.json` 是更严格的官方预编译目录，36 条）。

- Reusable：rpi 先是一套用 Rust 写的库（library-first），然后才在库上面搭了一个命令行程序。所以它有两种用法：一是你直接在终端里敲 `rpi`，把它当现成的 CLI agent 来用，或者通过扩展 rpi-web、原生桌面端 WorkrPi 获得 GUI 体验；二是把它当作一个零件，装进自己写的程序里，在自己的进程里运行 agent。当然，rpi 生态下也有现成的 MCP、A2A 插件，方便用户在自己的工作流中使用 rpi。

## 二、生态

### 官方七仓，社区若干

**官方**

简言之，主仓 pi-rust 提供模型调用、工具执行和会话等核心能力，其他仓库探索不同的实现形式和增量补充。

| 仓库 | 谁维护 | 角色 |
| --- | --- | --- |
| **bigfish1913/pi-rust**（429★，2026-12-20） | 官方 | 运行时本体，11 个 crate，单一版本号。rpi 命令、SDK、插件 ABI |
| **pi-rust/rpi-extension** | 官方 | 官方扩展源码仓，当前扩展目录（catalog）也在这里 |
| **pi-rust/rpi-package** | 官方 | Agent 集合包仓：每个 `packages/<name>/` 是一个独立发布的 Agent（含扩展、技能、常驻指令），如 rpi-help、rpi-devflow、blogs |
| **pi-rust/rpi-work**（WorkrPi，22★） | 官方 | 桌面 GUI（Rust + GPUI）和手机端（Flutter：Android / iOS） |
| **pi-rust/rpi-skills** | 官方 | 技能仓，按 rpi、rust、writing、blogs 分域发布 |
| **pi-rust/rpi-plugins** | 官方 | WorkrPi 桌面插件仓，如 review-workbench、定时任务 |
| **pi-rust/rpi-docs** | 官方 | 文档站（VitePress，中英双语）：扩展、Package、Skill、桌面插件等文档 |

**社区**

社区扩展不在官方 org 里。根据官方扩展仓的 README，扩展可以留在自己的 GitHub 仓库，catalog 收录不要求把源码搬进官方 workspace。此外，社区仓库要先通过官方审核才能被收录，以保障扩展的安全性和可靠性。下表列出部分社区扩展或 rpi 相关应用仓库，均由个人维护。

| 仓库 | 谁维护 | 角色 |
| --- | --- | --- |
| **DavidHinton-xcpc/WebrPi** | 社区个人 | Android WebView 壳，给 rpi-web 当手机 App（不是独立的原生聊天前端，只是便利远程遥控） |
| **sternelee/rpi-computer-use**、**rpi-swarm**、**rpi-webui** | 社区个人 | 桌面操作、并行 worker、独立 Web 工作区 |
| **dark-origin/jianjie-rpi-state**、**jianjie-rpi-notify** 等 | 社区个人 | 状态栏、群机器人通知；同账号另有 **jianjie-rpi-model-gateway** 做模型同步与代理 |
| **jixiuf/rpi-mesh**、**nsfoxer/rpi-opencode-extras**、**zyxisme/rpi-tavily** | 社区个人 | 多实例协同、opencode 请求头与套餐用量、Tavily 搜索 |
| **morler/rpi-anysearch**、**rpi-ihaveadhd**、**rpi-ponytail** | 社区个人 | 联网搜索、ADHD 友好输出规则、最小改动规则（提示词扩展） |
| **AleAndForCode/rpi-nix**、**Yourstandby/RPiForge** | 社区个人 | Nix 打包。Rust + Tauri 桌面外壳 |



### 六个入口，一个核心

可以说，六个入口共用一个核心：执行永远在 rpi 宿主上，外面这层壳只负责显示和交互。这与仓库的分工是一致的。

![六扇门，一个后台](img/shells.svg)

*同一个后台撑起所有入口。执行在节点上，壳只管显示和交互。*

**① 终端 TUI，`rpi`**（主入口）

终端交互界面。安装后，在终端中输入 `rpi` 即可唤起。

官方建议再装一个 `rpi install rpi-tui` 扩展。这是 rpi-extension 仓库发布的**独立终端前端扩展**，作为原生 RPC 前端运行，目前更新活跃；宿主自带、写在 rpi-cli 里的**内置原生 TUI** 已停止更新，之后会移除，但可用 `--native-tui` 临时指定启用。

![rpi-tui 欢迎页](img/rpi-interactive.png)

*rpi-tui 扩展的暗色欢迎页（v0.24.4，rpi 1.4.0）。*

**② 桌面 GUI，WorkrPi**

桌面界面用 GPUI（Zed 编辑器团队的框架）绘制项目树、对话和 Git 差异，支持 macOS、Windows 和 Linux。就算你觉得 rpi 还不够成熟、不能融入你的工作流，WorkrPi 也能通过 ACP 协议更换后端，支持 Claude、Codex、OpenCode 和 Pi。Android 和 iOS 手机、平板能跨网漫游，远程操控主机继续干活。

当前 WorkrPi 还处于内测阶段，的确还有不少小问题等待解决；但维护者目前的主要精力放在完善 rpi 的桌面端，而且还有不少社区伙伴参与调试，因此可以预见，不久之后 WorkrPi 会成为 GPUI 版图中的杰出产品。

![WorkrPi 手机端演示](img/workrpi-mobile-poster.png)

*WorkrPi 手机端演示封面：扫码绑定、手机确认、局域网互联与跨网漫游（网页中可播放动画；v0.1.71 官方界面演示）。*

![WorkrPi 桌面](img/rpi-work-desktop.png)

*WorkrPi 桌面：侧边栏、对话和 Git 差异（v0.1.71，深色主题）。*

**③ 浏览器，`rpi-web`**

这是一个浏览器工作区，用户可以按项目管理会话，查看回复、工具卡片、文件和 Diff。如前文所说，真正读写文件、执行命令、调用模型的是服务端的 rpi，浏览器只负责显示和交互，是一个轻量的前端。作为一个薄前端，它提供了必要的 GUI 体验。与原生 CLI 相比，会话仍使用同一个 `rpi --mode rpc` 子进程；额外开销主要是宿主里的 HTTP/SSE 服务和一个浏览器页面，没有独立的 Node 前端进程。但这是值得的。

除了 UI 界面的升级，Web 应用也更便于跨端协同。当前的 rpi-web 对手机做了专门适配（触屏键盘、可视视口高度、移动端布局、文件预览等），核心会话、工具卡片、文件与 Diff 都能在手机上使用。项目维护者也在手机端通过 WebrPi 使用 rpi-web，WebrPi 支持保存和切换多个远端 rpi-web 站点。

![rpi-web 浏览器工作区](img/rpi-web.png)

*rpi-web 浏览器工作区（最新前端）。*

![rpi-web 手机端](img/rpi-web-mobile-poster.png)

*rpi-web 手机端演示封面：展开工具记录与 Diff（网页中可播放动画；最新前端，780×1688）。*

**④ 远程模式，server / client**

服务端无头运行 agent，启动时打印一个 token，客户端本地不需要携带什么。考虑到 rpi 具有出色的性能表现和极低的内存占用，在面向边缘设备的 Agent 应用场景中，它或许是个好选择。

**⑤ MCP 服务器，反向调用**

rpi 也能反过来充当 MCP 服务器，让 Claude Desktop、Zed 这类客户端调用你本机的 agent。推荐的入口是随 Release 分发、可独立执行的 `rpi-mcp-bridge`（stdio 或 Streamable HTTP），扩展本身提供 `rpi --mcp`。MCP 服务器这一实现形式，体现了 rpi 这一小而美的运行时的可复用性。值得注意的是，介绍该方案的技术博客文章也曾被微信公众号「Rust语言中文社区」转发：[《把 rpi 变成 MCP 服务器：让别的 AI 客户端调用你本机的 Agent》](https://mp.weixin.qq.com/s/nGP9QGGxSteNH91-5IKQ7A)，原文在[作者博客](https://blog.bigfisharc.cn/blog/20261122-2130-ba-rpibian-cheng-mcpfu-wu-qi-rang-bie-de-aike-hu-duan-diao-yong-ni-ben-ji-de-agent/)。

![MCP 调用](img/mcp-call.svg)

*MCP 模式，别的 Agent 调到你本机的 agent。*

**⑥ 嵌入 SDK，library-first 的落点**

Agent 的循环本身就是个库，引入 `rpi-agent` 加 `rpi-ai` 两个 crate，就能在你自己的进程里运行 agent，不用再开子进程并解析它的标准输出。[[5]](https://raw.githubusercontent.com/bigfish1913/pi-rust/main/README.md)

![SDK 用法 demo](img/rpi-sdk-demo.gif)

*examples/minimal 同款 SDK demo。faux provider，离线运行，无需 API key。复用仓库 README 中的 `docs/images/rpi-sdk-demo.gif`。*

### 插件体系

rpi 的插件系统与 Pi 的类似，为 agent 提供现成的增量功能模块，比如子代理、todo、ask_user 等。插件和 rpi 之间靠一套固定的接口对接（详见下文）。插件除了挂载工具，还能挂载模型供应商、斜杠命令、事件钩子、Markdown 渲染器和要发现的资源。

当然，以上描述针对的是原生 TUI。近期维护者已将 TUI 独立出来做成扩展；同时，rpi-web 和 WorkrPi 不断完善，可用性大幅提升，因此部分插件的开发复杂度和维护成本上升。譬如 UI 设计，原先只需考虑一个平台（TUI），现在要考虑三个平台。后续我们会对扩展进行分类，标注其适配的场景（tui、rpi-web、desktop 或者都支持），便于用户选用和开发者贡献。

## 三、技术实现

### 一条链，明确上下游关系

整个项目拆成 11 个 crate（Rust 的包）。主链是 `rpi-telemetry → rpi-ai → rpi-agent → rpi-tools → rpi-harness`，依赖只能沿箭头方向引入；CONTRIBUTING 写明反向依赖会在评审时被拒绝。`rpi-runtime` 挂在 `rpi-ai` 下面，`rpi-durable` 和 `rpi-tui` 不依赖任何 rpi 自身的包，`rpi-plugin-sdk` 是叶子包（通常不依赖 rpi 运行时，只有可选的 `provider` feature 才会引入 `rpi-ai`），`rpi-extensions` 由 `rpi-plugin-sdk` 和 `rpi-ai` / `rpi-agent` 组成，`rpi-cli` 位于最上层，负责装配。11 个包共用一个版本号，当前为 1.4.0。[[5]](https://raw.githubusercontent.com/bigfish1913/pi-rust/main/README.md)

![crate 分层与依赖方向](img/crates.svg)

*crate 分层与依赖方向。主链单向往右，外围包各挂各的。*

### 崩溃之后，从检查点继续

会话以树形结构存储，写入 JSONL 文件。流式 assistant 帧会作为进度记录写入，durable writer 按最多 32 条或约 50 ms 聚合，并在绑定 assistant entry 前强制 flush。进程中途崩溃后，下次会从已经提交的帧继续运行，不用整轮重来。[[5]](https://raw.githubusercontent.com/bigfish1913/pi-rust/main/README.md)

### 插件接口，怎么应对版本迭代

插件是单独编译出来的动态库（`#[repr(C)]` 的 cdylib），接口是手写的 C ABI，panic 用 `catch_unwind` 拦截在边界内，并通过 `abi_version` 与 `struct_size` 进行版本协商。两端可以用不同版本的编译器构建，但宿主与 SDK 的 ABI 契约变更时，扩展仍需按文档重新构建。[[5]](https://raw.githubusercontent.com/bigfish1913/pi-rust/main/README.md)

### 离线测试，不靠运气

`faux` provider 是一个假模型，不联网，按事先写好的剧本给出回复。它是一等公民，和真实模型走同一套接口，在测试会话恢复、工具循环这些 agent 自身逻辑时，能避免因网络抖动而误报。真实的 HTTP provider 放在 feature flag 后面，测试套件未开启它时就不会联网。[[5]](https://raw.githubusercontent.com/bigfish1913/pi-rust/main/README.md)

### 性能，只看运行时开销

下面这组数字来自同一台机器、同一次测试，两边都是 v1.4.0。

测试条件：Linux x86_64，Intel i5-4210U，4 个逻辑核，Node 24.20.0；rpi 使用 GitHub Release 的 Linux 官方二进制，pi 使用本机 npm 安装的 `@earendil-works/pi-coding-agent@1.4.0`。两边都在离线模式下运行，每次使用全新的临时配置目录（分别设置 `RPI_OFFLINE` / `RPI_CODING_AGENT_DIR` 和 `PI_OFFLINE` / `PI_CODING_AGENT_DIR`，不读取真实的 `~/.rpi/agent` 和机器上的全局扩展），丢弃 2 次预热结果后，取 7 次的中位数；脚本是仓库里的 `scripts/bench-vs-pi.mjs`。

| 指标 | rpi 1.4.0（Rust） | pi 1.4.0（TypeScript，Node 24.20.0） | 差距 |
| --- | --- | --- | --- |
| `--version` 中位耗时 | **4.7 ms** | 390.9 ms | **82.7×** |
| 冷启动（spawn → `get_state` 应答） | **11.9 ms** | 490.7 ms | **41.3×** |
| 就绪常驻内存（RSS） | **27.0 MiB** | 110.6 MiB | **4.1×** |
| 安装体积 | 单文件 59.0 MiB（Linux 压缩包 23.7 MiB） | npm 目录 106.7 MiB + Node 120.6 MiB | **约 3.9×** |

冷启动的定义是：从 `spawn()` 之前开始计时，到子进程在 JSONL 命令通道上回答第一个 `get_state` 请求为止，包含进程创建、参数解析、配置、模型目录、工具注册等初始化工作，不包含进程退出以及任何模型或工具的工作。内存是 agent 就绪后另起一轮读取到的 RSS。

**注意**，官方 README 里还有一组 Windows 11 上的数字（`--version` 17.5 ms 对 169.5 ms、冷启动 17.7 ms 对 189.5 ms、就绪 RSS 12.0 MiB 对 91.5 MiB），系统和版本都不同，绝对值不要与上表直接比较，看倍数和量级即可；测量方法和原始每轮数据都在仓库的 `docs/performance/benchmark-vs-pi.md`。[[8]](https://raw.githubusercontent.com/bigfish1913/pi-rust/main/docs/performance/benchmark-vs-pi.md)

这样的性能表现与 rpi 的架构密不可分：

- **原生单二进制，启动基本就是进程创建。** rpi 用 Rust 编译成本机代码，发布物就是一个 `rpi` 可执行文件，不用拉起 Node/V8，也没有 `node_modules` 目录树需要解析。官方 Windows 基准里 `--version` 17.5 ms 和冷启动 17.7 ms 几乎相等，说明进程启动之后，初始化几乎不额外耗时；pi 的 `--version` 为 169.5 ms、冷启动为 189.5 ms，大头是 Node 启动，约 20 ms 才是它自己的 JS 初始化。

- **release 构建做了体积优化。** `Cargo.toml` 的 release profile 配置了 `lto = "thin"`、`codegen-units = 16`、`strip = "symbols"`，安装得到的就是这份优化过的二进制，用户机器上不需要 Rust 工具链。

- **库和命令行是同一套实现。** agent 循环、工具、Provider、会话都在 crate 里，`rpi` 命令只是装配好的外壳；内置工具在同一进程内执行，不用再 fork 子进程。

- **内存的节省来自不需要加载整棵 JS 依赖树。** 就绪时只加载所需模块；根据前面并发一节引用的官方 Host 基准，1000 个闲置 agent 放在一个 Host 进程里时总共占用 58.3–60.8 MiB。在持久化方面，流式帧由 durable writer 按最多 32 条或约 50 ms 聚合写入 JSONL，减少每帧一次文件追加的开销，同时保留已经提交的进度前缀。

**注意**，这张表只衡量运行时开销：启动、就绪内存和安装体积。模型推理延迟、工具循环吞吐、长会话内存增长和 TUI 帧成本都不在测量范围内，模型能力也不在比较范围内。想在自己的机器上复现，仓库 README 的 Install 和 Performance 两节有完整命令，核心命令是 `node scripts/bench-vs-pi.mjs --pi <path-to-pi> --runs 7 --warmup 2`。[[5]](https://raw.githubusercontent.com/bigfish1913/pi-rust/main/README.md)

### 并发，Host 把运行时摊薄

1000 个 Mini Agent 同时等待模型回复时，每个任务各开一个进程总共约占 3.89 GiB（原始采样 3,985.23 MiB）。换成 4 个 Host 加 1 个 Python 批量客户端的共享组后，只占 410.43 MiB，节省了 89.7%。[[2]](https://blog.bigfisharc.cn/blog/rpi-host-1000-agent/)

测试条件是 Mini 模式，每个任务使用独立的会话和连接。独立组的 1000 个进程需要创建 1000 套 Tokio 运行时，共享组的 4 个 Host 则各建一套，差距就来自这里。

同一类 Host 模式的另一组官方基准（v1.2.1，macOS arm64，两个整进程的 `phys_footprint` 中位数分别为 58.28 / 60.84 MiB）：1000 个闲置 agent 共占用 58.3 到 60.8 MiB。它衡量的是纯闲置状态，无扩展、无请求；上面的 410.43 MiB 是 1000 个任务在等待模型回复时的进程总和，两者不是同一项测试。[[9]](https://raw.githubusercontent.com/bigfish1913/pi-rust/main/docs/performance/host-memory.md)

![1000 agent 内存对比](img/memory-comparison-device.svg)

*1000 个 Agent 并发，独立进程与共享组的对比。复用博客[2]。*

## 四、社区贡献

### 贡献概览

自项目成立以来，我们始终积极回应社区的建议和贡献：

截至 2026-12-20 03:31 UTC，主仓创建于 2026-08-15，现有 429★、76 fork；公开 release 从 2026-10-25 的 v0.9.0 一路发到 v1.4.0（最新 v1.4.0，12-19 11:44 UTC）；GitHub 上累计 527 个已合并 PR 和 117 个 issue（其中 11 个 issue 仍开放）。

项目不是一个人撑起来的。GitHub 的贡献者接口（2026-12-20 03:31 UTC 查询）返回 24 条记录（其中一个是自动化 bot，共 23 位用户），合计 1523 次提交，维护者 bigfish1913 占 1224 次（80.4%），其余来自社区。按提交数排序，靠前的社区贡献者有 DavidHinton-xcpc（76）、yansigit（64）、zji996（32）、xiaozou-second（29）、robinwlive（18）、giovannirandykusuma（12）、HQZ1111（9）、gqf2008（6）、jnrobin139（5，直接推送未走 PR）等；此外，还有一些只提过一两个 PR 的朋友。

GitHub issues API 共返回 704 条 issue/PR（117 个 issue + 587 个 PR，2026-12-20 03:31 UTC 抓取）：117 个 issue 中关闭 106 个（90.6%，中位关闭时间 15.8 小时）；587 个 PR 中已合并 527 个（中位合并时间 1.7 小时，其中 482 个在 24 小时内合并）。

这些贡献分布在各个层面。xiaozou-second 主要修复安装脚本、Host socket 路径、扩展目录警告和 TUI 输出清理；giovannirandykusuma 做了 RPC 的 `requireActive` 语义、按模型开启 Responses reasoning summaries，以及 CLI/TUI 测试；zji996 负责 TUI 的排版、Markdown 标题和表格、help 与快捷键；yansigit 在 OAuth 刷新、凭据脱敏和插件 OAuth 取消方面提交了不少修复；robinwlive 为插件 SDK 添加了 `ReloadModels`、`StopRound` 等能力，还处理了 macOS 原生件的重签名；HQZ1111 做了 JSONL 行级存储和分页读取等存储层改进；gqf2008 修复了 Anthropic 工具 schema、工具结果相邻性和补全以及 provider 热切换等问题；DavidHinton-xcpc 则长期在 TUI 主题、欢迎页、窗口恢复和各种细节方面提交改动。这里只列了一部分，完整名单可以在 GitHub 的[贡献者页面](https://github.com/bigfish1913/pi-rust/graphs/contributors)和每个 release 的说明中看到。

其他仓库，尤其是扩展仓库和社区个人维护的仓库并没有一一列出；社区反馈以及提出 issue 的贡献者也没能逐位列出。在此，感谢所有参与贡献的开发者。

### 贡献规则

贡献规则都写在仓库的 [CONTRIBUTING.md](https://github.com/bigfish1913/pi-rust/blob/main/CONTRIBUTING.md) 里，几条重要的：

- **先有 issue，再有 PR。** 每个 PR 必须引用一个已有的 issue（例如 `Closes #123`），否则 CI 的 `Require linked issue` 检查会拦截；文档和错别字清理的 PR 也一样，维护者本人的 PR 和自动化 release PR 除外。

- **从 `main` 切分支，一次只做一件事。** 按 PR 模板填清楚改了哪些 crate、怎么验证。

- **本地跑过门禁再提。** 格式化用 `cargo fmt --all -- --check`；CI 在 Linux 和 Windows 上跑 `cargo check --workspace --all-targets --locked`，`cargo test --workspace --locked` 只在 Linux 跑；并开启 `-D warnings`（rustdoc 警告也会报错）；最低支持 Rust 1.88，CI 会用 1.88.0 额外检查。测试套件全离线，用 `faux` provider，不需要 API key，也不允许把依赖真实网络的测试塞进默认路径。

- **提交信息用 Conventional Commits。** 例如 `feat(cli): ...`、`fix(tui): ...`，中英文都行，祈使句，标题控制在 72 字符以内。

- **公共 API 和 ABI 守规矩。** 公共 API 在 minor 版本内只做增量，破坏性改动要升版本并写 CHANGELOG；新行为必须带测试，优先用内存执行环境和 `faux` provider。改 `rpi-plugin-sdk` 的插件 ABI 要在 PR 描述里写清版本协商方案；改 `rpi-harness` 的会话持久化要说明崩溃恢复行为。

- **版本由维护者发。** 普通 PR 不改版本号，发布走 Actions → CI 的 `prepare_release`。安全漏洞不要开公开 issue，按 `SECURITY.md` 的私密流程报告。

- **扩展不一定搬进官方仓。** 扩展可以留在自己的 GitHub 仓库，到官方扩展目录页面选择 Get listed 提交；社区仓库进入审核队列，自动通过和官方标记只留给官方仓库。想直接贡献官方扩展，就去 `pi-rust/rpi-extension`。

如果你在使用中发现了 bug，或者产生了好的 idea，欢迎提 issue 或在社群社区反馈。如果愿意，也欢迎提 PR。对每一份贡献，我们都以诚相待。

## 五、结尾

看完项目介绍，如果你愿意体验一下 rpi，以下是最快捷的上手指南：

装好 `rpi`（Linux / macOS，脚本自动识别平台、下载最新 Release 并校验 SHA-256）：

```bash
curl -fsSL https://raw.githubusercontent.com/bigfish1913/pi-rust/main/scripts/install.sh | sh
```

装完在项目目录里敲 `rpi` 就能进交互界面。想用官方推荐的终端前端，先运行 `rpi install rpi-tui`；第一次用把模型 key 放进环境变量（比如 `ANTHROPIC_API_KEY`），或者按 [README](https://github.com/bigfish1913/pi-rust#readme) 的说明在 `~/.rpi/agent/models.json` 配一个 OpenAI 兼容网关。Windows 的 PowerShell 一行命令、npm（`npm install -g @bigfishnpm/rpi`）、`cargo install rpi-cli`、Homebrew 和 Scoop 的装法都在 README 的 Install 一节。

最后，谢谢 Mario Zechner 和 Pi 的贡献者们打下的起点，也谢谢每一位给 rpi 提过 PR、报过 bug、写过文档、在群里回答问题、在 WorkrPi 内测中帮忙 debug 的朋友。是这些代码、issue 和讨论让一个 8 月才开的仓库走到今天。rpi 还年轻，还没有形成无法撼动的大 ego，插件 ABI、桌面端、文档和扩展生态都有大量可以做的事；不管你是想找一个轻量的编程 agent 自用，还是想用 Rust 写自己的 agent 或插件，都欢迎来仓库看看，点个 star，开一个 issue 或 PR，或者到 README 里的微信群、Telegram 群里打个招呼。期待在社区里见到你。
