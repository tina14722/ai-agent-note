# 代码智能体管弦乐团——多智能体编程模式全解析

---

## 🔗 原文链接

https://addyosmani.com/blog/code-agent-orchestra/

作者：Addy Osmani（前 Google Chrome & Cloud AI 工程总监）
发布日期：2026年3月26日

---

## 📄 原文（English）

### The Code Agent Orchestra - what makes multi-agent coding work

#### March 26, 2026

I spoke about orchestrating coding agents at O'Reilly AI CodeCon today. The talk covered the landscape of patterns for coordinating AI coding agents in real-world software workflows - from spawning your first subagent to running parallel agent teams with quality gates that keep everything trustworthy. This is a write-up of the material I presented for anyone looking to put these patterns into practice.

---

### The moment we're in

**You used to pair with one AI. Now you manage an agent team.**

Six months ago, most developers worked with a single AI assistant in a tight synchronous loop. You typed a prompt, waited, reviewed the output, gave feedback, repeated. Your ceiling was whatever fit in that single context window. The conversation thread was your workspace.

That model has been replaced. Today, the most productive developers are coordinating multiple agents running asynchronously - each with its own context window, its own file scope, its own area of responsibility - while the developer orchestrates from above. The codebase becomes your canvas, not a conversation thread. This is the shift from being a conductor (one musician, real-time guidance) to being an orchestrator (an entire ensemble, asynchronous coordination).

---

### The 8 levels of AI-assisted coding

**Most developers are stuck at Level 3-4. The orchestration tier starts at Level 6, and it requires a fundamentally different set of skills than what got you to Level 5.**

Steve Yegge recently outlined eight levels of how developers evolve with AI tools, and it's a useful framework for understanding where you're and where you're heading. This talk covered levels 5 through 8.

---

### The shift: conductor to orchestrator

**The conductor model gives you one agent, synchronous, with your context window as a hard ceiling. The orchestrator model gives you multiple agents with their own context windows, working asynchronously while you plan and check in.**

The core mental model shift is the difference between pair programming and managing a team. In the conductor model, you guide a single AI agent in real time. It's synchronous, sequential, and your context window is a hard ceiling. Tools for this model include Claude Code CLI and Cursor in-editor agent mode.

In the orchestrator model, you're coordinating an entire ensemble. Multiple agents, each with their own context window, working asynchronously. You plan the work, assign it, and check in periodically. Tools for this model include Agent Teams, Conductor, Codex, and Copilot Coding Agent.

Just like managing a real team, you need different skills now: clear specs, work decomposition, and output verification rather than writing code yourself.

---

### The single-agent ceiling

**Every developer eventually hits three walls with a single agent: context overload, no specialization, and no coordination. Subagents solve the first two. Agent Teams solve all three.**

**Context overload.** One agent can only hold so much information. Large codebases overwhelm a single context window. You lose important details as the conversation grows longer.

**No specialization.** One agent doing everything - data layer, API, UI, tests - is a jack of all trades and master of none. A focused agent that only handles the data layer writes significantly better database code than a generalist juggling your entire codebase.

**No coordination.** Even if you spawn helpers, they can't communicate, share a task list, or resolve dependencies. The more agents you add without coordination primitives, the harder it gets.

---

### Why multi-agent?

**Parallelism, specialization, isolation, and compound learning don't just add up - they multiply. Three focused agents consistently outperform one generalist agent working three times as long.**

- **Parallelism (3x throughput)** - Three agents building frontend, backend, and tests simultaneously.
- **Specialization (focused context)** - Each agent only sees the files it owns.
- **Isolation (safe execution)** - Git worktrees give each agent its own working directory. No merge conflicts while they work.
- **Compound learning** - An `AGENTS.md` file accumulates patterns and gotchas across sessions.

---

### Pattern 1: Subagents - focused delegation

**Subagents are the simplest multi-agent pattern and the one you should try first.**

Subagents use the Task tool to spawn specialized child agents from a parent orchestrator. The parent decomposes a task into pieces, spawns subagents for each piece, and manages the dependency graph manually.

Example: "Build a bookmarks manager called Link Shelf using Express and SQLite."

1. **Data Layer subagent** - builds `db.js` with schema and CRUD operations, writes `DATA.md` report when done
2. **Business Logic subagent** - builds `validation.js` with input rules, writes `LOGIC.md` report when done
3. **API Routes subagent** - reads both `DATA.md` and `LOGIC.md`, builds `server.js` with Express routes

**What subagents solve:** context isolation per agent, specialization, parallel execution for independent tasks, cost-neutral at roughly 220k tokens total.

**What is still missing:** the parent must manually manage the dependency graph. No peer messaging between agents. No shared task list.

---

### Pro-tip: Hierarchical subagents - teams of teams

**Don't stop at one level of delegation. Spawn feature leads that spawn their own specialists. This gives you 3x deeper decomposition without exploding anyone's context window.**

Instead of your orchestrator spawning six subagents, spawn two feature leads. Each feature lead then spawns its own two or three specialists. This mimics how real engineering organizations work.

---

### Pattern 2: Agent Teams - true parallel execution

**Agent Teams add the coordination primitives that subagents lack: a shared task list with dependency tracking, peer-to-peer messaging between teammates, and file locking to prevent conflicts.**

Enable it with:
```
export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1
```

Architecture:
1. **Team Lead** at the top - decomposes work, creates the task list, synthesizes results
2. **Shared Task List** in the middle - tasks with statuses (pending, in_progress, completed, blocked), dependency tracking, and file locking
3. **Teammates** at the bottom - each an independent Claude Code instance with its own context window

Teammates self-claim tasks from the shared list. They message each other directly - peer-to-peer, not through the lead. Press `Ctrl+T` at any time to toggle a visual overlay of the task list.

---

### Agent Teams: key takeaways

- **True parallelism with coordination** - The shared task list with dependency tracking ensures work happens in the right order.
- **Peer messaging prevents bottlenecks** - Teammates communicate directly. Backend tells Frontend the API contract without the lead as intermediary.
- **Plan approval for risky tasks** - Require teammates to write a plan before implementing.
- **Right-size your team** - 3-5 teammates is the sweet spot. Token costs scale linearly with team size.

---

### Pro-tips for Agent Teams: reliability

**Loop Guardrails + Reflection Step.** Every teammate gets a hard `MAX_ITERATIONS=8`. Before each retry, force a reflection prompt:

> "What failed? What specific change would fix it? Am I repeating the same approach?"

**Dedicated @reviewer Teammate.**
- **Model:** Claude Opus 4.6 (read-only)
- **Tools:** lint, test, security-scan only
- **Trigger:** auto on every TaskCompleted event
- **Ratio:** 1 reviewer per 3-4 builders

---

### Pattern 3: Orchestration at scale

The 2026 tool landscape breaks into three tiers:

**Tier 1: In-process subagents and teams** - Claude Code subagents and Agent Teams. Single terminal session, no extra tooling needed.

**Tier 2: Local orchestrators** - Your machine spawns multiple agents in isolated worktrees. Tools: Conductor, Vibe Kanban, Gastown, OpenClaw + Antfarm, Claude Squad, Antigravity, Cursor Background Agents.

**Tier 3: Cloud async agents** - Assign a task, close your laptop, return to a pull request. Tools: Claude Code Web, GitHub Copilot Coding Agent, Jules by Google, Codex Web by OpenAI.

---

### Tool spotlights

**Conductor by Melty Labs** - Runs multiple Claude Code and Codex agents in parallel, each in its own git worktree, with a visual dashboard and diff-first review UI. Free (pay API costs). macOS only. Sweet spot: 3-8 parallel features.

**Claude Code Web** - `claude.ai/code`. Completely browser-based, no terminal required. Connect GitHub repos, tasks run in Anthropic-managed cloud VMs. Teams (terminal) = working alongside agents; Web (browser) = delegating and walking away.

**GitHub Copilot Coding Agent** - Assign any GitHub issue to `@copilot`. Creates a draft PR in a GitHub Actions environment. Runs a self-review loop before tagging you.

**Jules by Google** - Powered by Gemini. Generates a plan you approve before any code is written. Features: audio changelogs, mid-task interruption. Auto-reads `AGENTS.md`.

**OpenAI Codex Web** - Each task runs in a separate sandboxed container. Verifiable evidence feature returns citations of terminal logs and test outputs for every task.

**Cursor Cloud Agents + Glass** - Glass makes agent management the primary surface; the traditional editor becomes secondary.

**Vibe Kanban** - Solves the "doomscrolling gap." Create task cards, drag to "In Progress," each gets its own worktree and branch. Supports Claude Code, Codex, Gemini CLI, Amp, and more. Cross-platform, free, BYOK.

---

### Pro-tips for scaling

**Multi-model routing:**
```
Planning       -> Gemini
Implementation -> Claude Opus or Sonnet
Review         -> dedicated security model
Tests          -> etc.
```

**Worktree lifecycle scripts:**
```bash
agent-spin <feature>   # create worktree + branch + start agent
agent-merge <feature>  # rebase + review + open PR
agent-clean            # remove finished worktrees
```

**Human-curated AGENTS.md only** - Research (Gloaguen et al., ETH Zurich) shows LLM-generated AGENTS.md files offer no benefit and can marginally reduce success rates (~3%) while increasing inference costs by over 20%. Developer-written context files provide a modest ~4% improvement. Never let an agent write to `AGENTS.md` directly.

Example structure:
```
## STYLE
- Use functional components with hooks
- Prefer named exports

## GOTCHAS
- SQLite requires WAL mode for concurrent reads
- Express middleware order matters for auth

## ARCH_DECISIONS
- All state in SQLite, no in-memory caches
- One Express router per feature module

## TEST_STRATEGY
- Integration tests over unit tests for API routes
- Use supertest for HTTP assertions
```

---

### Quality gates: trust but verify

**Plan approval:**
```
teammate >>> writes plan >>> lead review >>> approve/reject >>> implement
```

**Hooks:**
```
task done >>> hook runs npm test >>> pass? allow  |  fail? keep working
```

**AGENTS.md for compound learning** - Every agent reads it at session start, every session adds to it.

---

### The bottleneck has shifted

**The bottleneck is no longer generation. It's verification.** Agents can produce impressive output at incredible speed. Knowing with confidence whether that output is correct is the hard part.

Until verification infrastructure catches up with generation capabilities, human review isn't optional overhead. It's the safety system.

---

### The Ralph Loop and self-improving agents

**The Ralph Loop** - popularized by Geoffrey Huntley and Ryan Carson. The five-step cycle:

1. **Pick** - select the next task from `tasks.json`
2. **Implement** - make the change
3. **Validate** - run tests, types, lint
4. **Commit** - if checks pass, commit and update task status
5. **Reset** - clear the agent context and start fresh with the next task

Four channels of memory persist across resets: git commit history, a progress log, the task state file (`tasks.json`), and `AGENTS.md` as long-term semantic memory.

**Self-Reflection with REFLECTION.md proposals** - After every task, force the agent to write a REFLECTION.md: what surprised me, one pattern to add to AGENTS.md, one prompt improvement.

**Token Budgeting and Kill Criteria** - Set hard per-agent budgets: Frontend 180k tokens, Backend 280k tokens. At 85% of budget, auto-pause and notify the lead. If stuck 3+ iterations on the same error, kill and reassign.

**Beads / Persistent Memory (Gastown)** - Immutable, git-backed records of every decision and outcome. Agents query past beads through task graphs and a SQL-addressable data plane.

---

### The discipline: what makes this work

**The human bottleneck was a feature, not a bug.** At human pace, errors compound slowly and pain forces early correction. With an army of agents, small mistakes compound at a rate that outruns your ability to catch them.

**Delegate the tasks, not the judgment.**

Agents excel at: boilerplate, migrations, test scaffolding, exploring approaches you would never have time to try by hand.

Keep for yourself: architecture and API design, deciding what NOT to build, reviewing agent output with full system context.

Build fewer features, but the right ones. If you lose understanding of your own system, you have lost the ability to fix it, extend it, or even know when it's broken.

---

### Your spec is the leverage

**When you orchestrate fifty agents in parallel, vague thinking doesn't just slow you down - it multiplies.** The difference between mediocre output and exceptional output comes down almost entirely to the quality of your specification.

The spec isn't a prompt anymore. The spec is product thinking made explicit. This is why strong software engineers get more leverage from these tools than weak ones.

---

### The factory model

**You're no longer just writing code. You're building the factory that builds your software.**

The six-step production line:
1. **Plan** - Write specs with acceptance criteria.
2. **Spawn** - Create your team and assign agents.
3. **Monitor** - Watch progress and resolve blockers every 5-10 minutes. Don't hover.
4. **Verify** - Run tests, review code.
5. **Integrate** - Merge branches, resolve conflicts.
6. **Retro** - Update AGENTS.md with new patterns.

Practical tips:
- **Set WIP limits:** Don't run more agents than you can meaningfully review. 3-5 is the sweet spot.
- **Define kill criteria:** 3+ stuck iterations = stop and reassign.
- **Async check-ins:** Every 5-10 minutes. Let agents work autonomously.
- **One file, one owner:** Never let two agents edit the same file.

---

### 5 patterns to start today

1. **Subagents for decomposition** - Use the Task tool. Zero setup. Start here today.
2. **Agent Teams for parallelism** - Enable `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`. Lead + 3 teammates.
3. **Git worktrees for isolation** - Each agent gets its own worktree.
4. **Quality gates for trust** - Plan approval + hooks that run tests on task completion.
5. **AGENTS.md for compound learning** - Every session reads it, every session updates it.

---

## 🇨🇳 中文翻译

### 代码智能体管弦乐团——是什么让多智能体编程真正奏效

#### 2026年3月26日

我今天在 O'Reilly AI CodeCon 上发表了关于协调编程智能体的演讲。这场演讲涵盖了在真实软件工作流中协调 AI 编程智能体的各种模式格局——从生成你的第一个子智能体，到运行带有质量关卡的并行智能体团队，以确保一切可信可靠。这是我所展示内容的文字整理版，供任何希望将这些模式付诸实践的人参考。

---

### 我们正处于的这个时刻

**过去你与一个 AI 结对编程。现在你管理一支智能体团队。**

六个月前，大多数开发者在一个紧密的同步循环中与单个 AI 助手协作。你输入一个提示词，等待，审阅输出，给出反馈，然后重复。你的上限就是那一个上下文窗口所能容纳的一切。对话线程就是你的工作空间。

这个模式已经被取代了。今天，最高效的开发者正在协调多个异步运行的智能体——每个智能体拥有自己的上下文窗口、自己的文件作用域、自己负责的领域——而开发者则从更高处进行统筹调度。代码库变成了你的画布，而不再是一条对话线程。这是从"指挥者"（一位乐手，实时引导）到"编曲统筹者"（整个乐团，异步协调）的转变。

---

### AI 辅助编程的8个层级

**大多数开发者停滞在第3至4层。编排层从第6层开始，它所需要的技能与让你到达第5层的那些技能根本不同。**

Steve Yegge 最近概述了开发者与 AI 工具共同进化的八个层级，这是一个非常有用的框架，能帮你理解自己现在处于何处、将要走向何方。这场演讲覆盖了第5层到第8层。

---

### 转变：从指挥者到编曲统筹者

**指挥者模式给你一个智能体，同步运行，以你的上下文窗口作为硬性上限。编曲统筹者模式给你多个智能体，各自拥有独立的上下文窗口，异步工作，而你负责规划并定期检查。**

核心的思维模式转变，就像结对编程与管理一支团队之间的差异。在指挥者模式下，你实时引导单个 AI 智能体。它是同步的、顺序的，你的上下文窗口是一个硬性上限。适合这个模式的工具包括 Claude Code CLI 和 Cursor 编辑器内智能体模式。

在编曲统筹者模式下，你在协调整个乐团。多个智能体，每个都有自己的上下文窗口，异步工作。你规划任务，分配任务，并定期检查进度。适合这个模式的工具包括 Agent Teams、Conductor、Codex 和 Copilot Coding Agent。

就像管理一支真实的团队一样，你现在需要不同的技能：清晰的需求规格、工作分解，以及输出验证，而不再是自己亲手写代码。

---

### 单智能体的天花板

**每位开发者最终都会碰到单智能体的三堵墙：上下文过载、缺乏专业化，以及缺乏协调能力。子智能体解决了前两个问题。智能体团队解决了全部三个。**

**上下文过载。** 一个智能体只能持有如此多的信息。大型代码库会淹没单个上下文窗口。随着对话越来越长，你会丢失重要细节。

**缺乏专业化。** 一个智能体包办所有事情——数据层、API、UI、测试——是样样通样样松。一个只专注于处理数据层的智能体，写出的数据库代码会明显优于一个同时兼顾整个代码库的通才型智能体。

**缺乏协调能力。** 即使你生成了辅助智能体，它们也无法相互通信、共享任务列表或解决依赖关系。在没有协调原语的情况下，你添加的智能体越多，管理起来就越困难。

---

### 为什么要多智能体？

**并行性、专业化、隔离性和复合学习不是简单地叠加——而是相互放大。三个专注的智能体，表现始终优于一个工作三倍时长的通才型智能体。**

- **并行性（3倍吞吐量）** — 三个智能体同时构建前端、后端和测试。
- **专业化（聚焦的上下文）** — 每个智能体只看它所拥有的文件。一个只了解 `db.js` 的智能体，写出的数据库代码优于一个同时兼顾整个代码库的智能体。
- **隔离性（安全执行）** — Git worktree 为每个智能体提供独立的工作目录。它们工作时不会产生合并冲突。
- **复合学习** — 一个 `AGENTS.md` 文件在多个会话中积累模式和注意事项，使每次会话都让下一次变得更好。

---

### 模式一：子智能体——聚焦式委派

**子智能体是最简单的多智能体模式，也是你应该最先尝试的模式。**

子智能体使用 Task 工具，从父级编排者那里生成专业化的子智能体。父级将任务分解为若干部分，为每个部分生成子智能体，并手动管理依赖关系图。

具体例子："使用 Express 和 SQLite 构建一个名为 Link Shelf 的书签管理器。"

1. **数据层子智能体** — 构建带有模式和 CRUD 操作的 `db.js`，完成后写入 `DATA.md` 报告
2. **业务逻辑子智能体** — 构建带有输入规则的 `validation.js`，完成后写入 `LOGIC.md` 报告
3. **API 路由子智能体** — 读取 `DATA.md` 和 `LOGIC.md`，构建带有 Express 路由的 `server.js`

**子智能体解决了什么：** 每个智能体的上下文隔离、专业化、独立任务的并行执行，成本中性，总计约22万个 token。

**仍然缺少什么：** 父级必须手动管理依赖关系图。智能体之间没有点对点消息传递。没有共享任务列表。如果对文件作用域不够严谨，两个智能体可能会写入同一个文件。

---

### 专业技巧：层级式子智能体——团队的团队

**不要止步于一层委派。生成功能负责人，让他们再生成自己的专业人员。这能带来3倍更深的分解深度，而不会让任何人的上下文窗口爆炸。**

不要让你的编排者生成六个子智能体，而是生成两个功能负责人。每个功能负责人再自行生成两到三个专家。父级编排者只与两个智能体交互，保持其上下文干净整洁。这模仿了真实工程组织的运作方式。

---

### 模式二：智能体团队——真正的并行执行

**智能体团队添加了子智能体所缺乏的协调原语：带有依赖追踪的共享任务列表、团队成员之间的点对点消息传递，以及防止冲突的文件锁。**

启用方式：
```
export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1
```

架构分为三层：
1. **团队负责人**位于顶层——分解工作，创建任务列表，综合汇总结果
2. **共享任务列表**位于中层——任务带有状态标记（待处理、进行中、已完成、已阻塞），支持依赖追踪和文件锁
3. **团队成员**位于底层——每个都是独立的 Claude Code 实例，拥有自己的上下文窗口，运行在 tmux 分屏窗格中

团队成员从共享列表中自行认领任务。他们直接互相发送消息——点对点，不经过负责人中转。随时按 `Ctrl+T` 可以切换显示任务列表的可视化覆盖层。

---

### 智能体团队：机制原理

**共享任务列表**为每个任务赋予状态：待处理、进行中、已完成或已阻塞。当后端团队成员将搜索 API 标记为已完成时，已阻塞的测试编写任务自动变为待处理状态。文件锁防止两个团队成员同时编辑同一个文件。

**点对点消息传递**是另一个关键要素。后端智能体直接告诉前端智能体 API 契约。这不经过负责人中转，防止负责人成为协调瓶颈。

---

### 智能体团队：核心要点

- **带协调的真正并行** — 带依赖追踪的共享任务列表确保工作以正确的顺序进行。
- **点对点消息传递防止瓶颈** — 团队成员直接通信，无需负责人作为中间人。
- **对高风险任务要求计划审批** — 在代码存在之前就能发现架构问题。
- **合理调整团队规模** — 3到5个团队成员是最佳甜蜜点。Token 成本随团队规模线性增长。

---

### 智能体团队专业技巧：可靠性

**循环护栏 + 反思步骤。** 每个团队成员都有一个硬性的 `MAX_ITERATIONS=8` 限制。在每次重试之前，强制执行一个反思提示词：

> "什么失败了？什么具体的改变能修复它？我是否在重复同样的方法？"

**专属 @reviewer 团队成员：**
- **模型：** Claude Opus 4.6（只读）
- **工具：** 仅限 lint、test、security-scan
- **触发时机：** 每次 TaskCompleted 事件自动触发
- **比例：** 每3到4个构建者配备1个审阅者

---

### 模式三：大规模编排

**第一层：进程内子智能体和团队** — Claude Code 子智能体和智能体团队。单个终端会话，无需额外工具。

**第二层：本地编排器** — 你的机器在隔离的 worktree 中生成多个智能体。工具：Conductor、Vibe Kanban、Gastown、OpenClaw + Antfarm、Claude Squad、Antigravity、Cursor Background Agents。

**第三层：云端异步智能体** — 分配任务，合上笔记本，回来时就有 PR。工具：Claude Code Web、GitHub Copilot Coding Agent、Jules by Google、Codex Web by OpenAI。

2026年的大多数开发者将同时使用全部三个层级——第一层用于交互式工作，第二层用于并行冲刺，第三层用于在夜间清空任务积压。

---

### 工具聚焦

**Conductor by Melty Labs** — 在每个独立的 git worktree 中并行运行多个 Claude Code 和 Codex 智能体，配有可视化仪表板和以差异为核心的审阅 UI。免费（只需支付 API 成本）。仅支持 macOS。最佳使用场景是在同一代码仓库上并行开发3到8个功能。

**Claude Code Web** — `claude.ai/code`，完全基于浏览器，无需终端。连接 GitHub 仓库，任务在 Anthropic 管理的云端虚拟机中运行。核心思维模式：Teams（终端）= 与智能体并肩工作；Web（浏览器）= 委派任务然后走开。

**GitHub Copilot 编程智能体** — 将任何 GitHub Issue 分配给 `@copilot`，它会在 GitHub Actions 环境中工作并创建草稿 PR。在标记你之前会运行自我审阅循环。

**Jules by Google** — Gemini 驱动。生成计划供你审批后再写任何代码。特色功能：音频变更日志、任务中途打断、零配置自动读取 `AGENTS.md`。

**OpenAI Codex Web** — 每个任务在独立沙箱容器中运行。可验证证据功能返回终端日志和测试输出的引用，让你能够精确审计发生了什么。

**Cursor Cloud Agents + Glass** — Glass 将智能体管理作为主要界面，传统编辑器变成了你需要时才去使用的东西。

**Vibe Kanban** — 解决"末日滚动空档"（智能体工作时你无事可做的2到5分钟）。创建任务卡片，拖动到"进行中"，每个任务都有自己的 worktree 和分支。跨平台，免费，自带密钥。

---

### 大规模使用的专业技巧

**多模型路由：**
```
规划       -> Gemini（较便宜）
实施       -> Claude Opus 或 Sonnet
审阅       -> 专用安全模型
测试       -> 等等
```

**Worktree 生命周期脚本（约12行 bash）：**
```bash
agent-spin <feature>   # 创建 worktree + 分支 + 启动智能体
agent-merge <feature>  # 变基 + 审阅 + 开启 PR
agent-clean            # 删除已完成的 worktree
```

**只使用人工策划的 AGENTS.md** — 苏黎世联邦理工学院研究（Gloaguen 等人）表明，LLM 生成的 AGENTS.md 无益处，且会轻微降低成功率（约3%），同时使推理成本增加超过20%。人工编写则带来约4%的提升。永远不要让智能体直接写入 `AGENTS.md`。

---

### 质量关卡：信任但要验证

**计划审批：**
```
团队成员 >>> 写出计划 >>> 负责人审阅 >>> 批准/拒绝 >>> 实施
```

**Hooks（自动化检查）：**
```
任务完成 >>> hook 运行 npm test >>> 通过？允许 | 失败？继续工作
```

**AGENTS.md 实现复合学习** — 每个智能体在会话开始时读取它，每次会话都向它添加内容。第一次会话学到了一个测试模式，AGENTS.md 被更新，第二次会话就避免了同样的错误。

---

### 瓶颈已经转移

**瓶颈不再是生成。它是验证。** 智能体能以惊人的速度产出令人印象深刻的输出。真正难的部分是有把握地知道那些输出是否正确。

在变更之前通过的测试，不能保证它们会捕捉到因变更而引入的回归问题。智能体可以写出技术上有效但遗漏了关键边界情况的测试。当四十个智能体同时遭遇同一个不稳定的测试时，偶发问题就会成为系统性阻碍。

在验证基础设施跟上生成能力之前，人工审阅不是可选的额外开销。它是安全系统。

---

### Ralph 循环与自我改进的智能体

**Ralph 循环**（由 Geoffrey Huntley 和 Ryan Carson 推广）五步循环：

1. **选取** — 从 `tasks.json` 中选择下一个任务
2. **实施** — 进行变更
3. **验证** — 运行测试、类型检查、lint
4. **提交** — 如果检查通过，提交并更新任务状态
5. **重置** — 清除智能体上下文，从下一个任务重新开始

关键洞察：通过每次迭代都重置，智能体避免了积累混乱。小型有界的任务比一个庞大的提示词产生更干净的代码，幻觉也更少。

跨重置持久存在的四个记忆通道：git 提交历史、进度日志、任务状态文件（`tasks.json`）、`AGENTS.md` 长期语义记忆。

**通过 REFLECTION.md 提案进行自我反思** — 每次任务完成后，强制智能体写一份 REFLECTION.md：什么让我感到意外，一个要添加到 AGENTS.md 的模式，一个提示词改进建议。

**Token 预算与终止标准** — 前端18万 token，后端28万 token。在预算的85%时自动暂停。连续卡死3次以上，终止并分配给新的智能体。

**珠子/持久记忆（Gastown）** — 不可变的、以 git 为后端的每个决策和结果的记录，通过任务图和 SQL 可寻址数据平面查询——结构化的、可查询的机构记忆，远超扁平的 markdown 文件。

---

### 自律精神：是什么让这一切奏效

**人类瓶颈曾经是一个特性，而非缺陷。** 以人类的速度，错误缓慢积累，痛苦迫使你及早纠正。有了一支智能体大军，小错误以超出你追赶能力的速度复合叠加。

当你不再处于循环之中，你感受不到痛苦，直到为时已晚。这就是为什么每一个质量关卡都至关重要。

**委派任务，而非判断力：**

智能体擅长：样板代码、迁移脚本、测试脚手架、探索你永远没时间手动尝试的方法。

为自己保留的：架构和 API 设计（智能体会乐此不疲地将企业级模式照搬到你的初创公司里）、决定不构建什么（说"不"是智能体不具备的功能）、带有完整系统上下文的审阅（智能体永远只有局部视角）。

构建更少的功能，但要构建正确的功能。代码生成的速度是一曲塞壬之歌。慢下来足够多，以维持理解力。

---

### 你的规格说明书就是杠杆

**当你并行编排五十个智能体时，模糊的思考不只是拖慢你的速度——它会成倍放大。** 一份模糊的规格说明书会在整个智能体集群中放大错误。一份精确的规格说明书——具有清晰的架构、集成边界、边界情况和不变量——会在所有地方放大为精确的实现。

规格说明书不再只是一个提示词。规格说明书是被明确表达出来的产品思考。这就是为什么强大的软件工程师从这些工具中获得更多杠杆，而弱的工程师则获得更少。打字写代码的机械性工作正在被自动化。理解系统的认知工作正在被放大到一整支自主工作者大军的规模。

---

### 工厂模型

**你不再只是在写代码。你在构建构建你软件的那座工厂。** 一座工厂有质量控制，有流程文档，有需要精确指定的输入，当环境不稳定时会停转——所有这些特性都直接映射到了智能体化的软件开发上。

六步生产线：
1. **规划** — 写带有验收标准的规格说明书。
2. **生成** — 创建你的团队并分配智能体。
3. **监控** — 每5到10分钟观察进度并解决阻碍。不要一直盯着。
4. **验证** — 运行测试，审阅代码。验证是瓶颈，不是生成。
5. **集成** — 合并分支，解决冲突。
6. **复盘** — 用新模式更新 AGENTS.md。复合学习。

实用建议：
- **设置在制品限制：** 3到5个是最佳甜蜜点。
- **定义终止标准：** 3次以上卡死迭代 = 停止并重新分配。
- **异步检查：** 每5到10分钟。让智能体自主工作。
- **一个文件，一个所有者：** 永远不要让两个智能体编辑同一个文件。

---

### 今天就开始的5个模式

1. **用子智能体进行分解** — 使用 Task 工具。零配置。今天就开始。
2. **用智能体团队实现并行** — 启用 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`。负责人 + 3个团队成员。
3. **用 Git worktree 实现隔离** — 每个智能体有自己的 worktree。没有合并冲突。
4. **用质量关卡建立信任** — 计划审批 + 在任务完成时运行测试的 hooks。
5. **用 AGENTS.md 实现复合学习** — 每次会话读取它，每次会话更新它。

---

## 📝 总结

### 核心主题

《代码智能体管弦乐团》是 Addy Osmani 于2026年3月在 O'Reilly AI CodeCon 上的演讲整理，核心主题是：**如何从"指挥一个 AI"升级为"编排一支 AI 团队"**，并系统性地讲解了让多智能体编程真正奏效所需的模式、工具和自律精神。

---

### 三个递进的核心模式

| 模式 | 特点 | 适用场景 |
|---|---|---|
| **子智能体** | 父级手动管理依赖图，并行运行独立任务 | 简单分解，零配置入门 |
| **智能体团队** | 共享任务列表 + 点对点消息 + 文件锁 | 真正并行，有协调需求 |
| **大规模编排工具（三层）** | Conductor/Jules/Codex Web 等工具栈 | 5个以上智能体，多仓库，云端异步 |

---

### 5个关键洞察

**1. 瓶颈已从"生成"转移到"验证"**
智能体能快速产出大量代码，但判断输出是否正确才是真正的难题。人工审阅不是开销，而是安全系统。

**2. 规格说明书是唯一杠杆**
50个并行智能体会将模糊需求放大为50种错误方向；精确的规格说明书才能带来精确的实现。强工程师因此获得更多收益，而非更少。

**3. AGENTS.md 必须人工策划**
ETH 苏黎世研究表明，AI 自动生成的 AGENTS.md 不但无益，反而会轻微降低成功率并使推理成本增加20%以上。人工编写则带来约4%的提升。

**4. 质量关卡不是可选项**
计划审批、lifecycle hooks、token 预算、Ralph 循环的复盘机制，是防止"以智能体速度将自己编程进死角"的唯一防线。人类瓶颈曾经是特性而非缺陷——移除它之后必须用系统性护栏替代。

**5. 委派任务，保留判断力**
让智能体做样板代码、迁移、测试脚手架；为自己保留架构设计、决定"不做什么"，以及带有全局上下文的审阅。代码生成的速度是一曲塞壬之歌——慢下来以维持对系统的理解。

---

### 今天可以立刻执行的5步

1. 用 Task 工具生成子智能体进行任务分解（零配置）
2. 启用 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` 尝试智能体团队
3. 为每个智能体配置独立的 git worktree
4. 添加计划审批流程和 TaskCompleted hooks
5. 建立并持续维护人工策划的 `AGENTS.md`
