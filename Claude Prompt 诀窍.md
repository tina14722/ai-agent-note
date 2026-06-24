# Claude Prompt 诀窍速查表

> 来源：Anthropic Prompt Engineering Interactive Tutorial（Chapters 1–9）
> 扩展版（含 prompt 示例）→ [[Claude Prompt 诀窍（扩展版）]]

---

## Chapter 1 — 基本 Prompt 结构

| 知识点 | 说明 |
|---|---|
| Messages API 基本格式 | 必须有 `role: user` + `content` 字段 |
| System prompt | 在 `system=` 参数里写，不算 user 消息 |
| user / assistant 必须交替 | 不能连续两条 user 消息，会报错 |
| `max_tokens` | 控制输出最大长度，不是"一定会输出这么多" |
| 输入 token 数固定 | 同一个 prompt 字符串，每次 token 数完全相同 |
| 输出 token 数不固定 | temperature > 0 时，每次输出长度可能不同 |

---

## Chapter 2 — 清晰直接

| 知识点 | 说明 |
|---|---|
| 直接说你要什么 | Claude 不会猜你的意图，含糊的指令会得到含糊的答案 |
| 跳过废话前言 | 加 "Skip the preamble" 让 Claude 直接输出内容 |
| 强迫给出明确答案 | 加 "if you absolutely had to pick one" 让 Claude 不模糊 |
| 指定输出长度 | "用一句话回答" / "列出3点" 比不说更好 |

---

## Chapter 3 — 角色提示（Role Prompting）

| 知识点 | 说明 |
|---|---|
| 用 system prompt 赋予角色 | `"You are an expert in..."` 能提升回答质量和风格 |
| 角色影响语气和深度 | 同样的问题，"你是猫"和"你是逻辑机器人"回答差异明显 |
| 角色 + 任务结合最有效 | 单独说角色不如同时说清楚任务 |
| 角色提升推理准确性 | "You are a logic bot" 能让 Claude 在逻辑题上表现更好 |

---

## Chapter 4 — 分离数据与指令

| 知识点 | 说明 |
|---|---|
| 用 XML 标签隔离变量内容 | `<email>{email}</email>` 让 Claude 明确知道哪部分是"数据" |
| XML 标签防止注入 | 用户输入的内容里如果有指令，标签能降低被执行的风险 |
| f-string 模板化 prompt | `PROMPT.format(email=email)` 复用同一个模板 |
| 标签名自己起 | `<document>` / `<context>` / `<sentences>` 都可以，语义清晰即可 |
| 多个变量用不同标签 | 多段内容各自包一对标签，不要混在一起 |

---

## Chapter 5 — 格式化输出 & 替 Claude 说话

| 知识点 | 说明 |
|---|---|
| 明确要求输出格式 | "用 JSON 格式" / "放进 `<haiku>` 标签" 要直接说 |
| Prefill（预填）控制格式 | 在 assistant 消息里预填开头，Claude 会顺着写下去 |
| 预填 `{` 得到 JSON | Claude 看到 `{` 开头会直接输出合法 JSON |
| 预填 XML 标签得到 XML | 预填 `<haiku>` Claude 会补全内容并加上闭合标签 |
| `stop_sequences` 截断输出 | 设置 `stop_sequences=["</answer>"]`，Claude 到这里自动停止 |
| 不想要 markdown 就说 | "不要使用 markdown，只输出纯文本" |

---

## Chapter 6 — 预认知（让 Claude 先思考）

| 场景 | 做法 |
|---|---|
| 有歧义 / 反讽的判断 | 让 Claude 先列正反论据 `<positive-argument>` / `<negative-argument>`，再给结论 |
| 需要事实推理（如找出生年份） | 让 Claude 先在 `<brainstorm>` 里头脑风暴，再回答 |
| 需要程序提取结果 | 让 Claude 把答案包在 XML 标签里，如 `<answer>B</answer>` |
| 任何复杂判断 | 明确列出思考步骤，不要期待 Claude 自己想到 |
| 两个选项顺序有影响 | Claude 更倾向选第二个选项；让它先思考可以削弱这个偏差 |
| 思考必须写出来 | 不能只说"先想想再回答"但要求只输出答案——没有输出的思考不算数 |

---

## Chapter 7 — Few-Shot Prompting（给例子）

| 知识点 | 说明 |
|---|---|
| 给例子比描述更有效 | 展示你想要的输出，比用语言描述快得多 |
| "shots" = 示例数量 | zero-shot = 无例子；few-shot = 几个例子；one-shot = 一个例子 |
| 例子同时控制内容和格式 | Claude 会同时模仿例子的风格、语气、结构 |
| 用 `<examples>` 标签包裹 | 把示例和真实输入明确分开 |
| 示例格式要与期望输出一致 | Claude 会完全照抄例子的输出格式 |
| prefill 配合 few-shot | 用预填引导 Claude 从正确位置开始续写 |

---

## Chapter 8 — 避免幻觉

| 知识点 | 说明 |
|---|---|
| Claude 幻觉的根源 | Claude 想帮忙，所以在不确定时也会"编"答案 |
| 给 Claude "退路" | 加 "Only answer if you know with certainty" 让它可以说不知道 |
| 先找引文再作答 | 让 Claude 先 quote 文档原文，再基于引文回答，减少臆造 |
| 降低 temperature | temperature=0 时输出最一致，幻觉风险相对更低 |
| 多种技术组合使用 | 幻觉没有单一解法，综合运用已学的所有技巧 |

---

## Chapter 9 — 复杂 Prompt 从零构建

| 知识点 | 说明 |
|---|---|
| 推荐的复杂 prompt 结构 | 角色 → 语气/风格 → 任务描述 → 规则 → 示例 → 变量内容 → 输出格式 → prefill |
| 顺序对部分元素有影响 | 变量内容和输出格式通常放最后；角色和任务放最前 |
| 先复杂后精简 | 先把所有元素都写上，跑通了再逐步删掉不必要的部分 |
| prompt 工程是科学试错 | 没有唯一正确答案，要建立测试用例反复实验 |
| 不是所有 prompt 都需要全部元素 | 简单任务不需要套完整模板 |
| 内容/问题放在 prompt 底部 | 先给 context，再提问——这样 Claude 读完背景再作答 |

---

## 通用原则速查

## Appendix 10.1 — Prompt 链（Chaining Prompts）

| 知识点 | 说明 |
|---|---|
| 写作就是改写 | Claude 被要求再检查一遍时，往往能纠正自己的错误 |
| 把上一轮回答传回给 Claude | 将 first_response 放进 assistant 消息，再加新的 user 指令 |
| 给 Claude "退路" 防止过度修改 | 加 "If all words are correct, return the original list" 防止它改对的 |
| Prompt chaining 用于多步骤任务 | 先提取名字 → 再排序；先写故事 → 再改进 |
| 上一步结果 = 下一步输入 | 任何 Claude 输出都可以作为变量传入下一个 prompt |

---

## Appendix 10.2 — 工具调用（Tool Use / Function Calling）

| 知识点 | 说明 |
|---|---|
| Tool use = 替换 + prompt chaining | Claude 输出"我要调用哪个工具+参数"，程序帮它执行，结果再传回 |
| Claude 不能真正调用工具 | Claude 只是输出调用意图，实际执行在程序里 |
| System prompt 描述工具 | 告诉 Claude 有哪些工具、每个工具的参数名和类型 |
| `stop_sequences=["</function_calls>"]` | 检测 Claude 何时触发工具调用，停止生成等待执行 |
| 结果用 `<function_results>` 格式传回 | Claude 被训练识别这个固定格式，拿到结果后继续回答 |
| 新 SDK 有更简洁的 `tools=[]` 参数 | 教程用的是旧格式，现在推荐用原生 tool use API |

---

## Appendix 10.3 — 搜索与检索（Search & Retrieval / RAG）

| 知识点 | 说明 |
|---|---|
| Tool use + 搜索 = 扩展知识范围 | 给 Claude 一个"搜索 Wikipedia"的工具，它能主动检索再回答 |
| RAG = 检索增强生成 | 把外部文档先检索出来，再传给 Claude 生成答案 |
| 向量数据库存储自定义文档 | 用 embedding 把文档向量化，根据 query 相似度检索相关段落 |
| 教程内容较浅 | 10.3 主要指向 Anthropic Cookbook 的 RAG 示例，适合进一步学习 |

---


| 原则 | 一句话总结 |
|---|---|
| 清晰 > 简洁 | 宁可多写几个字说清楚，也不要让 Claude 猜 |
| 结构胜于散文 | XML 标签 + 分段比大段散文 prompt 更可控 |
| 先思考再回答 | 复杂任务永远给 Claude 思考空间 |
| 示范胜于描述 | 想要什么格式/风格，给一个例子比描述更有效 |
| 角色 + 任务 + 格式 | 三合一：你是谁 + 做什么 + 怎么输出 |
| 给 Claude 退路 | 不确定的问题让它可以说"不知道"，比乱编好 |
