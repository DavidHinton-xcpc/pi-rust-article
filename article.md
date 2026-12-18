# rpi，Pi 的 Rust 重写版

r/rPiAgent 首帖。点虚线句子看原文出处，点蓝色编号也看原文出处。

事实与仓库状态截至 2026-12-18；性能数字均附各自版本，跨版本不作直接比较。

先说清楚 rpi 是个什么东西。它是一个 AI 编程助手，跑在你自己电脑上，你在终端里跟它说话，它来动你的项目。[[1]](https://blog.bigfisharc.cn/blog/20261122-1600-rang-rpi-agentbang-ni-bian-ji-excel-rpi-officede-ben-di-qiao-shi-zen-me-gong-zuo-de/)和别的同类比，它不一样的地方在于干活的方式。别人交付的是一个命令行工具，rpi 先是一套 Rust 写的库，然后才在库上面搭了一个命令行程序。[[5]](https://raw.githubusercontent.com/bigfish1913/pi-rust/main/README.md)所以它有两种用法。一是你直接在终端里敲 `rpi`，把它当现成的助手用。二是你把它当一个零件，装进自己写的程序里，在自己的进程里跑一个 agent。

它也不止终端一种长相。浏览器里打开是 rpi-web 工作区，桌面上有 WorkrPi，手机上也能连回你电脑上的那一份会话。换的是外壳，干活的内核始终是同一个，项目文件、命令和模型调用都在你自己的机器上。

名字里的 Pi，是 Mario Zechner 用 TypeScript 写的一套开源编码助手。pi-rust 最早就是把 Pi 用 Rust 重写一遍，照着原样一行一行来。写着写着，它长出了自己的插件系统和执行设施，跟 TypeScript 那套已经没有代码上的关系，只在 README 和 NOTICE 里留着致谢和声明。[[5]](https://raw.githubusercontent.com/bigfish1913/pi-rust/main/README.md)

## 一，生态

### 官方六仓，社区若干

official org 下另有 2026-12-18 刚创建的空仓 `pi-rust/rpi-docs`，尚无内容；下表为有实际内容的六个官方仓。

**官方**

| 仓库 | 谁维护 | 角色 |
| --- | --- | --- |
| **bigfish1913/pi-rust**（426★，2026-12-18） | 作者本人 | 运行时本体，11 个 crate，单一版本号。rpi 命令、SDK、插件 ABI |
| **pi-rust/rpi-extension** | 官方 | 官方扩展源码仓，当前扩展目录（catalog）也在这里 |
| **pi-rust/rpi-package** | 官方 | Agent 集合包仓：每个 `packages/<name>/` 是一个独立发布的 Agent（含扩展、技能、常驻指令），如 rpi-help、rpi-devflow、blogs |
| **pi-rust/rpi-work**（WorkrPi，22★） | 官方 | 桌面 GUI（Rust + GPUI）和手机端（Flutter：Android / iOS） |
| **pi-rust/rpi-skills** | 官方 | 技能仓，按 rpi、rust、writing、blogs 分域发布 |
| **pi-rust/rpi-plugins** | 官方 | WorkrPi 桌面插件仓，如 review-workbench、定时任务 |

**社区（个人仓库，不在官方 org）**

| 仓库 | 谁维护 | 角色 |
| --- | --- | --- |
| **DavidHinton-xcpc/WebrPi** | 社区个人 | Android WebView 壳，给 rpi-web 当手机 App（不是独立的原生聊天前端） |
| **sternelee/rpi-computer-use**、**rpi-swarm**、**rpi-webui** | 社区个人 | 桌面操作、并行 worker、独立 Web 工作区 |
| **dark-origin/jianjie-rpi-state**、**jianjie-rpi-notify** 等 | 社区个人 | 状态栏、群机器人通知；同账号另有 **jianjie-rpi-model-gateway** 做模型同步与代理 |
| **jixiuf/rpi-mesh**、**nsfoxer/rpi-opencode-extras**、**zyxisme/rpi-tavily** | 社区个人 | 多实例协同、opencode 请求头与套餐用量、Tavily 搜索 |
| **morler/rpi-anysearch**、**rpi-ihaveadhd**、**rpi-ponytail** | 社区个人 | 联网搜索、ADHD 友好输出规则、最小改动规则（提示词扩展） |
| **AleAndForCode/rpi-nix**、**Yourstandby/RPiForge** | 社区个人 | Nix 打包。Rust + Tauri 桌面外壳 |

![官方仓分工](img/four-repos.svg)

*官方仓分工。主仓提供核心，其余各管一层，社区仓不在这张图里。*

分工一句话就能说完：pi-rust 出模型调用、工具执行和会话这些本事，这是 2026-11-01 那篇博客的说法。那时扩展收在 rpi-package，现在扩展目录已迁到 rpi-extension，旧地址还认。[[4]](https://blog.bigfisharc.cn/blog/20261101-1308-ba-rustxie-de-aibian-cheng-zhu-shou-fang-jin-liu-lan-qi-rpi-webjie-shao-yu-shang-shou/)rpi-package 现在承担新职责，改成 Agent 集合包仓，每个 `packages/<name>/` 是一个独立发布的 Agent，宿主从包读取扩展、技能和常驻指令。

社区扩展也不在官方 org 里。官方扩展仓的 README 写得很明白，扩展可以留在自己的 GitHub 仓库。catalog 收录不要求把源码搬进官方 workspace。同一份 README 还写着，社区仓库要先过审核队列，自动通过和官方标记只留给官方仓。[[10]](https://raw.githubusercontent.com/pi-rust/rpi-extension/main/README.md)所以上表分两截，官方账号下的仓和自己维护的仓分开列。装社区扩展同样一条命令，加 `--github` 指到对方仓库，例如 `rpi install rpi-mesh --github jixiuf/rpi-mesh`。

### 六个入口，一个核心

六扇门共用一个发动机：执行永远在节点上，外面这层壳只管显示和交互。[[1]](https://blog.bigfisharc.cn/blog/20261122-1600-rang-rpi-agentbang-ni-bian-ji-excel-rpi-officede-ben-di-qiao-shi-zen-me-gong-zuo-de/)

**① 终端 TUI，`rpi`**（主入口）
交互界面、一次性问答、给程序读的 JSON 事件流，都在同一个命令里。官方建议再装一个 `rpi install rpi-tui` 扩展：它是 rpi-extension 仓发布的**独立终端前端扩展**，通过原生 RPC 前端运行；宿主自带、写在 rpi-cli 里的**内置原生 TUI** 已停止更新，往后会删掉，也可用 `--native-tui` 临时指定。[[5]](https://raw.githubusercontent.com/bigfish1913/pi-rust/main/README.md)

![rpi 交互 TUI](img/rpi-interactive.png)

*rpi 交互 TUI。复用仓库 README，`docs/images/rpi-interactive.png`。*

**② 桌面 GUI，WorkrPi**
桌面界面用 GPUI（Zed 编辑器团队的框架）画出项目树、对话和 Git 差异，macOS、Windows、Linux 都能跑。[[6]](https://blog.bigfisharc.cn/blog/workrpi-desktop-intro/)它还能经 ACP 协议换后端，Claude、Codex、OpenCode、Pi 都行，取决于你机器上装了什么。[[6]](https://blog.bigfisharc.cn/blog/workrpi-desktop-intro/)Android 手机和平板还能跨网漫游，连回家里那台电脑接着干活。[[6]](https://blog.bigfisharc.cn/blog/workrpi-desktop-intro/)博客介绍的 v0.1.58 里跨网绑定仅支持 Android，iOS 只提供局域网连接且当时无公开安装包；rpi-work 最新已到 v0.1.67。

![手机跨网漫游](img/phone-517715a7d3.png)

*手机经「工作协同」漫游连回电脑。复用博客[6]。*

![WorkrPi 桌面](img/rpi-work-desktop.png)

*WorkrPi 桌面，对话和 Git 差异并排。复用仓库 README，`docs/images/rpi-work-desktop.png`。*

**③ 浏览器，`rpi-web`**
一个浏览器工作区。按项目管会话，看回复、工具卡片、文件和 Diff。[[4]](https://blog.bigfisharc.cn/blog/20261101-1308-ba-rustxie-de-aibian-cheng-zhu-shou-fang-jin-liu-lan-qi-rpi-webjie-shao-yu-shang-shou/)真正读写文件、执行命令、调用模型的是服务端的 rpi，浏览器只负责显示和交互。[[4]](https://blog.bigfisharc.cn/blog/20261101-1308-ba-rustxie-de-aibian-cheng-zhu-shou-fang-jin-liu-lan-qi-rpi-webjie-shao-yu-shang-shou/)

![rpi-web 浏览器工作区](img/rpi-web.png)

*rpi-web 浏览器工作区。复用仓库 README，`docs/images/rpi-web.png`。*

![六扇门，一个后台](img/shells.svg)

*同一个后台撑起所有入口。执行在节点上，壳只管显示和交互。*

**④ 远程模式，server / client**
服务端无头跑 agent，启动时打印一个 token，客户端本地什么都不带。机器在机房，键盘在你手上。[[5]](https://raw.githubusercontent.com/bigfish1913/pi-rust/main/README.md)

**⑤ MCP 服务器，反向调用**
rpi 也能反过来当 MCP 服务器，让 Claude Desktop、Zed 这类客户端调你本机的 agent。[[7]](https://blog.bigfisharc.cn/blog/20261122-2130-ba-rpibian-cheng-mcpfu-wu-qi-rang-bie-de-aike-hu-duan-diao-yong-ni-ben-ji-de-agent/)博客发出来的时候（2026-11-22）它还只有源码，没有 Release。现在发布了，v0.1.11，2026-12-13 上线，`rpi install rpi-mcp-server --github pi-rust/rpi-extension` 已经能装。推荐的入口是随 Release 分发、独立可执行的 `rpi-mcp-bridge`（stdio 或 Streamable HTTP），扩展本身提供 `rpi --mcp`。

![MCP 调用](img/mcp-call.png)

*MCP 模式，别的 Agent 调到你本机的 agent。复用博客[7]。*

**⑥ 嵌入 SDK，library-first 的落点**
agent 的循环本身就是个库，引 `rpi-agent` 加 `rpi-ai` 两个 crate，就能在你自己进程里跑 agent，事件怎么处理、结果怎么输出都归你，不用去开子进程再解析它的标准输出。[[5]](https://raw.githubusercontent.com/bigfish1913/pi-rust/main/README.md)

![SDK 用法 demo](img/rpi-sdk-demo.gif)

*examples/minimal 同款 SDK demo。faux provider，离线，无 API key。复用仓库 README，`docs/images/rpi-sdk-demo.gif`。*

### 插件体系，换版本不断链

插件就是别人写好的功能模块，比如一套 Excel 工具、一个网页搜索工具，一条命令装进 rpi。它和 rpi 之间靠一份固定的接口对接，这份接口在官方文档里叫 ABI。你可以把它想成插头和插座，两边每一格都事先约好。[[5]](https://raw.githubusercontent.com/bigfish1913/pi-rust/main/README.md)ABI 版本（当前 v4）与 `struct_size` 在加载时协商：新增能力通常追加在 vtable 尾部，按可选槽位降级；但 SDK 契约一旦变更，扩展仍需按文档重建。

`rpi install rpi-todo`，一条命令装插件。宿主按顺序加载项目里的 `.rpi/extensions`、全局的 `~/.rpi/agent/extensions`、再加 `--extensions-dir` 指定的目录。插件除了挂工具，还能挂模型供应商、斜杠命令、事件钩子、Markdown 渲染器和要发现的资源。

## 二，逻辑

### 一条链，走到底

整个项目拆成 11 个 crate（Rust 的包）。主链是 `rpi-telemetry → rpi-ai → rpi-agent → rpi-tools → rpi-harness`，依赖只能顺着箭头走；CONTRIBUTING 写明反向依赖会在评审时被拒绝。`rpi-runtime` 挂在 `rpi-ai` 下面，`rpi-durable` 和 `rpi-tui` 不依赖任何 rpi 自己的包，`rpi-plugin-sdk` 是叶子包（通常不依赖 rpi 运行时，只有可选 `provider` feature 才拉 `rpi-ai`），`rpi-extensions` 由 `rpi-plugin-sdk` 加 `rpi-ai` / `rpi-agent` 组成，`rpi-cli` 在最上面做装配。11 个包共用一个版本号，当前为 1.3.0。[[5]](https://raw.githubusercontent.com/bigfish1913/pi-rust/main/README.md)

![crate 分层与依赖方向](img/crates.svg)

*crate 分层与依赖方向。主链单向往右，外围包各挂各的。*

### 崩溃之后，从检查点继续

会话存成一棵树，写进 JSONL 文件，流式 assistant 帧会作为进度记录写入，durable writer 按最多 32 条或约 50 ms 聚合，并在绑定 assistant entry 前强制 flush。进程中途崩了，下次从已经提交的帧接着跑，不用整轮重来。它不保证外部操作只生效一次，跑过的命令、改过的文件不会自动回滚，所以工具本身要能扛住重复执行。这是留检查点，不是记性。[[5]](https://raw.githubusercontent.com/bigfish1913/pi-rust/main/README.md)

### 插件接口，怎么扛住升级

插件是单独编译出来的动态库（`#[repr(C)]` 的 cdylib），接口是手写的 C ABI，panic 用 `catch_unwind` 拦在边界内，还带 `abi_version` 与 `struct_size` 版本协商。两端可以由不同编译器版本构建，但宿主与 SDK 的 ABI 契约变更时，扩展仍需按文档重建。[[5]](https://raw.githubusercontent.com/bigfish1913/pi-rust/main/README.md)

### 离线测试，不靠运气

`faux` provider 是一个假模型，不联网，按事先写好的剧本吐回复。它和真实模型走同一套接口，是一等公民，测会话恢复、工具循环这些 agent 自己的逻辑时不会真花钱，也不会因为网络抖动误报。真实的 HTTP provider 藏在 feature flag 后面，测试套件没开就不会偷偷联网。[[5]](https://raw.githubusercontent.com/bigfish1913/pi-rust/main/README.md)

### 性能，只看运行时开销

| 指标 | rpi | Pi TS（对照） |
| --- | --- | --- |
| 启动（--version 中位） | **11.1 ms** | 151.2 ms |
| 安装体积 | **14.35 MiB** | 384.9 MiB + Node 91.2 MiB |
| 就绪常驻内存 | **12.0 MiB** | 91.5 MiB |
| 闲置会话驻留 | **1.1–1.7 MB** | — |

这张表混了两个来源，版本也不同：启动、安装体积来自博客[3]（2026-11-08 自测，文中写的是 v0.21.1 的 Windows 发布包 14.35 MiB，对照 Pi 为 384.9 MiB 包 + 91.2 MiB Node）；就绪常驻内存 12.0 MiB 对 91.5 MiB 来自官方基准[8]（rpi 0.3.6 / pi 0.87.1，2026-09-30）；闲置会话驻留 1.1–1.7 MB 也来自博客[3] 的 Windows 进程快照。它们不是同一版本、同一测法，只看量级。

同一台机器还跑了另外 4 个 agent 作对照，claude 17.2 ms / 231 MB，codex 33.8 ms / 284 MiB，opencode 867 ms / 172 MiB，再加上 Pi 151.2 ms。最慢和最快差 78 倍，差的是构造，不是调优（均为博客[3] 当次自测，非长期榜单）。

官方基准[8]量到的是，冷启动 rpi 17.7 ms 对 Pi 189.5 ms，就绪内存 12.0 MiB 对 91.5 MiB，安装体积 21.8 MiB。跟博客[3]的 11.1 ms、14.35 MiB 不是一个数，版本和测法都不同，别混着比。

比的是运行时开销。模型能力不在比较范围。

### 并发，Host 把运行时摊薄

1000 个 Mini Agent 同时等模型回复，各开一个进程约占 3.89 GiB（原始采样 3,985.23 MiB）。换成 4 个 Host 加 1 个 Python 批量客户端的共享组，只占 410.43 MiB，省了 89.7%。[[2]](https://blog.bigfisharc.cn/blog/rpi-host-1000-agent/)

条件是 Mini 模式，每条任务独立会话、独立连接。独立组的 1000 个进程要建 1000 套 Tokio 运行时，共享组 4 个 Host 各建一套，差距就来自这里。

同一类 Host 模式的另一组官方基准（v1.2.1，macOS arm64，两个整进程 `phys_footprint` 中位数 58.28 / 60.84 MiB）：1000 个闲置 agent 共 58.3 到 60.8 MiB。它量的是纯闲置、无扩展无请求；上面的 410.43 MiB 是 1000 个任务在等待模型回复时的进程总和，两者不是同一测试。[[9]](https://raw.githubusercontent.com/bigfish1913/pi-rust/main/docs/performance/host-memory.md)

![1000 agent 内存对比](img/memory-comparison-device.png)

*1000 个 Agent 并发，独立进程对共享组。复用博客[2]。*

## 上手

预编译安装脚本的写法见主仓 README 的 Install 一节（`install.sh` 会校验 SHA-256，也支持 `--version` / `--cdn` / `--dry-run`），也可以 `cargo install rpi-cli`；此外还有 npm（`@bigfishnpm/rpi`）、Homebrew tap、Scoop bucket 和 Windows PowerShell 脚本。[[5]](https://raw.githubusercontent.com/bigfish1913/pi-rust/main/README.md)[[3]](https://blog.bigfisharc.cn/blog/rpi-small-agent-20261108/)

模型和网关配在 `~/.rpi/agent/models.json`，Windows 是 `%USERPROFILE%\.rpi\agent\models.json`，用 `--model <provider>/<model>` 选供应商。[[5]](https://raw.githubusercontent.com/bigfish1913/pi-rust/main/README.md)

安全边界也交代一句。rpi-web 工作区不是多租户平台，也不是工具执行的安全沙箱；访问保护当前是单一共享密码，访客共享服务端的项目与会话；默认只监听 127.0.0.1，公网部署需要自行配置 HTTPS 反向代理、允许的 Host 与访问密码。MCP 桥（Streamable HTTP 模式）默认也绑定 loopback，非 loopback 绑定必须带 --token，每个请求携带 Authorization: Bearer，并校验 Origin/Host 白名单；它没有内建 TLS，也没有 OAuth，公网必须放在可信反向代理后。远程模式 --server 的 TCP 传输同样没有 TLS 内建，需要靠私网或外部隧道。[[4]](https://blog.bigfisharc.cn/blog/20261101-1308-ba-rustxie-de-aibian-cheng-zhu-shou-fang-jin-liu-lan-qi-rpi-webjie-shao-yu-shang-shou/)[[7]](https://blog.bigfisharc.cn/blog/20261122-2130-ba-rpibian-cheng-mcpfu-wu-qi-rang-bie-de-aike-hu-duan-diao-yong-ni-ben-ji-de-agent/)

代码在仓库。想讨论，直接开帖。

## 来源清单

1. **rpi 能做什么？从帮你改一张 Excel 开始**（2026-11-23）  
   https://blog.bigfisharc.cn/blog/20261122-1600-rang-rpi-agentbang-ni-bian-ji-excel-rpi-officede-ben-di-qiao-shi-zen-me-gong-zuo-de/ — [[1]](https://blog.bigfisharc.cn/blog/20261122-1600-rang-rpi-agentbang-ni-bian-ji-excel-rpi-officede-ben-di-qiao-shi-zen-me-gong-zuo-de/)  
   > rpi 是一个跑在本机的 AI 编程助手
2. **1000 个 Agent 并发，rpi 只用了 410.43 MiB 内存**（2026-11-28）  
   https://blog.bigfisharc.cn/blog/rpi-host-1000-agent/ — [[2]](https://blog.bigfisharc.cn/blog/rpi-host-1000-agent/)  
   > pi-rust 是用 Rust 实现的 Pi 编码助手
3. **11 毫秒启动、14 MiB 安装包**（2026-11-08）  
   https://blog.bigfisharc.cn/blog/rpi-small-agent-20261108/ — [[3]](https://blog.bigfisharc.cn/blog/rpi-small-agent-20261108/)  
   > 11 毫秒启动、14 MiB 安装包
4. **把 Rust 写的 AI 编程助手放进浏览器**（2026-11-01）  
   https://blog.bigfisharc.cn/blog/20261101-1308-ba-rustxie-de-aibian-cheng-zhu-shou-fang-jin-liu-lan-qi-rpi-webjie-shao-yu-shang-shou/ — [[4]](https://blog.bigfisharc.cn/blog/20261101-1308-ba-rustxie-de-aibian-cheng-zhu-shou-fang-jin-liu-lan-qi-rpi-webjie-shao-yu-shang-shou/)  
   > pi-rust 是 Rust 实现的 Agent 项目
5. **README**  
   https://github.com/bigfish1913/pi-rust — [[5]](https://raw.githubusercontent.com/bigfish1913/pi-rust/main/README.md)  
   > rpi is a library-first coding-agent runtime written in Rust
6. **Rust 版本的 rpi 桌面端来了**（2026-12-13）  
   https://blog.bigfisharc.cn/blog/workrpi-desktop-intro/ — [[6]](https://blog.bigfisharc.cn/blog/workrpi-desktop-intro/)  
   > WorkrPi 通过 ACP（Agent Client Protocol）接入 Claude、Codex、OpenCode 和 Pi
7. **把 rpi 变成 MCP 服务器**（2026-11-22）  
   https://blog.bigfisharc.cn/blog/20261122-2130-ba-rpibian-cheng-mcpfu-wu-qi-rang-bie-de-aike-hu-duan-diao-yong-ni-ben-ji-de-agent/ — [[7]](https://blog.bigfisharc.cn/blog/20261122-2130-ba-rpibian-cheng-mcpfu-wu-qi-rang-bie-de-aike-hu-duan-diao-yong-ni-ben-ji-de-agent/)  
   > 它把 rpi 发布成一个 MCP 服务器：客户端说 MCP，桥把它翻译成 rpi 的原生 RPC，子进程去跑 agent，工具仍然在本机工作区里执行。
8. **官方性能基准方法论（vs Pi）**  
   https://github.com/bigfish1913/pi-rust/blob/main/docs/performance/benchmark-vs-pi.md — [[8]](https://raw.githubusercontent.com/bigfish1913/pi-rust/main/docs/performance/benchmark-vs-pi.md)  
   > Environment: Windows 11 (build 26200) / x86_64, rustc 1.97.1 `--release`, Node v25.9.0.
9. **Host 内存官方基准**  
   https://github.com/bigfish1913/pi-rust/blob/main/docs/performance/host-memory.md — [[9]](https://raw.githubusercontent.com/bigfish1913/pi-rust/main/docs/performance/host-memory.md)  
   > In each run, `rpi host status` reported **1,000 registered, 1,000 resident and 1,000 owners**. Each agent had its own empty JSONL session. All shared one workspace. No extensions, tools or model requests were involved.
10. **rpi-extension README（官方扩展仓与收录规则）**  
   https://github.com/pi-rust/rpi-extension — [[10]](https://raw.githubusercontent.com/pi-rust/rpi-extension/main/README.md)  
   > Extensions can stay in your own GitHub repository; catalog submission does not require moving their source into this workspace.
   > Community repositories enter a review queue; automatic approval and the official badge are reserved for the official repositories.
