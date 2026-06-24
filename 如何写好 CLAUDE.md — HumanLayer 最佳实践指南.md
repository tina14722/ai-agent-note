# 如何写好 CLAUDE.md — HumanLayer 最佳实践指南

> 来源：https://www.humanlayer.dev/blog/writing-a-good-claude-md
> 作者：Kyle · 2025年11月25日
> 标签：#agents #claudecode #best-practices

---

## 一、总结

| 核心要点 | 说明 |
|----------|------|
| **CLAUDE.md 是什么** | 唯一默认进入每次 Claude Code 会话的文件，相当于代码库的"入职手册" |
| **LLM 无状态** | 每次会话 Claude 对代码库一无所知，必须靠 CLAUDE.md 传递关键信息 |
| **Claude 会忽略它** | Claude 内部有指令：上下文与任务不相关时直接忽略，因此内容必须普遍适用 |
| **少即是多** | 前沿模型可靠遵循约 150-200 条指令，Claude Code 系统 prompt 已占 ~50 条，留给你的不多 |
| **控制在 300 行内** | 越短越好，HumanLayer 自己的根文件不超过 60 行 |
| **渐进式披露** | 把特定任务文档拆到 `agent_docs/` 子目录，CLAUDE.md 只放指针，不放内容 |
| **不要当 linter 用** | 风格规范用 linter/formatter 解决，不要写进 CLAUDE.md |
| **不要用 /init 自动生成** | CLAUDE.md 是最高杠杆点，每一行都要认真手写 |

**三件事写进 CLAUDE.md：**
- **WHY**：项目是做什么的
- **WHAT**：技术栈、项目结构、架构
- **HOW**：构建方式、测试方式、工作流工具偏好

---

## 二、原文（English）

### Writing a good CLAUDE.md

*Kyle · November 25, 2025 · < 10 min read*
*Tags: #agents #claudecode #best-practices*

*Note: this post is also applicable to `AGENTS.md`, the open-source equivalent of `CLAUDE.md` for agents and harnesses like OpenCode, Zed, Cursor and Codex.*

---

### Principle: LLMs are (mostly) stateless

"LLMs are stateless functions. Their weights are frozen by the time they're used for inference, so they don't learn over time." The only knowledge a model possesses regarding your codebase consists of the tokens provided to it.

Coding agent tools like Claude Code require explicit memory management. The `CLAUDE.md` file "is the only file that by default goes into every single conversation you have with the agent."

**Three important implications:**

1. Coding agents have no codebase knowledge at session start
2. Critical information must be communicated with each new session
3. `CLAUDE.md` is the standard mechanism for this communication

---

### `CLAUDE.md` onboards Claude to your codebase

Since Claude lacks codebase familiarity at each session's beginning, use `CLAUDE.md` to provide comprehensive onboarding covering:

- **WHAT**: Describe your technology stack, project structure, and overall codebase architecture. Provide a mental map, especially for monorepos. Document individual apps, shared packages, and their respective purposes
- **WHY**: Explain the project's purpose and functionality across different repository components
- **HOW**: Detail your preferred workflows and tools. Include information necessary for meaningful work—build system preferences (bun vs node), verification methods, testing approaches, and compilation procedures

The presentation method matters significantly. Avoid cramming every conceivable command into `CLAUDE.md`—this produces suboptimal results.

---

### Claude often ignores `CLAUDE.md`

Regardless of model selection, Claude frequently disregards `CLAUDE.md` contents.

Investigation via logging proxy (using `ANTHROPIC_BASE_URL`) reveals that Claude Code includes this system reminder: "IMPORTANT: this context may or may not be relevant to your tasks. You should not respond to this context unless it is highly relevant to your task."

Consequently, "Claude will ignore the contents of your `CLAUDE.md` if it decides that it is not relevant to its current task." Non-universally-applicable information increases the likelihood of instructions being ignored.

**Why this design?** The Claude Code team likely discovered that instructing Claude to disregard low-relevance content improved outcomes. Many `CLAUDE.md` files contain broadly-inapplicable instructions that users append as behavioral "hotfixes."

---

### Creating a good `CLAUDE.md` file

These recommendations follow context engineering best practices. Results vary by setup; understanding when and why to break rules matters.

#### Less (instructions) is more

Resist the urge to include every possible command and style guideline. Research indicates:

1. "Frontier thinking LLMs can follow ~ 150-200 instructions with reasonable consistency." Smaller models manage fewer; non-thinking models perform worse than thinking variants
2. Smaller models degrade significantly faster—exhibiting exponential performance decay versus frontier models' linear decay
3. "LLMs bias towards instructions that are on the peripheries of the prompt"—system messages, `CLAUDE.md`, and recent user messages
4. "As instruction count increases, instruction-following quality decreases uniformly"

Claude Code's system prompt contains approximately 50 individual instructions—nearly one-third of a frontier model's reliable instruction capacity. Your `CLAUDE.md` should contain only universally applicable instructions.

#### `CLAUDE.md` file length & applicability

Performance improves when context remains "full of focused, relevant context including examples, related files, tool calls, and tool results."

Since `CLAUDE.md` enters every session, maximize universal applicability. Avoid task-specific information—such as database schema guidance—that distracts during unrelated work.

General consensus suggests `CLAUDE.md` remain under 300 lines, ideally shorter. HumanLayer's root file contains fewer than 60 lines.

#### Progressive Disclosure

Concise comprehensive `CLAUDE.md` files prove challenging in larger projects. Apply progressive disclosure: store task-specific instructions in separate markdown files with descriptive names.

Example structure:
```
agent_docs/
├── building_the_project.md
├── running_tests.md
├── code_conventions.md
├── service_architecture.md
├── database_schema.md
└── service_communication_patterns.md
```

Include file listings with brief descriptions in `CLAUDE.md`, instructing Claude to identify and read relevant files before commencing work, or request approval first.

"Prefer pointers to copies." Use `file:line` references pointing to authoritative sources rather than including code snippets that rapidly become outdated.

This concept mirrors Claude Skills functionality, though skills emphasize tool use over instructions.

---

### Claude is (not) an expensive linter

A common `CLAUDE.md` mistake involves including code style guidelines. "Never send an LLM to do a linter's job." LLMs prove comparatively expensive and slow versus traditional linters and formatters—"you should always use deterministic tools whenever you can."

Style guidelines introduce unnecessary instructions and irrelevant code snippets, degrading performance and consuming context window space.

"LLMs are in-context learners!" Agents typically adopt existing patterns and conventions when exposed to codebase examples or research documentation, without explicit instruction.

Consider establishing a Claude Code `Stop` hook executing formatters and linters, presenting errors to Claude for correction. Alternatively, create a Slash Command containing guidelines, pointing Claude toward version control changes or `git status`. This separates implementation from formatting concerns, yielding superior results.

**Bonus:** Use auto-fixing linters like Biome, carefully tuning rules for maximum safe coverage.

---

### Don't use `/init` or auto-generate your `CLAUDE.md`

Both Claude Code and OpenCode-based harnesses offer auto-generation capabilities.

"Because `CLAUDE.md` goes into every single session with Claude code, it is one of the highest leverage points of the harness—for better or for worse, depending on how you use it."

"A bad line of an implementation plan has the potential to create a lot of bad lines of code." `CLAUDE.md` affects every workflow phase and artifact. Carefully consider each line's necessity and quality.

---

### In Conclusion

1. `CLAUDE.md` onboards Claude to your codebase, establishing project **WHY**, **WHAT**, and **HOW**
2. Minimize instructions—include only those reasonably necessary
3. Maintain concise, universally applicable content
4. Employ progressive disclosure—guide Claude toward information discovery rather than exhaustive context delivery
5. Claude isn't a linter—use appropriate tools, Hooks, and Slash Commands instead
6. **`CLAUDE.md` represents the harness's highest leverage point**, so avoid automation and craft contents deliberately

---

## 三、中文翻译

### 如何写好一个 CLAUDE.md

*作者：Kyle · 2025年11月25日 · 阅读时间不足10分钟*
*标签：#agents #claudecode #best-practices*

*注：本文同样适用于 `AGENTS.md`——它是 `CLAUDE.md` 的开源等价物，适用于 OpenCode、Zed、Cursor 和 Codex 等 Agent 和运行框架。*

---

### 原则：LLM（大语言模型）在大多数情况下是无状态的

"LLM 是无状态函数。它们的权重在用于推理时已经固化，因此不会随时间学习。"模型对你的代码库所掌握的知识，仅限于传递给它的那些 token。

Claude Code 这类编程 Agent 工具需要显式的记忆管理。`CLAUDE.md` 文件"是唯一一个默认会进入你与 Agent 每次对话的文件。"

**三个重要含义：**

1. 编程 Agent 在每次会话开始时对代码库一无所知
2. 关键信息必须在每次新会话中明确传达
3. `CLAUDE.md` 是实现这一传达的标准机制

---

### `CLAUDE.md` 是带 Claude 熟悉你代码库的入职手册

由于 Claude 在每次会话开始时都不了解代码库，请使用 `CLAUDE.md` 提供全面的入职信息，涵盖以下内容：

- **是什么（WHAT）**：描述你的技术栈、项目结构和整体代码库架构。提供一张脑图，对于 monorepo（单一仓库）尤为重要。记录各个应用、共享包及其各自的用途。
- **为什么（WHY）**：解释项目的目的，以及仓库各部分的功能。
- **怎么做（HOW）**：详细说明你偏好的工作流和工具。包括有效工作所需的信息——构建系统偏好（bun 还是 node）、验证方法、测试方式以及编译流程。

呈现方式至关重要。不要把所有能想到的命令都塞进 `CLAUDE.md`——这样做只会产生糟糕的结果。

---

### Claude 经常会忽略 `CLAUDE.md`

无论选择哪个模型，Claude 都经常无视 `CLAUDE.md` 的内容。

通过日志代理（使用 `ANTHROPIC_BASE_URL`）进行调查后发现，Claude Code 包含了这样一条系统提示："重要提示：此上下文可能与你的任务相关，也可能无关。除非与当前任务高度相关，否则你不应回应此上下文。"

因此，"如果 Claude 认为 `CLAUDE.md` 的内容与当前任务无关，它就会忽略其中的内容。"那些并非普遍适用的信息，会增加指令被忽略的可能性。

**为什么这样设计？** Claude Code 团队可能发现，指示 Claude 忽略低相关度的内容能改善结果。很多 `CLAUDE.md` 文件中充斥着大量适用范围有限的指令，这些指令往往是用户为了纠正行为而临时添加的"补丁"。

---

### 如何创建一个好的 `CLAUDE.md` 文件

以下建议遵循上下文工程（context engineering）的最佳实践。结果因配置而异；理解何时以及为何打破规则同样重要。

#### 少即是多（指令越少越好）

克制住把所有可能的命令和风格规范都塞进去的冲动。研究表明：

1. "前沿思维型 LLM 能以较合理的一致性遵循约 150-200 条指令。"较小的模型能处理的更少；非思维型模型的表现比思维型更差。
2. 较小的模型性能退化的速度明显更快——表现为指数级衰减，而前沿模型则是线性衰减。
3. "LLM 倾向于偏重位于 prompt 两端的指令"——即系统消息、`CLAUDE.md` 以及最近的用户消息。
4. "随着指令数量增加，指令遵循质量会均匀下降。"

Claude Code 的系统 prompt 包含约 50 条独立指令——几乎占据了前沿模型可靠指令容量的三分之一。你的 `CLAUDE.md` 应该只包含普遍适用的指令。

#### `CLAUDE.md` 文件的长度与适用范围

当上下文"充满聚焦、相关的内容，包括示例、相关文件、工具调用和工具结果"时，性能会得到改善。

由于 `CLAUDE.md` 会进入每一次会话，应尽量使其内容普遍适用。避免加入特定任务的信息——例如数据库 schema 说明——这类内容在处理不相关任务时只会造成干扰。

普遍的共识是 `CLAUDE.md` 应控制在 300 行以内，越短越好。HumanLayer 的根目录文件不超过 60 行。

#### 渐进式披露（Progressive Disclosure）

在较大的项目中，想写出简洁又全面的 `CLAUDE.md` 很有挑战性。可以应用渐进式披露策略：将特定任务的指令存放在单独的、有描述性名称的 Markdown 文件中。

示例结构：
```
agent_docs/
├── building_the_project.md       （构建项目）
├── running_tests.md              （运行测试）
├── code_conventions.md           （代码规范）
├── service_architecture.md       （服务架构）
├── database_schema.md            （数据库结构）
└── service_communication_patterns.md  （服务通信模式）
```

在 `CLAUDE.md` 中列出这些文件并附上简短说明，指示 Claude 在开始工作前识别并阅读相关文件，或先请求批准。

"优先使用指针，而非副本。"使用 `文件:行号` 的方式指向权威来源，而不是直接粘贴代码片段——那些片段很快就会过时。

这个概念与 Claude Skills 的功能类似，尽管 Skills 更侧重工具使用而非指令。

---

### Claude 不是（也不应该是）一个昂贵的代码检查工具

`CLAUDE.md` 中常见的一个错误是包含代码风格规范。"永远不要让 LLM 去做 linter 该做的事。"与传统 linter 和格式化工具相比，LLM 既贵又慢——"凡是能用确定性工具的地方，就应该用确定性工具。"

风格规范会引入不必要的指令和不相关的代码片段，降低性能并占用上下文窗口空间。

"LLM 是上下文学习者！"当 Agent 接触到代码库示例或研究文档时，通常会自动采用已有的模式和规范，无需明确指令。

可以考虑建立一个 Claude Code 的 `Stop` 钩子（hook），在停止时执行格式化工具和 linter，将报错信息呈现给 Claude 让其修正。或者创建一个包含规范说明的斜线命令（Slash Command），引导 Claude 查看版本控制的变更或 `git status`。这样将实现与格式化分离，能产生更好的结果。

**额外建议：** 使用像 Biome 这样带自动修复功能的 linter，仔细调整规则以实现最大程度的安全覆盖。

---

### 不要使用 `/init` 或自动生成你的 `CLAUDE.md`

Claude Code 和基于 OpenCode 的运行框架都提供自动生成功能。

"由于 `CLAUDE.md` 会进入 Claude Code 的每一次会话，它是整个运行框架中杠杆作用最高的一个点——好坏都取决于你如何使用它。"

"一行糟糕的实现计划，有可能带来大量糟糕的代码行。"`CLAUDE.md` 影响着每个工作流阶段和每一个产出物。请仔细思考每一行是否必要，以及质量是否过关。

---

### 总结

1. `CLAUDE.md` 是带 Claude 熟悉你代码库的入职手册，建立项目的**为什么（WHY）**、**是什么（WHAT）** 和**怎么做（HOW）**
2. 尽量减少指令——只保留合理必要的内容
3. 保持简洁，内容应普遍适用
4. 采用渐进式披露——引导 Claude 主动发现信息，而不是一次性喂给它所有上下文
5. Claude 不是 linter——请使用合适的工具、Hooks 和斜线命令来代替
6. **`CLAUDE.md` 是运行框架中杠杆作用最高的一个点**，因此不要依赖自动化生成，要认真打磨其中的每一行内容
