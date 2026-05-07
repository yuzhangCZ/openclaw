---
summary: "面向开发者的 OpenClaw TUI slash command 总览：两类 command、本地分流与 Gateway 命令目录"
read_when:
  - 你想从 TUI 客户端视角理解 OpenClaw slash command
  - 你正在调试 TUI 本地 slash command 或 Gateway 命令转发
  - 你需要区分 TUI local command 与 Gateway command
title: "Slash command（TUI 视角）"
---

本文从开发者阅读 OpenClaw TUI 实现的视角，说明 TUI 中的 slash command 机制。先给出本文的主结论：

- **从 TUI 视角，slash command 只有两类：`TUI local command` 和 `Gateway command`**
- **`/xxx` 只是输入触发形式，不是命令来源分类**

本文重点回答 4 个问题：

1. 在 `openclaw` TUI 中输入 `/xxx` 时，系统如何分流
2. 哪些 slash command 是 TUI 本地自定义命令
3. 哪些 slash command 来自 Gateway 命令目录
4. TUI local command、Gateway builtin、plugin command、skill command 在运行时如何衔接

## 1. TUI 里的 slash command 是什么

在 OpenClaw TUI 里，用户看到的 `/xxx` 只是统一的输入表象，不代表所有 slash command 都由同一层处理。

从 TUI 视角看，真正要区分的不是“是不是以 `/` 开头”，而是“**谁在处理这个命令**”：

- **TUI local command**
  - 由 TUI 客户端本地识别和处理
- **Gateway command**
  - TUI 本地不处理，最终交给 Gateway 继续分流和执行

这和 OpenCode `07-command.md` 里强调的“先分清入口分流，再谈后续机制”是同一种思路，但 OpenClaw TUI 有自己的特点：

- 它自己定义了一批本地 slash command
- 它会把一部分 Gateway 命令定义并进 slash 补全列表
- 本地未命中的 slash command 会被转交给 Gateway

就当前实现而言，TUI 中看到的 commands 来源于两部分：

- `local command`
- `Gateway command`

其中 `local command` 由 TUI 本地定义；`Gateway command` 则来自共享代码里的 command 定义，而不是通过 Gateway 的 `commands.list` 接口实时拉取。

因此，本文后面所有章节都围绕这两类 command 展开，而不是围绕 `/xxx` 这个表面形式展开。

## 2. TUI 中的 command 分流总览

从 TUI 视角看，第一步永远是**本地分流**。用户输入 `/xxx` 后，TUI 会先判断它是不是自己认识的本地 command；只有本地不处理的输入，才会变成 Gateway command。

```mermaid
flowchart TD
  A["User input"] --> B{"Is slash trigger?"}
  B -->|No| C["普通文本"]
  B -->|Yes| D["parseCommand()"]
  D --> E{"命中 TUI local command?"}
  E -->|Yes| F["TUI local command"]
  E -->|No| G["Gateway command"]
  C --> H["调用同一 Gateway chat API"]
  G --> H
  H --> I["Gateway ingress"]
  I --> J{"Gateway 识别为 command?"}
  J -->|Yes| K["Gateway command path"]
  J -->|No| L["Gateway agent path"]
```

这张图只表达一件事：**TUI 的顶层分流先决定“local 还是 gateway”，Gateway 收到消息后才继续决定“command 还是 agent”。**

后面两章分别展开这两类 command。

## 3. 第一类：TUI local command

`TUI local command` 指的是由 TUI 客户端本地识别和处理的 slash command。它们的来源是 [src/tui/commands.ts](/Users/zy/Code/opencode/openclaw/src/tui/commands.ts)，处理入口在 [src/tui/tui-command-handlers.ts](/Users/zy/Code/opencode/openclaw/src/tui/tui-command-handlers.ts) 的 `createCommandHandlers()`。

这类 command 的共同特点是：

- 先由 TUI 本地匹配
- 不进入 Gateway chat command dispatcher
- 即使后续会调用 Gateway client API，命令入口仍然属于 TUI 本地

### 3.1 两种本地行为

从行为上看，TUI local command 可以再分成两类。

**纯本地 UI / 会话控制命令**

- `/help`
- `/agents`
- `/sessions`
- `/settings`
- `/exit`
- `/new`

这类命令主要做本地 UI、选择器、退出或本地会话切换，不把原始 `/...` 文本提交给 Gateway。

**本地处理，但调用 Gateway client API**

- `/model`
- `/think`
- `/verbose`
- `/trace`
- `/usage`
- `/elevated`
- `/activation`
- `/reset`

这类命令的入口仍然是 TUI 本地命令，但执行时会通过 Gateway client API 去 patch session、读取状态或重置会话。

这里要特别澄清：

- `/new`
  - 仍然属于本地命令
  - 更接近“纯本地 UI / 会话控制命令”
- `/reset`
  - 仍然属于本地命令
  - 更接近“本地处理，但调用 Gateway client API”

它们不是第三类，只是这两类里的代表样本。

### 3.2 当前内建的 TUI local command

当前内建 TUI local 命令集合以 [src/tui/commands.ts](/Users/zy/Code/opencode/openclaw/src/tui/commands.ts) 为准，包括：

- `/help`
- `/gateway-status` `/gwstatus`
- `/auth`（仅 local mode）
- `/agent` `/agents`
- `/crestodian`
- `/session` `/sessions`
- `/model` `/models`
- `/think`
- `/fast`
- `/verbose`
- `/trace`
- `/reasoning`
- `/usage`
- `/elevated` `/elev`
- `/activation`
- `/abort`
- `/new` `/reset`
- `/settings`
- `/exit` `/quit`

### 3.3 TUI local command 的运行图

```mermaid
sequenceDiagram
  participant U as User
  participant T as TUI
  participant P as parseCommand()
  participant H as Local handler
  participant L as Local UI or Gateway client API

  U->>T: 输入 /agents 或 /model
  T->>P: 解析 slash trigger
  P->>H: 命中本地 command
  H->>L: 执行本地 UI 或 Gateway client API 调用
  L-->>U: 更新界面 / 打开 selector / 切换状态
```

几个典型例子：

- `/agents`
  - 本地命令
  - 打开 agent selector
- `/model`
  - 本地命令
  - 通过 Gateway client patch session
- `/new`
  - 本地命令
  - 生成新的 TUI session key
- `/reset`
  - 本地命令
  - 调用 `resetSession(...)` 重置当前共享 session

## 4. 第二类：Gateway command

### 4.1 Gateway command 在 TUI 中是什么

`Gateway command` 指的是 **TUI 本地不处理，最终交给 Gateway 的命令**。从 TUI 视角看，普通文本和这类 command 的关键区别不在发送接口，而在于：

- 普通文本不会先走 TUI slash 本地匹配
- Gateway command 会先经过 TUI slash 匹配，但本地 miss 后才交给 Gateway

一旦它们都需要发往 Gateway，在发送层通常会调用同一个 Gateway chat API。Gateway 收到后，再根据 `message` 内容决定它是进入 `command path`，还是继续走普通 `agent path`。

这里还要先区分两件事：

- Gateway 侧确实存在 `commands.list` 这条命令目录接口
- 但当前 TUI 展示 `Gateway command` 列表时，并不是通过这条接口实时获取

更准确地说，当前 TUI 展示的是基于共享代码里的 command 定义构造出来的一份本地命令视图。

### 4.2 TUI 看到的 Gateway command 目录条目

从 TUI 客户端看到的命令目录来看，`Gateway command` 主要会以四类条目出现：

- **builtin command**
  - Gateway 内置命令目录项
  - 例：`/status`、`/context`
- **plugin command**
  - 由插件注册到 Gateway 的命令目录项
  - 例：`/dreaming`、`/pair`
- **generated dock command**
  - 由 channel docking 能力生成的路由切换 command 条目
  - 例：`/dock-discord`
- **dynamic skill command**
  - 由可调用 skill 派生出的直接 command 条目
  - 例：`/prose`

这里说的是“客户端会看到哪些目录条目”，不是“底层到底由谁实现命令语义”。

同时也要注意，这里的目录条目并不是 Gateway 完整命令目录的严格实时镜像。TUI 当前拿到的是基于共享定义得到的本地可见视图，它能够反映一部分配置级和本地已知上下文，但不等于 Gateway `commands.list` 那种运行时当前上下文精确目录。

### 4.3 当前可明确枚举的 Gateway command

这一节只列当前可以稳定枚举的 `Gateway command`。其中 `dynamic skill command` 不属于固定清单，只说明生成规则与例子。

**builtin command**

按当前命令目录，内置命令可以明确列出为：

- Sessions and runs
  - `/new` `/reset` `/compact` `/stop` `/session idle` `/session max-age` `/export-session` `/export-trajectory`
- Model and run controls
  - `/think` `/verbose` `/trace` `/fast` `/reasoning` `/elevated` `/exec` `/model` `/models` `/queue` `/steer`
- Discovery and status
  - `/help` `/commands` `/tools` `/status` `/diagnostics` `/crestodian` `/tasks` `/context` `/whoami` `/usage`
- Skills, allowlists, approvals
  - `/skill` `/allowlist` `/approve` `/btw`
- Subagents and ACP
  - `/subagents` `/acp` `/focus` `/unfocus` `/agents` `/kill`
- Owner-only writes and admin
  - `/config` `/mcp` `/plugins` `/debug` `/restart` `/send`
- Voice, TTS, channel control
  - `/tts` `/activation` `/bash` `!poll` `!stop`

**plugin command**

当前 bundled plugin commands 可以明确列出为：

- `/dreaming`
  - 由 Dreaming capability / memory dreaming 相关插件能力提供
- `/pair`
  - 由 Pairing / device-pair 相关插件能力提供
- `/phone`
  - 由 phone-control 相关插件能力提供
- `/voice`
  - 由 Talk voice capability 提供
- `/card`
  - 由 LINE plugin 提供
- `/codex`
  - 由 Codex harness plugin 提供
- QQBot-only commands
  - `/bot-ping` `/bot-version` `/bot-help` `/bot-upgrade` `/bot-logs`
  - 由 QQ Bot plugin 提供

`plugin command` 只在对应插件已安装且启用时可用；插件禁用后，该命令不应再视为当前命令目录的一部分。

**generated dock command**

当前 bundled set 可以明确列出为：

- `/dock-discord`
- `/dock-mattermost`
- `/dock-slack`
- `/dock-telegram`

**dynamic skill command**

这一类不应被写成固定全表。它来自当前 workspace / agent 可见且可直接调用的 skill，会把 skill 暴露成 `/<skill-command>`，例如 `/prose`。当前 TUI 的 slash 列表不会自动把这类 `dynamic skill command` 合并进来。

### 4.4 Gateway command 的执行方式并不统一

OpenClaw 的 `Gateway command` 不是 OpenCode 那种统一的 prompt-template command 系统。不同目录条目进入 Gateway 后，常见执行方式并不一样。

- **builtin command**
  - 多数由 Gateway handler 直接处理
  - 例：`/status`
- **plugin command**
  - 默认由插件 handler 直接处理
  - 通常 bypass LLM
  - 特殊情况下才继续 agent
- **dynamic skill command**
  - 默认更接近 normal request
  - 常见情况会继续进入 agent / model
  - 部分 skill 可配置成直接 tool dispatch
- **generated dock command**
  - 属于路由控制命令
  - 用于切换 session reply route
  - 不属于 prompt 模板

这一节不改变目录条目分类，只补“这些条目进入 Gateway 后怎么执行”的运行时认知。

### 4.5 目录条目与实现来源的关系

TUI 的 slash 列表不是只有本地命令。它会把 Gateway 命令目录并进补全列表，所以从客户端看到的是一个合并视图：

**TUI slash 列表 = TUI local command + Gateway command catalog**

但要注意：

- 出现在 slash 列表里
  - 不等于由 TUI 本地实现
- TUI 只是把 Gateway 命令目录展示出来
  - 真正的语义仍然在 Gateway

不过这里的 “Gateway command catalog” 要按当前实现理解：

- TUI 当前看到的是基于共享代码里的 command 定义构造出的本地视图
- 它不是通过 `commands.list` 接口实时拉取的完整命令目录
- 因此它不是 Gateway 运行时命令目录的严格镜像
- 当前不会自动显示 `dynamic skill command`

如果继续往下追底层实现来源，再去区分谁真正提供命令语义，那么口径会变成另一层：

- 从客户端目录视角
  - TUI 会看到 `builtin command`、`plugin command`、`generated dock command`、`dynamic skill command`
- 从服务端实现来源视角
  - 真正的语义来源主要还是 `builtin` 和 `plugin`

这里要特别避免误解：

- `dynamic skill command`
  - 不是独立第三类语义来源
  - 而是 skill 的命令化暴露形态
- `generated dock command`
  - 也不是独立第三类语义来源
  - 而是 docking 能力生成的目录条目
- `plugin command`
  - 是有插件归属和启用状态依赖的命令目录项

所以在这篇 TUI 文档里，应该先按“客户端会看到什么条目”来讲，再把实现来源放在后面做底层解释。

### 4.6 Gateway command 的运行链路

```mermaid
sequenceDiagram
  participant U as User
  participant T as TUI
  participant P as parseCommand()
  participant C as Gateway chat API
  participant G as Gateway ingress
  participant R as Gateway routing
  participant D as Command path
  participant A as Agent path

  alt 普通文本
    U->>T: 输入 hello
    T->>C: chat.send(message="hello")
  else slash command 本地未命中
    U->>T: 输入 /context detail 或未知命令
    T->>P: 解析 slash trigger
    P-->>T: 本地未命中
    T->>C: chat.send(message="/...")
  end
  C->>G: 调用同一 Gateway chat API
  G->>R: 进入 Gateway 入站路由
  alt Gateway 识别为 command
    R->>D: 进入 command path
    alt 命中 plugin 或 builtin handler
      D-->>U: 返回命令响应
    else 未命中 handler
      D->>A: 回落到 agent path
      A-->>U: 返回 Agent 响应
    end
  else Gateway 识别为普通文本
    R->>A: 直接进入 agent path
    A-->>U: 返回 Agent 响应
  end
```

这张图讲的是 `Gateway command` 从 TUI 转发到 Gateway 后的链路，不承担分类主轴职责。

几个典型例子：

- `/context detail`
  - 不是 TUI local command
  - 最终作为 Gateway command 进入 Gateway
- `/unregistered-command`
  - TUI 本地 miss
  - 直接转发到 Gateway
- `hello`
  - 不是 slash command
  - 但在发送层与 forwarded slash command 共用同一个 Gateway chat API

## 5. 本地 command 与 Gateway command 的边界

最容易混淆的地方，不是命令名像不像 `/xxx`，而是它到底属于哪一层。用对照方式看会更清楚：

| 维度 | TUI local command | Gateway command |
| --- | --- | --- |
| 谁先识别 | TUI 本地 `parseCommand()` + local handler | TUI 先尝试本地匹配，但最终由 Gateway 继续识别 |
| 谁负责处理 | TUI 客户端 | Gateway |
| 是否可能调用 Gateway API | 可能 | 一定会 |
| 是否进入 Gateway command dispatcher | 不会以“聊天 slash command”方式进入 | 会被 Gateway 继续判断并可能进入 command path |
| 典型例子 | `/agents`、`/model`、`/new`、`/reset` | `/context detail`、plugin commands、generated dock commands、dynamic skill commands |

用这个表可以快速回答几个具体问题：

- `/agents` 为什么是本地 command
  - 因为它由 TUI 本地识别并打开 selector
- `/context detail` 为什么是 Gateway command
  - 因为 TUI 不本地处理它，而是把原始命令文本交给 Gateway
- `/model` 为什么是本地 command 但仍然会调用 Gateway API
  - 因为分类看的是“谁处理命令入口”，不是“是否发起 API 调用”
- `/unregistered-command` 为什么会变成 Gateway command
  - 因为它没有命中 TUI local handler，TUI 只能把它交给 Gateway

## 6. 总结

- 从 TUI 视角，slash command 只有两类：`TUI local command` 和 `Gateway command`。
- `/new` 和 `/reset` 仍然属于 `TUI local command`，不是第三类。
- 未命中本地 handler 的 slash command 会变成 `Gateway command`。
- 从客户端目录视角，Gateway command 常见为四类条目：builtin、plugin、generated dock、dynamic skill。
- 并不是所有 Gateway command 都会变成 prompt；不同条目进入 Gateway 后的执行方式并不统一。
- TUI 当前显示的 `Gateway command` 列表来自共享代码定义，而不是 `commands.list`；因此它不是 Gateway 完整目录的实时镜像。
- 当前 TUI 的 slash 列表不会自动包含 `dynamic skill command`。
- 如果继续往下追底层来源，再去区分 `builtin` 和 `plugin`；`skill` 和 `dock` 不应理解成并列的第三、第四类语义来源。
- `plugin command` 的可用性依赖对应插件是否已安装且启用。

## 关键术语说明

- **TUI local command**
  - TUI 客户端本地识别和处理的 slash command。
- **Gateway command**
  - TUI 本地不处理，最终交给 Gateway 的 command。
- **Gateway builtin**
  - Gateway 内置实现的命令语义。
- **plugin command**
  - 由插件注册、并受插件启用状态影响的 Gateway 命令目录项。
- **dynamic skill command**
  - 由可调用 skill 动态派生出的直接 slash command 条目。
- **generated dock command**
  - 由 channel docking 能力生成的路由切换 command 条目。

## Evidence

**TUI local command 证据**

- [src/tui/commands.ts](/Users/zy/Code/opencode/openclaw/src/tui/commands.ts)
  - 定义 TUI 本地 slash command，并把 Gateway 命令目录合并进补全列表。
- [src/tui/tui-command-handlers.ts](/Users/zy/Code/opencode/openclaw/src/tui/tui-command-handlers.ts)
  - 实现本地命令分流、`/new` / `/reset` 处理，以及 unknown command 转发。
- [src/tui/tui-command-handlers.test.ts](/Users/zy/Code/opencode/openclaw/src/tui/tui-command-handlers.test.ts)
  - 验证 unknown command 转发，以及 `/new` / `/reset` 的不同行为。

**Gateway command 证据**

- [src/auto-reply/commands-registry.shared.ts](/Users/zy/Code/opencode/openclaw/src/auto-reply/commands-registry.shared.ts)
  - Gateway builtin command 的 source of truth。
- [src/agents/skills/command-specs.ts](/Users/zy/Code/opencode/openclaw/src/agents/skills/command-specs.ts)
  - 从可调用 skill 动态生成直接 command 条目。
- [src/auto-reply/commands-registry.data.ts](/Users/zy/Code/opencode/openclaw/src/auto-reply/commands-registry.data.ts)
  - 根据支持 native commands 的 channel plugin 生成 dock command 目录项。
- [src/auto-reply/commands-registry.ts](/Users/zy/Code/opencode/openclaw/src/auto-reply/commands-registry.ts)
  - 共享代码里的 command 定义入口，TUI 当前复用这套定义来展示 `Gateway command`。
- [src/gateway/server-methods/commands.ts](/Users/zy/Code/opencode/openclaw/src/gateway/server-methods/commands.ts)
  - `commands.list` 是 Gateway 侧命令目录接口，语义上更接近运行时当前上下文的命令列表。
- [docs/tools/slash-commands.md](/Users/zy/Code/opencode/openclaw/docs/tools/slash-commands.md)
  - 面向人的 Gateway 命令目录，以及 builtin / plugin / skill / dock 的对外说明。
