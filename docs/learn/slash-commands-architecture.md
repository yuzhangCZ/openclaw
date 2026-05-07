---
summary: "面向开发者的 slash command 总览：入口分流、来源边界、运行链路与扩展点"
read_when:
  - 你想理解 OpenClaw slash command 的内部机制
  - 你正在新增或调试 slash command
  - 你需要区分 slash command、directive、native command 和 CLI command
title: "Slash command 架构"
---

OpenClaw 中的 slash command 本质上是 **由 Gateway 负责处理的控制输入**。它们看起来像聊天消息，但行为并不等同于普通自由文本对话，也不等同于 `openclaw status` 这类 CLI command。

本文面向开发者，重点回答 4 个问题：

1. slash command 在 OpenClaw 里是什么
2. 一条 `/...` 输入会如何分流
3. 命令语义由谁实现，skill/native/plugin 各处在哪一层
4. 一次 slash command 从入站到执行完成的共享链路是什么

## 1. Slash command 在 OpenClaw 中是什么

在 OpenClaw 里，`/...` 只是一个统一的触发表象，不代表所有输入都会进入同一种执行路径。

“slash command” 实际上覆盖了几类相互关联但不完全相同的行为：

- **Standalone commands**：消息本体就是 `/...`，例如 `/status`、`/plugins list`。
- **Directives**：看起来像命令，但更像运行参数指令，例如 `/think`、`/model`、`/queue`、`/elevated`。
- **Inline shortcuts**：出现在普通消息内部、但可以被立即识别和执行的 `/...` 片段。
- **Native commands**：Discord、Telegram 这类平台提供的原生命令菜单，最终仍会映射回 OpenClaw 的共享命令体系。

它们彼此有关联，但不能混为一谈：

- **Standalone command** 是一次 Gateway 控制请求。
- **Directive** 是一种结构化修饰符，可能在模型真正看到消息前就被剥离掉。
- **Inline shortcut** 是命令体系里的一组快速入口，但不等于完整命令目录。
- **Native command** 是平台层面的调用入口，调用的仍是同一套命令层。
- **CLI command** 是独立的进程级接口，不经过聊天侧 command dispatcher。

从运行时视角看，command layer 是 Gateway 拥有的，不是模型拥有的。插件命令可以完全绕过 agent，内置命令处理器也可以在任何正常 agent run 开始前就终止这次 turn。

## 2. slash command 的入口与分流

从运行时视角看，最先发生的事情不是“执行某个命令”，而是 **对 `/...` 输入做分流**。

高层上，可以先用下面这张图理解：

```mermaid
flowchart TD
  A["入站消息或 native command"] --> B{"看起来像 /... 吗?"}
  B -->|否| C["普通消息路径 / agent"]
  B -->|是| D{"命中 directives 或 inline shortcuts?"}
  D -->|是| E["前置处理或立即执行"]
  D -->|否| F["构造 command context"]
  F --> G{"授权通过吗?"}
  G -->|否| H["拒绝、降级或按普通文本处理"]
  G -->|是| I["进入共享 command dispatcher"]
  I --> J{"命中 plugin 或 builtin handler?"}
  J -->|是| K["返回命令响应"]
  J -->|否| L["回落到正常 agent path"]
```

这一章的重点是：**Detection** 和 **Authorization** 是两个独立步骤。

1. **Detection**
   - 入站消息看起来像不像一个命令
   - 它属于 standalone command、directive、inline shortcut，还是 native command 归一化后的命令调用
2. **Authorization**
   - 这个发送者有没有权限在当前 surface 上执行命令行为

这个区分很重要，因为一条消息可以在形式上被识别为 command，但在执行层面依然可能被拒绝、降级，或者仅当作普通文本处理。

### 2.1 文本命令与 native command 如何进入系统

文本命令和 native command 最终都会汇入同一套共享 command handling，只是 ingress 不同：

- **文本命令**：来自聊天消息正文，依赖文本 `/...` 解析。
- **Native command**：来自平台菜单或 interaction event，会被 provider bridge 转成统一 command context，并带上 `CommandSource: "native"`。

`src/auto-reply/commands-text-routing.ts` 的逻辑明确允许 native source 进入共享 command handling 流程，所以“是否是文本输入”与“是否走共享 dispatcher”不是一回事。

### 2.2 命令入口的主要 gating 配置

命令链路上最关键的配置开关包括：

- `commands.text`：是否在聊天表面启用文本 `/...` 解析。
- `commands.native`：是否在支持的平台上启用 native command 注册。
- `commands.nativeSkills`：是否为支持的平台原生注册 skill command。
- `commands.allowFrom`：显式的按 provider 划分的命令 allowlist；一旦配置，它会成为主要授权来源。
- `commands.useAccessGroups`：决定 channel allowlist、pairing 以及相关 access-group 逻辑是否参与授权判断。
- `commands.ownerAllowFrom` 以及按 channel 的 owner enforcement 配置：用于控制 `/config`、`/diagnostics` 这类 owner-only command surface。

这些配置共同决定两件事：

- 这条输入有没有机会被当成 command 识别
- 它即使被识别了，最终有没有资格进入执行

### 2.3 授权检查之后会得到什么

高层上，运行时会做这些事情：

- 识别 command 形态输入。
- 从入站消息构造 command context。
- 解析 sender identity、owner 状态、provider/channel scope 和 allowlist 命中情况。
- 决定这个 sender 是否有权在当前 surface 上执行该命令。

`src/auto-reply/reply/commands-context.ts` 负责构造归一化后的 command context，其中包括：

- `surface`
- `channel`
- `channelId`
- `senderId`
- `senderIsOwner`
- `isAuthorizedSender`
- `commandBodyNormalized`
- `from`
- `to`

这个对象就是“入站 channel 事件”和“共享 command dispatcher”之间的桥。

读到这里，应该先建立这样一个心智模型：用户输入 `/...` 之后，系统先做的是 **识别 + 授权 + 归一化**，而不是立刻执行某个具体命令；真正的 handler 分发发生在后面。

## 3. 这些 command 从哪里来

这一章只回答一个问题：**哪些条目会进入 slash command 目录**。它讲的是来源边界，不是运行时时序。

这里最容易混淆的是：slash command 既可以按“**实现来源**”分，也可以按“**触发形态**”分。这两个维度不能混在一起。

从 **命令语义的实现来源** 看，实际上只有两类：

- **Gateway built-ins**：运行时命令注册表定义的核心内置命令。
- **Plugin commands**：插件通过 `api.registerCommand(...)` 注册的自定义命令。

也就是说，真正回答“这个命令执行时做什么”的处理器，只有 builtin 和 plugin 两种。

### 3.1 Built-in command

这类命令由 Gateway 内建提供，属于基础控制面。典型例子包括：

- `/status`
- `/help`
- `/commands`
- `/skill`

其中 `/skill <name>` 很重要，因为它说明 skill 并不一定意味着一套独立的第三类命令系统；很多 skill 调用本质上是通过 builtin 入口统一接入的。

### 3.2 Generated dock command

这类命令也是命令目录的一部分，但它们不是新的实现来源，而是根据 channel docking 能力生成的路由切换命令，例如 `/dock-discord` 这类入口。

它们本质上仍然属于 Gateway 侧组合出来的命令目录，而不是 provider 自己拥有的一套独立命令语义。

### 3.3 Plugin command

这类命令由插件通过 `api.registerCommand(...)` 注册进入系统。它们扩展的是 **结构化、确定性的控制动作**，而不是普通自然语言提示。

从来源边界看，plugin command 是唯一的运行时外部扩展入口。

### 3.4 Skill command exposure

skill command 不是第三类实现来源，而是一种 **动态命令暴露机制**。

skill 在命令体系里主要有两种暴露方式：

- `/skill <name> [input]`
  - 这是 builtin 入口
- `/<skill-command>`
  - 这是 direct skill command，也就是动态暴露出来的直接命令形态

所以更准确的说法是：

- **skill command 不是第三类实现来源**
- **`/skill <name>` 是 builtin 入口**
- **`/<skill-command>` 是 skill 的直接暴露形态**

### 3.5 Native menu 处在哪一层

native menu 是 **展示层 / 接入层**，不是新的命令语义来源。

更准确地说：

- 它把当前命令目录投影到 Discord、Telegram 这类支持原生命令的平台 UI 上
- 它决定“用户怎么点到这个命令”
- 但它不决定“这个命令执行时到底做什么”

所以 native command menu 不能和 `Gateway builtin`、`plugin command` 并列成三类顶层实现来源。

## 4. 一次 slash command 的运行链路

这一章只讲共享运行链路，不再完整重讲授权模型。

一条 slash command 从入口到执行完成，大致会经过这些阶段：

1. `ingress`
2. `detection`
3. `context build`
4. `auth checkpoint`
5. `plugin-first dispatch`
6. `builtin fallback`
7. `agent fallback`

共享 command dispatcher 的入口在 `src/auto-reply/reply/commands-core.ts`。它先判断当前 surface 是否启用了文本命令处理，然后依次执行 `src/auto-reply/reply/commands-handlers.runtime.ts` 中定义的有序 command handlers。

整个运行模型里有两条最重要的规则：

- **Plugin command handler 的优先级高于 built-in command handler。**
- **如果没有任何 command handler 接住输入，这次 turn 可以继续落到正常 agent execution。**

这里也要单独说明一下 skill command 在链路中的位置：

- `/skill ...` 与 `/<skill-command>` 都会在进入共享 dispatcher 之前完成识别或归一化
- 它们不是 dispatcher 之后才临时发明出来的第三类 handler
- 进入 dispatcher 后，仍然遵守同一套 plugin-first / builtin fallback / agent fallback 顺序

### 4.1 文本 slash command 主链路

```mermaid
sequenceDiagram
  participant U as 用户 / Channel
  participant G as Gateway ingress
  participant D as Command detection
  participant C as 授权与 command context
  participant X as 共享 dispatcher
  participant P as Plugin command handler
  participant B as Built-in command handler
  participant A as Agent fallback

  U->>G: 发送 "/status" 或其他 /... 文本
  G->>D: 检查入站消息体
  D->>D: 识别 command 形态输入
  D->>C: 构造归一化 command context
  C->>C: 经过授权检查
  C->>X: handleCommands(...)
  X->>P: 先尝试 plugin command
  alt 命中 plugin command
    P->>P: executePluginCommand(...)
    alt continueAgent = false
      P-->>G: 返回 reply payload
      G-->>U: 命令响应
    else continueAgent is true
      P-->>X: shouldContinue = true
      X->>A: 继续进入正常 agent run
      A-->>G: Agent reply
      G-->>U: Agent 响应
    end
  else 未命中 plugin command
    X->>B: 按顺序尝试 built-in handlers
    alt 命中 built-in handler
      B-->>G: 返回 reply payload
      G-->>U: 命令响应
    else 无 handler 命中
      X->>A: 回落到正常 agent run
      A-->>G: Agent reply
      G-->>U: Agent 响应
    end
  end
```

共享 dispatcher 不会假设每个 `/...` 输入都必须以 command 结束。`Command detection` 只是把输入送进命令层；真正决定是否“吃掉”这次输入的是后续 `handler match`。

### 4.2 Native command 链路

```mermaid
sequenceDiagram
  participant U as 用户
  participant N as Native 平台 UI
  participant R as Native command bridge
  participant C as 归一化 command context
  participant X as 共享 dispatcher
  participant H as Command handler
  participant A as Agent fallback

  U->>N: 从菜单 / UI 调用 native command
  N->>R: 触发 provider callback / interaction
  R->>R: 解析命令名与参数
  R->>C: 构造 CommandSource="native" 的入站上下文
  C->>C: 经过授权检查
  C->>X: 进入共享 command dispatcher
  X->>H: 先尝试 plugin，再尝试 built-in
  alt 命中 handler
    H-->>R: 返回 reply payload
    R-->>N: Native command 响应
    N-->>U: 可见回复
  else 未命中 handler
    X->>A: 继续进入正常 agent path
    A-->>R: Agent reply
    R-->>N: 投递回复
    N-->>U: 可见回复
  end
```

native bridge 本身是 provider-specific 的，但命令语义会很快收敛到共享实现：

- provider-specific adapter 先解析 native command 的名称和参数。
- 然后构造带 `CommandSource: "native"` 的归一化入站上下文。
- 再把这份 payload 送入与文本命令完全相同的共享 dispatcher。

正因为这一步收敛存在，native command 和 text command 才能在 transport 代码不同的情况下，仍保持一致的命令行为。

## 5. 插件、skill 与 slash command 的关系

三者的关系可以先压缩成一句话：

- **plugin command** 是结构化命令扩展入口
- **skill command** 是动态暴露层
- **native bridge** 是 provider 入口层

这三者不在同一个维度上：

- plugin command 负责扩展“命令做什么”
- skill command 负责扩展“skill 如何暴露成命令入口”
- native bridge 负责“平台上的原生命令怎么接进来”

插件通过 `src/plugins/types.ts` 里定义的 `api.registerCommand(...)` 扩展 slash command surface。

一个 plugin command definition 可以声明这些关键字段：

- `name`：不带前导 `/` 的命令名
- `nativeNames`：按 provider 细分的 native command 别名
- `description`：面向人的命令描述
- `descriptionLocalizations`：支持平台可使用的本地化描述
- `channels`：可选的 channel 限定列表
- `acceptsArgs`：是否接受尾随参数
- `requireAuth`：是否要求授权，默认是 true
- `requiredScopes`：高权限命令 surface 所需的 gateway operator scopes
- `handler`：命令实现函数

`src/plugins/command-registration.ts` 中的注册与校验层会保证这些约束：

- 命令名必须满足语法要求
- 普通插件不能覆盖保留的 built-in command 名
- 重复注册会被拒绝
- 按 channel 的限制会被归一化并强制执行

然后 `src/plugins/commands.ts` 中的运行时执行层会继续提供这些行为保证：

- plugin command 的匹配基于归一化后的 slash invocation key
- 在 handler 看到参数前，会先做一层基础参数清洗
- handler 执行前会完成授权与 scope 检查
- plugin command 可以直接终止 turn 返回 reply，也可以继续进入 agent execution

实践上，plugin command 是扩展 **结构化、确定性控制动作** 的主要入口。这类动作不应该依赖自由文本模型推理；当操作是显式的、有状态的，或者涉及安全边界时，plugin command 往往比 prompt-based instruction 更合适。

## 6. 总结

- slash trigger 只是统一的输入表象，不代表只有一种执行路径。
- 从实现来源看，真正的命令语义只有 `Gateway builtin` 和 `plugin command` 两类。
- skill command 不是第三类实现来源，而是 `/skill <name>` 与 `/<skill-command>` 两种动态暴露方式。
- native command 是平台入口，不是独立的命令语义层。
- 共享 dispatcher 采用 plugin-first 顺序；未命中 handler 时可以继续回落到正常 agent path。

## 关键术语说明

- **slash command**
  - 由 Gateway 处理的聊天侧控制输入。
- **standalone command**
  - 消息本体就是 `/...` 的命令调用。
- **directive**
  - 运行参数指令，会在模型真正看到消息前被剥离或解释。
- **inline shortcut**
  - 可在普通消息里被快速识别并立即执行的 `/...` 入口。
- **Gateway builtin**
  - 由 Gateway 内置实现的命令处理器。
- **plugin command**
  - 由插件通过 `registerCommand()` 注册的命令处理器。
- **skill command**
  - skill 在命令体系中的暴露形态，包括 `/skill <name>` 与 `/<skill-command>`。
- **native command bridge**
  - provider 侧的入口适配层，负责把平台原生命令转换成共享 command context。

## Evidence

- `src/auto-reply/reply/commands-core.ts`
  - 共享 command dispatcher 入口，支撑“统一分发链路”这个结论。
- `src/auto-reply/reply/commands-handlers.runtime.ts`
  - handler 注册顺序，支撑“plugin command 优先于 builtin”这个结论。
- `src/plugins/commands.ts`
  - plugin command 的匹配与执行，支撑“plugin command 可绕过 LLM，且可选择 continueAgent”这个结论。
- `src/plugins/command-registration.ts`
  - 注册规则与保留命令名检查，支撑“插件不能覆盖保留 built-in 命令”这个结论。
- `src/plugins/types.ts`
  - plugin command 的 API contract，支撑“插件扩展字段与 handler 模型”这个结论。
