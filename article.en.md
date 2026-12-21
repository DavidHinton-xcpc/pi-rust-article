# rpi — a native Rust agent inspired by Pi (a coding agent)

Hello everyone. This is the first post about the `bigfish1913/pi-rust` project on Reddit, and it is also a milestone for the project. This post introduces the ecosystem and technical implementation of pi-rust (rpi) in full. If you are not yet familiar with the project, I hope this post will help.

## 1. Introduction

rpi is a high-performance, native Rust coding agent. The maintainer initially rewrote Pi in Rust, following the path blazed by this predecessor. As the project grew, it developed its own plugin system and execution facilities. In fact, it no longer shares any code with the TypeScript implementation.

Compared with other agent implementations in the open-source community, rpi has three characteristics — the 3Rs:

- **Rust**: built with a high-performance programming language; even the desktop client follows the community frontier and uses GPUI.

- **Rich**: rpi implements its plugin system through an application binary interface (ABI). The official website currently lists 54 packages (including 46 extensions: 36 official and 10 community; plus 4 skills, 2 desktop plugins, and 2 Agent Packages). Both official development and community contributions are active (queried from the official live API `/api/packages` on 2026-12-20; the repository's `catalog/packages.json` is a stricter official prebuilt catalog with 36 entries).

![rpi extension catalog webpage (English)](img/packages-en.png)

*Official extension catalog page (English, captured 2026-12-21; shows 54 published packages).*

- **Reusable**: rpi is first a set of Rust libraries (library-first), and the command-line program is built on top of them. It has two ways to use it: you can type `rpi` in a terminal and use it as a ready-made CLI agent, or get a GUI through the rpi-web extension and the native desktop client WorkrPi; or you can treat it as a component, install it in your own program, and run the agent in your own process. The rpi ecosystem also provides ready-made MCP and A2A plugins for using rpi in your own workflows.

## 2. Ecosystem

### Seven official repositories, plus community projects

**Official**

In short, the main repository pi-rust provides core capabilities such as model calls, tool execution, and sessions, while the other repositories explore different implementation forms and incremental additions.

| Repository | Maintained by | Role |
| --- | --- | --- |
| **bigfish1913/pi-rust** (429 stars, 2026-12-20) | Official | The runtime itself, 11 crates under a single version number. The `rpi` command, SDK, plugin ABI |
| **pi-rust/rpi-extension** | Official | Source repository for official extensions; the current extension catalog is also here |
| **pi-rust/rpi-package** | Official | Agent package repository: each `packages/<name>/` is an independently released Agent (with extensions, skills, and persistent instructions), such as rpi-help, rpi-devflow, blogs |
| **pi-rust/rpi-work** (WorkrPi, 22 stars) | Official | Desktop GUI (Rust + GPUI) and mobile clients (Flutter: Android / iOS) |
| **pi-rust/rpi-skills** | Official | Skills repository, published by domain: rpi, rust, writing, blogs |
| **pi-rust/rpi-plugins** | Official | WorkrPi desktop plugin repository, such as review-workbench and scheduled tasks |
| **pi-rust/rpi-docs** | Official | Documentation site (VitePress, Chinese and English): extensions, Packages, Skills, desktop plugins, and more |

**Community**

Community extensions are not in the official organization. According to the README of the official extension repository, an extension can stay in its own GitHub repository; catalog inclusion does not require moving the source code into the official workspace. In addition, community repositories must pass official review before being listed, to ensure the security and reliability of extensions. The following table lists some community extensions or rpi-related application repositories, all individually maintained.

| Repository | Maintained by | Role |
| --- | --- | --- |
| **DavidHinton-xcpc/WebrPi** | Individual in the community | Android WebView shell, acting as a mobile app for rpi-web (not an independent native chat frontend; just a convenient remote control) |
| **sternelee/rpi-computer-use**, **rpi-swarm**, **rpi-webui** | Individual in the community | Desktop operation, parallel workers, independent Web workspace |
| **dark-origin/jianjie-rpi-state**, **jianjie-rpi-notify**, etc. | Individual in the community | Status bar and group-bot notifications; the same account also has **jianjie-rpi-model-gateway** for model synchronization and proxying |
| **jixiuf/rpi-mesh**, **nsfoxer/rpi-opencode-extras**, **zyxisme/rpi-tavily** | Individual in the community | Multi-instance coordination, opencode request headers and plan usage, Tavily search |
| **morler/rpi-anysearch**, **rpi-ihaveadhd**, **rpi-ponytail** | Individual in the community | Web search, ADHD-friendly output rules, minimal-change rules (prompt extensions) |
| **AleAndForCode/rpi-nix**, **Yourstandby/RPiForge** | Individual in the community | Nix packaging; Rust + Tauri desktop shell |



### Six entry points, one core

The six entry points share one core: execution always happens on the rpi host, while the outer shell is only responsible for display and interaction. This matches the division of labor in the repositories.

![Six doors, one backend](img/en-shells.svg)

*The same backend powers every entry point. Execution happens on the node; the shell only handles display and interaction.*

**① Terminal TUI, `rpi`** (main entry point)

The terminal interaction interface. After installation, type `rpi` in a terminal to launch it.

The official recommendation is to install an additional `rpi install rpi-tui` extension. This is an **independent terminal frontend extension** released from the rpi-extension repository and runs as a native RPC frontend; it is actively maintained. The **built-in native TUI** shipped with the host and written inside rpi-cli has stopped receiving updates and will be removed later, but can still be temporarily enabled with `--native-tui`.

![rpi-tui welcome page](img/rpi-interactive.png)

*Dark welcome page of the rpi-tui extension (v0.24.4, rpi 1.4.0).*

**② Desktop GUI, WorkrPi**

The desktop interface uses GPUI (the framework from the Zed editor team) to draw the project tree, conversations, and Git diffs, and supports macOS, Windows, and Linux. Even if you feel that rpi is not mature enough to fit into your workflow, WorkrPi can switch backends via the ACP protocol, supporting Claude, Codex, OpenCode, and Pi. Android and iOS phones and tablets can roam across networks and remotely control the host to keep working.

WorkrPi is still in beta and does have a number of small issues waiting to be resolved; however, the maintainers are currently focusing mainly on improving rpi's desktop client, and many community partners are helping with debugging. It is therefore reasonable to expect that WorkrPi will become an outstanding product in the GPUI landscape before long.

![WorkrPi mobile demo](img/workrpi-mobile-poster.png)

*WorkrPi on mobile demo poster: scan-to-pair, phone confirmation, LAN interconnection, and cross-network roaming (playable animation on the web page; official interface demo, v0.1.71).*

![WorkrPi desktop](img/en-rpi-work-desktop.png)

*WorkrPi desktop: sidebar, conversation, and Git diff (v0.1.71, dark theme).*

**③ Browser, `rpi-web`**

This is a browser workspace where users can manage sessions by project and view replies, tool cards, files, and diffs. As mentioned earlier, the rpi service on the server is what actually reads and writes files, executes commands, and calls models; the browser only handles display and interaction and is a lightweight frontend. As a thin frontend, it provides the necessary GUI experience. Compared with the native CLI, sessions still use the same `rpi --mode rpc` subprocess; the additional overhead is mainly the HTTP/SSE service in the host and a browser page, with no separate Node frontend process. But it is worth it.

In addition to UI improvements, the web app also makes cross-device collaboration more convenient. The current rpi-web has special mobile adaptations (touch keyboard, visual viewport height, mobile layout, file previews, etc.); core sessions, tool cards, files, and diffs are all usable on a phone. The project maintainer also uses rpi-web on mobile through WebrPi, and WebrPi supports saving and switching between multiple remote rpi-web sites.

![rpi-web browser workspace](img/en-rpi-web.png)

*rpi-web browser workspace (latest frontend).*

![rpi-web on mobile](img/rpi-web-mobile-poster.png)

*rpi-web on mobile demo poster: expanding tool records and a diff (playable animation on the web page; latest frontend, 780×1688).*

**④ Remote mode, server / client**

The server runs the agent headlessly, prints a token at startup, and the local client does not need to carry anything. Considering rpi's excellent performance and very low memory footprint, it may be a good choice for agent applications targeting edge devices.

**⑤ MCP server, reverse invocation**

rpi can also act as an MCP server in reverse, allowing clients such as Claude Desktop and Zed to call your local agent. The recommended entry point is the standalone `rpi-mcp-bridge` shipped with releases (stdio or Streamable HTTP), while the extension itself provides `rpi --mcp`. The MCP server implementation demonstrates the reusability of rpi as a small and beautiful runtime. Notably, the technical blog post introducing this approach was also reposted by the WeChat official account “Rust 语言中文社区”: [“Turn rpi into an MCP server: let other AI clients call your local Agent”](https://mp.weixin.qq.com/s/nGP9QGGxSteNH91-5IKQ7A); the original is on [the author’s blog](https://blog.bigfisharc.cn/blog/20261122-2130-ba-rpibian-cheng-mcpfu-wu-qi-rang-bie-de-aike-hu-duan-diao-yong-ni-ben-ji-de-agent/).

![MCP invocation](img/en-mcp-call.svg)

*MCP mode: another Agent calls your local agent.*

**⑥ Embedded SDK, the landing point of library-first**

The agent loop itself is a library. By adding the two crates `rpi-agent` and `rpi-ai`, you can run an agent in your own process, without spawning a subprocess and parsing its stdout.

![SDK usage demo](img/rpi-sdk-demo.gif)

*SDK demo like `examples/minimal`. Faux provider, runs offline, no API key needed. Reused from the repository README's `docs/images/rpi-sdk-demo.gif`.*

There is also an [rpi UI demo site](https://davidhinton-xcpc.github.io/rpi-ui-demo/) that you can try directly in a browser. It demonstrates rpi's TUI, Web, and desktop UIs, recreating part of the interaction and reading experience. To be candid, this demo is fairly rough; the actual products are more mature.

![rpi UI demo homepage (English)](img/ui-demo-home-en.png)

*rpi UI demo homepage (English, dark UI, captured 2026-12-21).*

### Plugin system

rpi's plugin system is similar to Pi's, providing ready-made incremental feature modules for agents, such as subagents, todo, ask_user, and more. Plugins and rpi interface through a fixed set of APIs (see below). In addition to mounting tools, plugins can mount model providers, slash commands, event hooks, Markdown renderers, and resources to discover.

Of course, the description above applies to the native TUI. Recently the maintainer split the TUI into an extension; meanwhile rpi-web and WorkrPi have been continuously improved, greatly increasing usability, so the development complexity and maintenance cost of some plugins have increased. For UI design, for example, one previously only had to consider one platform (TUI), but now three platforms must be considered. In the future we will classify extensions and label the scenarios they support (tui, rpi-web, desktop, or all), so users can choose and developers can contribute more easily.

## 3. Technical implementation

### One chain, with clear upstream and downstream relationships

The entire project is split into 11 crates (Rust packages). The main chain is `rpi-telemetry → rpi-ai → rpi-agent → rpi-tools → rpi-harness`, and dependencies may only be introduced along the direction of the arrows; CONTRIBUTING states that reverse dependencies will be rejected during review. `rpi-runtime` hangs under `rpi-ai`, `rpi-durable` and `rpi-tui` do not depend on any rpi package, `rpi-plugin-sdk` is a leaf package (normally it does not depend on the rpi runtime; only the optional `provider` feature introduces `rpi-ai`), `rpi-extensions` is composed of `rpi-plugin-sdk` and `rpi-ai` / `rpi-agent`, and `rpi-cli` sits at the top and handles assembly. All 11 packages share one version number, currently 1.4.0.

![Crate layering and dependency direction](img/en-crates.svg)

*Crate layering and dependency direction. The main chain points one way to the right; peripheral packages hang from their respective places.*

### After a crash, continue from a checkpoint

Sessions are stored as a tree and written to JSONL files. Streaming assistant frames are written as progress records; the durable writer batches up to 32 frames or about 50 ms and forces a flush before binding an assistant entry. If the process crashes halfway, the next run continues from the frames already committed, without repeating the whole turn.

### Plugin interface and version iteration

Plugins are dynamically loaded libraries compiled separately (a cdylib with `#[repr(C)]`); the interface is a hand-written C ABI, panics are caught at the boundary with `catch_unwind`, and version negotiation uses `abi_version` and `struct_size`. The two sides can be built with different compiler versions, but when the ABI contract between host and SDK changes, extensions still need to be rebuilt according to the documentation.

### Offline testing, not by luck

The `faux` provider is a fake model that does not access the network and responds according to a prewritten script. It is a first-class citizen and uses the same interface as real models; when testing agent logic such as session recovery and tool loops, it avoids false positives caused by network jitter. Real HTTP providers are behind feature flags, and the test suite does not access the network when those flags are disabled.

### Performance: only runtime overhead

The figures below come from the same machine and the same test run, with both sides at v1.4.0.

Test conditions: Linux x86_64, Intel i5-4210U, 4 logical cores, Node 24.20.0; rpi used the official Linux binary from GitHub Release, and pi used `@earendil-works/pi-coding-agent@1.4.0` installed locally via npm. Both ran in offline mode with a fresh temporary config directory each time (`RPI_OFFLINE` / `RPI_CODING_AGENT_DIR` and `PI_OFFLINE` / `PI_CODING_AGENT_DIR` respectively, without reading the real `~/.rpi/agent` or global extensions on the machine); after discarding 2 warm-up results, the median of 7 runs was taken. The script is `scripts/bench-vs-pi.mjs` in the repository.

| Metric | rpi 1.4.0 (Rust) | pi 1.4.0 (TypeScript, Node 24.20.0) | Difference |
| --- | --- | --- | --- |
| Median `--version` time | **4.7 ms** | 390.9 ms | **82.7×** |
| Cold start (spawn → `get_state` response) | **11.9 ms** | 490.7 ms | **41.3×** |
| Ready-state resident memory (RSS) | **27.0 MiB** | 110.6 MiB | **4.1×** |
| Install size | Single file 59.0 MiB (Linux archive 23.7 MiB) | npm directory 106.7 MiB + Node 120.6 MiB | **about 3.9×** |

Cold start is defined as starting the timer just before `spawn()` and stopping when the child process answers the first `get_state` request over the JSONL command channel. It includes process creation, argument parsing, configuration, model catalog, tool registration, and other initialization work, but excludes process exit and any model or tool work. Memory is RSS read in a separate run after the agent is ready.

**Note**: the official README also includes another set of numbers on Windows 11 (`--version` 17.5 ms vs 169.5 ms; cold start 17.7 ms vs 189.5 ms; ready RSS 12.0 MiB vs 91.5 MiB). Because the system and versions differ, do not compare absolute values directly with the table above; look at the ratios and orders of magnitude. The measurement method and raw per-run data are in the repository's `docs/performance/benchmark-vs-pi.md`.

This performance is closely tied to rpi's architecture:

- **Native single binary; startup is essentially process creation.** rpi is compiled to native code with Rust, and the release artifact is an `rpi` executable. It does not launch Node/V8, nor is there a `node_modules` tree to parse. In the official Windows benchmark, `--version` at 17.5 ms and cold start at 17.7 ms are almost equal, indicating that once the process starts, initialization adds almost no extra time; for pi, `--version` is 169.5 ms and cold start is 189.5 ms, with most of the time spent starting Node and only about 20 ms on its own JS initialization.

- **Release builds are optimized for size.** The release profile in `Cargo.toml` sets `lto = "thin"`, `codegen-units = 16`, and `strip = "symbols"`. What users install is this optimized binary; no Rust toolchain is needed on the user's machine.

- **The library and the CLI share the same implementation.** The agent loop, tools, providers, and sessions all live in crates; the `rpi` command is just an assembled shell. Built-in tools execute in the same process, without forking subprocesses.

- **Memory savings come from not loading an entire JS dependency tree.** Only the required modules are loaded when ready. According to the official Host benchmark cited in the concurrency section below, 1,000 idle agents in one Host process use 58.3–60.8 MiB in total. For persistence, the durable writer batches up to 32 streaming frames or about 50 ms into JSONL writes, reducing the overhead of one file append per frame while retaining the committed progress prefix.

**Note**: this table measures only runtime overhead: startup, ready-state memory, and install size. Model inference latency, tool-loop throughput, long-session memory growth, and TUI frame cost are outside the scope, and model capability is not compared. To reproduce on your own machine, the Install and Performance sections of the repository README contain the full commands; the core command is `node scripts/bench-vs-pi.mjs --pi <path-to-pi> --runs 7 --warmup 2`.

### Concurrency: the Host amortizes the runtime

When 1,000 Mini Agents wait for model replies at the same time, giving each task its own process uses about 3.89 GiB in total (raw sample: 3,985.23 MiB). Switching to a shared group of 4 Hosts plus one Python batch client uses only 410.43 MiB, saving 89.7%.

The test uses Mini mode, with each task having its own session and connection. The independent group of 1,000 processes needs 1,000 Tokio runtimes, while the shared group's 4 Hosts each create one; that is where the difference comes from.

Another official benchmark of the same Host mode (v1.2.1, macOS arm64, median `phys_footprint` of two whole processes at 58.28 / 60.84 MiB respectively) shows that 1,000 idle agents use 58.3 to 60.8 MiB in total. It measures a purely idle state, with no extensions and no requests; the 410.43 MiB above is the sum of processes for 1,000 tasks waiting for model replies, so these are not the same test.

![1000-agent memory comparison](img/en-memory-comparison-device.svg)

*1,000 concurrent Agents: independent processes versus a shared group. Reused from blog post [2].*

## 4. Community contributions

### Contribution overview

Since the project was founded, we have actively responded to suggestions and contributions from the community:

As of 2026-12-20 03:31 UTC, the main repository was created on 2026-08-15 and has 429 stars and 76 forks; public releases have gone from v0.9.0 on 2026-10-25 through v1.4.0 (latest v1.4.0, 12-19 11:44 UTC), with 527 merged PRs and 117 issues on GitHub (11 issues still open).

The project is not sustained by one person. The GitHub contributors API (queried 2026-12-20 03:31 UTC) returns 24 records (one is an automation bot, so 23 users), totaling 1,523 commits; maintainer bigfish1913 accounts for 1,224 commits (80.4%), with the rest from the community. Sorted by commit count, the leading community contributors are DavidHinton-xcpc (76), yansigit (64), zji996 (32), xiaozou-second (29), robinwlive (18), giovannirandykusuma (12), HQZ1111 (9), gqf2008 (6), and jnrobin139 (5, direct pushes without PRs), among others; there are also friends who submitted only one or two PRs.

![GitHub contributors page](img/gh-contributors.png)

*GitHub Contributors page for the main repository (captured 2026-12-21; the page defaults to the last 3 months, so its counts use a different window from the totals in the text).*

The GitHub issues API returned 704 issue/PR records in total (117 issues + 587 PRs, fetched 2026-12-20 03:31 UTC): of the 117 issues, 106 are closed (90.6%, median close time 15.8 hours); of the 587 PRs, 527 are merged (median merge time 1.7 hours, with 482 merged within 24 hours).

These contributions span many areas. xiaozou-second mainly fixed the install script, Host socket paths, extension directory warnings, and TUI output cleanup; giovannirandykusuma worked on RPC `requireActive` semantics, per-model Responses reasoning summaries, and CLI/TUI tests; zji996 handled TUI layout, Markdown headings and tables, help, and keybindings; yansigit submitted many fixes for OAuth refresh, credential redaction, and plugin OAuth cancellation; robinwlive added capabilities such as `ReloadModels` and `StopRound` to the plugin SDK and handled re-signing of macOS native artifacts; HQZ1111 improved storage with JSONL line-level storage and paginated reads; gqf2008 fixed issues such as Anthropic tool schemas, tool-result adjacency and completion, and provider hot-switching; and DavidHinton-xcpc has long contributed changes to TUI themes, the welcome page, window restoration, and various details. This is only a partial list; the full list can be seen on GitHub's [contributors page](https://github.com/bigfish1913/pi-rust/graphs/contributors) and in the notes for each release.

Other repositories, especially extension repositories and individually maintained community repositories, are not listed one by one; community feedback and contributors who filed issues are also not listed individually. Thank you to all developers who contributed.

### Contribution rules

Contribution rules are written in the repository's [CONTRIBUTING.md](https://github.com/bigfish1913/pi-rust/blob/main/CONTRIBUTING.md). The important ones are:

- **Open an issue before a PR.** Every PR must reference an existing issue (for example, `Closes #123`), or CI's `Require linked issue` check will block it; this also applies to documentation and typo-fix PRs, except for maintainers' own PRs and automated release PRs.

- **Branch from `main` and do one thing at a time.** Fill out the PR template clearly, stating which crates changed and how it was verified.

- **Run the gates locally before submitting.** Format with `cargo fmt --all -- --check`; CI runs `cargo check --workspace --all-targets --locked` on Linux and Windows, and `cargo test --workspace --locked` only on Linux; `-D warnings` is enabled (rustdoc warnings also fail the build). The minimum supported Rust version is 1.88, and CI additionally checks with 1.88.0. The test suite is fully offline, uses the `faux` provider, requires no API key, and does not allow network-dependent tests in the default path.

- **Use Conventional Commits for commit messages.** For example, `feat(cli): ...` and `fix(tui): ...`. Chinese or English is fine; use the imperative mood and keep the subject within 72 characters.

- **Respect the rules for public APIs and ABIs.** Public APIs should only be added incrementally within a minor version; breaking changes require a version bump and a CHANGELOG entry. New behavior must come with tests, preferably using an in-memory execution environment and the `faux` provider. Changes to the plugin ABI in `rpi-plugin-sdk` must explain the version-negotiation scheme in the PR description; changes to session persistence in `rpi-harness` must explain crash-recovery behavior.

- **Releases are published by maintainers.** Ordinary PRs do not change version numbers; releases go through Actions → CI's `prepare_release`. Do not open public issues for security vulnerabilities; report them privately following `SECURITY.md`.

- **Extensions do not have to move into the official repository.** An extension can stay in its own GitHub repository; choose Get listed on the official extension catalog page to submit it. Community repositories enter a review queue, while automatic approval and official badges are reserved for official repositories. To contribute an official extension directly, go to `pi-rust/rpi-extension`.

If you find a bug while using the project, or have a good idea, please open an issue or share it in the community. Pull requests are also welcome. We treat every contribution sincerely.

## 5. Conclusion

After reading this introduction, if you would like to try rpi, here is the quickest way to get started:

Install `rpi` (Linux / macOS; the script detects the platform automatically, downloads the latest Release, and verifies SHA-256):

```bash
curl -fsSL https://raw.githubusercontent.com/bigfish1913/pi-rust/main/scripts/install.sh | sh
```

After installation, type `rpi` in your project directory to enter the interactive interface. To use the officially recommended terminal frontend, first run `rpi install rpi-tui`; on first use, put your model key in an environment variable (such as `ANTHROPIC_API_KEY`), or configure an OpenAI-compatible gateway in `~/.rpi/agent/models.json` as described in the [README](https://github.com/bigfish1913/pi-rust#readme). The one-line PowerShell command for Windows, npm (`npm install -g @bigfishnpm/rpi`), `cargo install rpi-cli`, Homebrew, and Scoop instructions are all in the Install section of the README.

Finally, thank you to Mario Zechner and the contributors to Pi for laying the foundation, and to everyone who has submitted a PR, reported a bug, written documentation, answered questions in the community, or helped debug in the WorkrPi beta. It is these lines of code, issues, and discussions that have brought a repository opened only in August to where it is today. rpi is still young and has not developed an unshakeable ego; there is plenty to do in the plugin ABI, desktop client, documentation, and extension ecosystem. Whether you are looking for a lightweight coding agent for yourself or want to write your own agent or plugin in Rust, you are welcome to visit the repository, star it, open an issue or PR, or say hello in the WeChat or Telegram groups linked from the README. We hope to see you in the community.
