---
title: "系统架构：分层、事件溯源与核心数据结构（设计全集 2/9）"
date: 2027-01-01T16:15:00+08:00
description: "四层结构（外壳、内核、执行层、模型层）、一套只追加的事件日志，以及线程、请求、回合、工具调用、策略这几样核心数据结构。"
tags: ["AI 工具", "Agent", "架构", "Agent 设计"]
---

这套 agent 的架构想守住一句话：**会话是事件的投影。** 具体拆开，就是四层结构加一份只追加的事件日志。

## 四层结构

```
┌─────────────────────────────────────────────────────────────┐
│  外壳（Dock）   桌面（首个）· 命令行/TUI · IDE 扩展 · Web · CI │
├─────────────────────────────────────────────────────────────┤
│  内核（Core）                                                │
│  线程管理 · 回合引擎 · 上下文装配 · 工具注册表 · 权限引擎       │
│  事件日志 · 记忆 · 调度（看护/定时） · 委派 · 看板/计划         │
├─────────────────────────────────────────────────────────────┤
│  执行层（Runtime）  沙箱 · Shell · 文件系统 · Git · PR · 网络   │
├─────────────────────────────────────────────────────────────┤
│  模型层（Providers） 适配 · 路由 · 流式 · 重试 · 成本统计        │
└─────────────────────────────────────────────────────────────┘
```

- **外壳**不做状态，只做投影与输入；任何外壳都能独立替换。
- **内核**是本体的所在；它只通过事件日志与执行层交互。
- **执行层**把「副作用」集中隔离：读写文件、跑命令、访问网络、创建 worktree、操作 PR。
- **模型层**抽象模型差异：消息格式、工具调用、流式、缓存、token 计数。

实现上，内核是一个本地守护进程，所有外壳通过 JSON-RPC 连它（第八篇细讲外壳）。

## 事件溯源：一份只追加的日志

每个线程有一条 append-only 的事件流，是系统的唯一真相。状态（当前转录、在运行的工具、待批准项、成本、里程碑）**全部由日志投影得到**。

事件类型的核心集合：

| 类别 | 事件 |
| --- | --- |
| 输入 | `user_message`、`peer_event`（线程消息/请求/阻塞/评审）、`timer_fired`、`pr_changed` |
| 回合 | `turn_started`、`model_call`、`model_delta`（流式片段，可聚合）、`turn_ended`、`error`、`interrupted` |
| 工具 | `tool_call`、`tool_result`、`tool_denied`、`approval_requested`、`approval_resolved` |
| 上下文 | `compaction`、`skill_loaded`、`instruction_loaded`、`scratchpad_updated` |
| 产物 | `milestone`、`plan_updated`、`file_changed`、`commit`、`pr_attached`、`board_item` |
| 控制 | `status_changed`、`thread_created`、`thread_closed`、`settings_changed`、`delegated`、`watch_subscribed` |

几条设计约定：

- 事件带**单调递增序号、时间戳（UTC）、发起者（人 / 线程 / 定时器 / 规则）、线程 ID**。
- 日志**只追加**；「撤销」写成新事件，不改旧事件。
- 转录里滑出窗口的消息**不删**；只是装配上下文时不选它，靠压缩摘要接续。
- 存储用本地 SQLite（WAL 模式）为主：事件表 + 投影视图；可选导出为每个线程一份 JSONL，便于阅读与迁移。
- **恢复**：启动时校验日志完整性（序号连续），从日志重建线程状态机；没结束的回合被标记为 `interrupted`，可以一键续跑。
- **可审计**：任何审批、权限决定、模型调用、成本都从日志可查。

为什么不做成全系统的事件总线或分布式 CQRS？因为这里的诉求很朴素：**线程内**的可回放、可恢复、可审计。只做「线程内事件日志 + 状态投影」就够了，不过度设计。

## 核心数据结构

概念上，内核里的状态就是这几样东西：

```
Thread   { id, title, cwd, branch, model, instructions, scratchpad, status,
           depth, parent, budget:{tokens, cost, maxChildren}, createdAt }
Request  { id, threadId, caller, kind, text, status, result? }
Turn     { threadId, seq, requestId, status, startedAt, endedAt, usage }
ToolCall { id, threadId, name, args, risk, decision, result, durationMs }
Policy   { workspace, rules:[{capability, match, decision}], defaults }
```

- **Thread（线程）**：长生命周期的工作单元。绑定工作区、分支、模型、长期指令、scratchpad，还有一个预算（token、费用、子线程数）。
- **Request（请求）**：一次由人、线程或事件发起的任务，带唯一 ID 与调用方，有状态和结果。
- **Turn（回合）**：模型–工具循环的一次完整执行，带起止时间和用量。
- **ToolCall（工具调用）**：一次工具调用，记录它的风险等级、审批决定、结果与耗时。
- **Policy（策略）**：一个工作区的权限规则集合，由若干「能力 + 匹配 + 决定」规则和默认值组成。

线程级的状态机是：

```
idle → running → (waiting_decision | waiting_peer | sleeping | idle)
```

终态是 `retired`（退休）。这些状态同样不是单独存的，而是从事件日志推导出来的。

## 这套结构换来了什么

- **可恢复**：进程被杀掉，重开之后从日志重建，线程还在原地；
- **可审计**：事后能逐条翻出「它为什么这么做、谁批准的、花了多少」；
- **可解释**：界面上的一切都有日志里的出处，点得回去；
- **可测试**：不依赖界面，给同样的输入事件序列，就能得到同样的状态。

---

*这是「AI 编程 agent 设计全集」的第 2 篇。上一篇：[为什么还要再做一个 AI 编程 agent](/posts/why-another-coding-agent/)；下一篇：[回合引擎、上下文装配与模型层](/posts/agent-turn-engine-context-assembly/)。*
