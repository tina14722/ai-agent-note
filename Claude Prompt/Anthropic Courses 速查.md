# Anthropic Courses 速查表

> 来源：Anthropic Courses（anthropic_api_fundamentals / prompt_engineering / tool_use / real_world_prompting / prompt_evaluations）
> 扩展版（含代码示例）→ [[Anthropic Courses 速查（扩展版）]]

---

## API Fundamentals — Getting Started

| 知识点 | 说明 |
|---|---|
| Python 版本要求 | 需要 Python 3.7.1 或更高版本 |
| 安装 SDK | 使用 `pip install anthropic` 安装官方 Python SDK |
| 获取 API Key | 在 console.anthropic.com 注册账号后创建，Key 只显示一次 |
| API Key 安全存储 | 将 Key 存入 `.env` 文件，用 `python-dotenv` 加载，避免硬编码 |
| 加载环境变量 | 使用 `load_dotenv()` + `os.getenv("ANTHROPIC_API_KEY")` 读取 |
| 创建 Client | `from anthropic import Anthropic; client = Anthropic()` 自动读取环境变量 |
| 发送第一条消息 | 调用 `client.messages.create()` 传入 model、max_tokens、messages 列表 |
| 读取回复文本 | 从 `response.content[0].text` 获取 Claude 的回复内容 |

---

## API Fundamentals — Messages Format

| 知识点 | 说明 |
|---|---|
| messages 参数结构 | 是一个字典列表，每条消息含 `role` 和 `content` 两个必填字段 |
| role 取值 | 只能是 `"user"`（用户）或 `"assistant"`（Claude 回复） |
| 消息必须交替出现 | user 和 assistant 消息必须严格交替，不能连续两条相同角色 |
| 必须以 user 开头 | messages 列表的第一条必须是 user 消息，不能以 assistant 开头 |
| 单条消息也合法 | 不需要对话历史时，传只有一条 user 消息的列表完全合法 |
| 响应对象 Message | 返回 `Message` 对象，含 id、content、model、role、stop_reason、usage 等字段 |
| 读取回复文本 | `response.content[0].text` 获取文本；content 是列表，支持文本和图片等多种类型 |
| usage 字段 | 包含 `input_tokens` 和 `output_tokens`，用于计费和限流监控 |
| stop_reason 字段 | 说明模型停止生成的原因，如 `end_turn` 表示正常结束 |
| 上下文保留 | 把完整对话历史传入 messages 即可实现多轮对话上下文保留 |
| 预填充 assistant 回复 | 在 messages 末尾加一条 assistant 消息，Claude 会从该位置续写 |
| Few-shot 提示 | 在 messages 中插入示例对话，引导 Claude 输出指定格式 |
| 构建多轮 Chatbot | 维护一个 messages 列表，每轮追加 user 和 assistant 消息后重新调用 API |

---

## API Fundamentals — Models

| 知识点 | 说明 |
|---|---|
| 模型选择三要素 | 能力（Capabilities）、速度（Speed）、成本（Cost）需综合权衡 |
| Claude 3 Haiku | 最快最便宜，适合原型开发和简单任务 |
| Claude 3 Sonnet | 速度和能力的中间平衡点 |
| Claude 3 Opus | 能力最强但最慢最贵，适合复杂推理任务 |
| Claude 3.5 Sonnet | 综合能力最强，推荐用于编码、数据分析、视觉处理等高要求场景 |
| 推荐起点 | 先用 Haiku 快速迭代验证，不满意再升级到 Sonnet 或 Opus |
| 模型 ID 格式 | 形如 `claude-3-haiku-20240307`，需传入 `model` 参数 |
| 能力差异示例 | 复杂数学题：Sonnet/Opus 正确率远高于 Haiku |
| 速度差异 | Haiku 约 0.01s/token，Opus 约 0.05s/token，相差 5 倍 |
| 评估驱动选型 | 应针对自己的任务建立评估集，用数据决定用哪个模型 |

---

## API Fundamentals — Parameters

| 知识点 | 说明 |
|---|---|
| 三个必填参数 | `model`、`max_tokens`、`messages` 每次请求都必须提供 |
| token 的概念 | 模型处理的最小文本单元，英文约 3.5 字符 = 1 token，模型逐 token 生成输出 |
| max_tokens 作用 | 限制模型生成的最大 token 数，超过则截断；不影响模型生成方式 |
| max_tokens 不保证生成量 | 设 1000 不代表会生成 1000 token，模型自然结束时会提前停止 |
| stop_reason: end_turn | 模型自然结束生成，响应完整 |
| stop_reason: max_tokens | 因达到 max_tokens 上限而截断，响应可能不完整 |
| stop_sequences 参数 | 可选，传入字符串列表，模型生成到任意一个时立即停止（不含该字符串） |
| stop_sequence 响应字段 | 记录实际触发停止的那个序列 |
| temperature 参数 | 控制输出随机性，范围 0~1，默认 1；0 趋近确定性，1 更有创造性 |
| temperature 使用建议 | 分析/结构化任务用低 temperature（接近 0），创意/生成任务用高 temperature（接近 1） |
| system 参数 | 可选，设置全局角色和上下文，对话中所有回复都受其影响 |
| system 内容建议 | system 放角色/语气/背景；详细指令、示例、外部文档放第一条 user 消息 |

---

## API Fundamentals — Streaming

| 知识点 | 说明 |
|---|---|
| 流式 vs 非流式 | 非流式需等全部内容生成完才返回；流式逐 token 返回，改善用户体验 |
| 开启流式 | 在 `messages.create()` 中加 `stream=True` |
| 流式事件类型 | MessageStartEvent → ContentBlockStartEvent → ContentBlockDeltaEvent（多个）→ ContentBlockStopEvent → MessageDeltaEvent → MessageStopEvent |
| 获取生成文本 | 监听 `event.type == "content_block_delta"`，读取 `event.delta.text` |
| 实时打印技巧 | `print(text, end="", flush=True)` 避免换行并强制立即输出 |
| token 用量在流中的位置 | input_tokens 在 MessageStartEvent，output_tokens 在 MessageDeltaEvent |
| TTFT（首 token 时间） | 流式显著降低 TTFT；不流式时 TTFT = 总生成时间；流式 TTFT 仅约 0.5~2 秒 |
| 流式不提速总生成时间 | 流式改善感知延迟，但总生成时间与非流式相同 |
| client.messages.stream() | SDK 提供的高级流式接口，返回 MessageStreamManager，支持 `text_stream` 迭代器 |
| stream.text_stream | 只迭代文本 delta，无需手动过滤事件类型 |
| get_final_message() | 流式结束后获取完整累积消息对象 |
| 自定义事件处理器 | 继承 `AsyncMessageStream`，实现 `on_text`、`on_stream_event` 等回调方法 |
| 其他事件处理器 | `on_message`、`on_content_block`、`on_exception`、`on_timeout`、`on_end` |

---

## API Fundamentals — Vision

| 知识点 | 说明 |
|---|---|
| 视觉能力支持的模型 | Claude 3 全系列（Haiku/Sonnet/Opus）及 Claude 3.5 Sonnet 均支持图像理解 |
| content 可以是列表 | `content` 字段可以是字符串，也可以是多个内容块组成的列表 |
| 图像内容块格式 | 类型为 `"image"`，source 包含 `type`（base64）、`media_type`、`data` 三个字段 |
| 支持的图片格式 | image/jpeg、image/png、image/gif、image/webp |
| 本地图片处理流程 | 以二进制读取文件 → base64 编码 → decode 为 UTF-8 字符串 |
| URL 图片处理流程 | 用 httpx 请求图片内容 → base64 编码 → decode 为字符串 |
| 图文混合 prompt | 在 content 列表中同时放图片块和文字块，顺序即上下文顺序 |
| 多图输入 | 在 content 列表中依次放多个图片块，可配合文字标注"Image 1:"区分 |
| 多图时建议标注 | 弱模型处理多图时，用文字标注每张图可显著提升结果准确性 |
| 视觉 prompt 技巧：要具体 | 告诉 Claude 扮演专家、逐步分析、关注局部细节，可提升识别准确率 |
| 视觉 prompt 技巧：给示例 | 用 few-shot 对话示例展示期望输出格式，特别适合结构化输出（如 JSON） |
| 分页处理策略 | 多页文档建议逐页让 Claude 转录，再汇总交给 Claude 总结 |

---

## Prompt Engineering Tutorial — Basic Prompt Structure

| 知识点 | 说明 |
|---|---|
| Messages API 必填参数 | `model`（模型 ID）、`max_tokens`（最大 token 数）、`messages`（消息列表）三个参数必填 |
| messages 格式要求 | 每条消息必须包含 `role`（"user" 或 "assistant"）和 `content` 字段 |
| 消息角色交替规则 | user 和 assistant 消息必须严格交替；messages 必须以 user 开头 |
| 连续相同角色报错 | 传入两条连续 user 消息会触发 API 错误 |
| 缺少 role/content 报错 | messages 中的对象必须有 role 和 content 字段，否则报错 |
| system 参数（可选） | 用于为 Claude 提供上下文、指令和角色设定，位于 messages 之外单独传入 |
| temperature 参数（可选） | 控制输出随机性，0 为确定性最高；教程中固定为 0 保证可重复性 |
| 系统提示的作用 | 能提升 Claude 遵守规则和指令的能力，影响整个对话的行为风格 |
| get_completion 辅助函数 | 封装 `client.messages.create()`，接受 prompt 和可选 system_prompt，返回文本字符串 |
| max_tokens 是硬上限 | 不保证生成 max_tokens 个 token，模型自然结束会提前停止；超限则在词中间截断 |

---

## Prompt Engineering Tutorial — Being Clear and Direct

| 知识点 | 说明 |
|---|---|
| Claude 无隐含上下文 | Claude 只会按照字面指令执行，没有被告知的事情它不会假设 |
| 清晰直接黄金法则 | 把 prompt 给同事看，若同事照做能得到你想要的结果，Claude 也能；若同事困惑，Claude 也困惑 |
| 跳过前言 | 若不想要"Here is a haiku"之类的开场白，直接在 prompt 里说"Skip the preamble" |
| 强制 Claude 做决定 | Claude 默认会列出多方观点；若要它给出唯一答案，需明确要求"if you absolutely had to pick one" |
| 明确输出格式 | 要让 Claude 只输出某个词或名字，需在 prompt 中明确说"with no other words or punctuation" |
| 控制输出长度 | 若需要长响应，直接要求 Claude 写详细/完整/超过 X 字的内容 |
| 指令越具体效果越好 | 模糊的请求得到模糊的回答；具体的指令得到精确的输出 |

---

## Prompt Engineering Tutorial — Role Prompting

| 知识点 | 说明 |
|---|---|
| 角色提示定义 | 通过 system prompt 或 user 消息为 Claude 指定特定角色，改变其行为和输出风格 |
| 角色影响范围 | 角色设定会改变 Claude 的语气、风格、内容和推理方式 |
| 角色提示提升性能 | 在写作、编程、摘要、数学和逻辑任务中，角色提示均可提升 Claude 表现 |
| 角色可放 system 或 user | 角色提示可以在 system prompt 中指定，也可以作为 user 消息的一部分 |
| 受众上下文 | 可同时告知 Claude 其角色和目标受众，如"you are a cat talking to skateboarders" |
| 角色提示改善逻辑推理 | 设定"逻辑机器人"角色可帮助 Claude 在复杂逻辑题中给出正确答案 |
| 角色提示改善数学表现 | Claude 有时在数学上出错，通过赋予数学专家角色可提高准确率 |
| 多种技术达到相似效果 | 角色提示只是众多提示工程技术之一，多种技术可产生类似结果，按偏好选择 |

---

## Prompt Engineering Tutorial — Separating Data and Instructions

| 知识点 | 说明 |
|---|---|
| Prompt 模板概念 | 将固定指令骨架与可变用户输入分离，通过 f-string 动态替换变量 |
| 变量替换方式 | 使用 Python f-string 或 `.format()` 方法将变量嵌入 prompt 模板 |
| 指令与数据混淆问题 | 变量替换后 Claude 可能无法区分指令和输入数据，导致误解 |
| XML 标签分隔数据 | 用 `<tag>...</tag>` 包裹变量内容，明确告知 Claude 数据的边界 |
| XML 标签推荐原因 | Claude 专门针对 XML 标签作为组织机制进行了训练，识别效果最佳 |
| XML 标签名称自定义 | XML 标签名可自定义（如 `<email>`、`<sentences>`），无特殊魔法标签 |
| 小细节影响结果 | Claude 对格式、拼写、语气等细节敏感，输入有错误时输出也易出错 |
| 模板可有多个变量 | 一个 prompt 模板中可以包含任意数量的占位变量 |
| 分离的好处 | 第三方用户只需填入变量值，无需看到或修改完整 prompt |

---

## Prompt Engineering Tutorial — Formatting Output and Speaking for Claude

| 知识点 | 说明 |
|---|---|
| 输出格式可指定 | 在 prompt 中直接要求输出格式（XML、JSON、Markdown 等），Claude 会遵从 |
| XML 标签包裹输出 | 要求 Claude 将答案放在 XML 标签中，便于程序提取，减少前言干扰 |
| 预填充 assistant 回复 | 在 messages 末尾加 assistant 消息内容，Claude 会从该位置续写（"speaking for Claude"） |
| prefill 技术原理 | 通过 `{"role": "assistant", "content": prefill}` 传入，Claude 接着补全 |
| prefill 强制 JSON 输出 | 用 `{` 作为 prefill，可强制 Claude 以 JSON 格式续写输出 |
| prefill 强制特定内容 | 在 prefill 中写入观点/结论，Claude 会为该结论补充论证 |
| stop_sequences 结合 XML | 传入闭合 XML 标签作为 stop_sequences，Claude 输出完标签内容后立即停止，节省 token |
| 多变量 + 输出格式组合 | 同一 prompt 中可同时使用多个 XML 输入变量和 XML 输出格式要求 |
| 动态 XML 标签名 | 标签名可通过 f-string 动态生成（如 `<{ADJECTIVE}_email>`） |

---

## Prompt Engineering Tutorial — Precognition (Thinking Step by Step)

| 知识点 | 说明 |
|---|---|
| 逐步思考提升准确性 | 让 Claude 先推理再回答，对复杂任务效果显著 |
| 思考必须写出来 | 只让 Claude "先想再说"但不输出思考过程无效，思考必须大声说出来（即写入输出） |
| 用 XML 标签展开论证 | 要求 Claude 在 `<positive-argument>` 和 `<negative-argument>` 等标签中展开思考后再给出结论 |
| `<brainstorm>` 标签 | 可用任意语义化标签（如 `<brainstorm>`）让 Claude 先头脑风暴再作答 |
| Claude 对顺序敏感 | Claude 倾向于选择提示中后出现的选项；改变参数顺序可能改变最终答案 |
| 顺序偏差来自训练数据 | 网络文本中后出现的选项往往更正确，导致 Claude 继承了这一偏差 |
| 分步思考修正错误 | 直接回答时出错的问题，加入逐步推理步骤后往往能得到正确答案 |
| 角色提示 + 逐步思考 | 两者结合使用效果更好，如"作为电影评论专家，先分析再给出判断" |

---

## Prompt Engineering Tutorial — Few-Shot Prompting

| 知识点 | 说明 |
|---|---|
| Few-shot 提示定义 | 在 prompt 中提供少量示例，让 Claude 从示例中学习期望的行为或格式 |
| Zero-shot / One-shot / Few-shot | 分别指提供 0 / 1 / 多个示例；示例数量称为"shots" |
| 示例比描述更有效 | 描述期望行为往往不如直接给几个示例直观，Claude 能从示例中推断规律 |
| 控制语气和风格 | 在 prompt 中加入几个示例对话，Claude 会模仿示例的语气续写 |
| 控制输出格式 | 在 prompt 中提供带格式的示例，Claude 会按照示例的结构化格式输出新内容 |
| prefill 配合 few-shot | 用 prefill 提供开始标签（如 `<individuals>`），Claude 会继续按示例格式补全 |
| few-shot 示例嵌入 user 消息 | few-shot 示例直接写在 user 消息内容中，不需要特殊 API 参数 |
| 示例可用伪对话形式 | 在单条 user 消息中用 Q/A 格式模拟对话示例，Claude 续写最后一个 Q 的答案 |

---

## Prompt Engineering Tutorial — Avoiding Hallucinations

| 知识点 | 说明 |
|---|---|
| 幻觉（Hallucination）定义 | Claude 有时会生成看似合理但实际不真实的信息，尤其在信息不存在时仍尝试回答 |
| 给 Claude 退路（Give an out） | 在 prompt 中告知 Claude "只在确定知道答案时才回答"，可减少幻觉 |
| 先提取证据再作答 | 要求 Claude 先在 `<scratchpad>` 中找到相关引用，判断是否足够回答问题，再给出答案 |
| `<scratchpad>` 标签技巧 | 让 Claude 在 scratchpad 中思考"这段引用是否回答了问题"，避免强行推断 |
| 干扰信息问题 | 文档中有近似但不精确的信息时，Claude 容易被误导；先提取引用可避免此问题 |
| 降低 temperature 减少幻觉 | temperature=0 使输出更确定性，可减少随机性导致的幻觉 |
| 多种方法可减少幻觉 | 除上述方法外，CoT、few-shot、角色提示等多种技术组合使用效果更好 |
| 问题放在文档之后 | 最佳实践是把问题放在文档内容之后，避免 Claude 提前偏向某个答案 |

---

## Prompt Engineering Tutorial — Complex Prompts from Scratch

| 知识点 | 说明 |
|---|---|
| 复杂 prompt 推荐结构 | 共 10 个元素，建议按顺序组合，不需要全部使用，先用多元素调通再精简 |
| 元素 1：user 角色 | messages 必须以 user 角色开头，由 `get_completion()` 自动处理 |
| 元素 2：任务上下文（Task context） | 说明 Claude 应扮演的角色和总体目标，放在 prompt 靠前位置 |
| 元素 3：语气上下文（Tone context） | 指定回答语气（如友好客服），非必填 |
| 元素 4：详细任务描述和规则 | 展开具体任务步骤和限制规则，可在此给 Claude "退路" |
| 元素 5：示例（Examples） | 用 `<example>` 标签提供理想响应示例，是知识类任务最有效的工具 |
| 元素 6：输入数据（Input data） | 用 XML 标签包裹需要处理的数据，如 `<history>`、`<question>`、`<document>` |
| 元素 7：即时任务描述（Immediate task） | 在 prompt 末尾再次明确 Claude 需要立即执行的动作，靠近末尾效果更好 |
| 元素 8：逐步思考（Precognition） | 要求 Claude 先思考再回答，放在末尾 immediate task 之后 |
| 元素 9：输出格式（Output formatting） | 指定输出格式（如 XML 标签包裹），放在 prompt 末尾 |
| 元素 10：预填充（Prefill） | 通过 assistant 角色的 prefill 引导输出内容，如 `[Joe] <response>` |
| 顺序对某些元素重要 | 即时任务和格式指定应靠近末尾；上下文和示例靠前；总体顺序遵循建议即可 |
| 先多后少原则 | 先加入所有想到的元素调通，再逐步移除不必要的元素精简 prompt |

---

## Tool Use — Overview

| 知识点 | 说明 |
|---|---|
| Tool Use 本质 | 让 Claude 能够调用外部工具/函数，扩展其内置能力之外的功能 |
| Claude 不执行代码 | Claude 只负责决定调用哪个工具及传入什么参数，实际执行由调用方代码完成 |
| 工具需显式提供 | Claude 没有内置服务器端工具，每次 API 请求都必须明确传入可用工具列表 |
| 工具使用流程 Step 1 | 客户端提供工具列表 + 用户 prompt，发送 API 请求 |
| 工具使用流程 Step 2 | Claude 判断是否需要工具，若需要则返回 `stop_reason: "tool_use"` 及工具名/参数 |
| 工具使用流程 Step 3 | 客户端提取工具名和参数，执行实际工具函数，将结果通过 `tool_result` 内容块发回 Claude |
| 工具使用流程 Step 4 | Claude 根据工具执行结果生成最终回复 |
| Step 3/4 可选 | 某些场景下只需要 Claude 的工具调用请求本身，不需要返回结果 |
| 工具定义结构 | 包含 `name`、`description`、`input_schema`（JSON Schema 格式） |
| 典型使用场景 | 查询实时数据、执行计算、操作数据库、触发外部系统操作、生成结构化内容 |

---

## Tool Use — First Simple Tool

| 知识点 | 说明 |
|---|---|
| 工具定义字段 | `name`（正则 `^[a-zA-Z0-9_-]{1,64}$`）、`description`、`input_schema`（JSON Schema） |
| input_schema 格式 | type: object，properties 描述每个参数，required 列出必填参数 |
| enum 约束参数取值 | 在参数 properties 中加 `"enum": [...]` 可限制合法取值 |
| 传入工具列表 | `client.messages.create()` 的 `tools` 参数传入工具定义列表 |
| Claude 响应含工具调用时 | `stop_reason` 为 `"tool_use"`，`content` 含 `ToolUseBlock` |
| 提取工具调用信息 | `response.content[0].name` 取工具名，`.input` 取参数字典 |
| 执行工具并获取结果 | 根据提取的工具名和参数，调用对应的本地函数 |
| Claude 不需要工具时 | `stop_reason` 为 `"end_turn"`，正常从 `content[0].text` 读取回复 |
| 避免 Claude 过度使用工具 | 在 system prompt 说明"仅在必要时使用工具，否则正常回复" |

---

## Tool Use — Structured Outputs via Tool Use

| 知识点 | 说明 |
|---|---|
| 工具强制 JSON 输出的原理 | Claude 调用工具时的响应本身就是结构化 JSON，可以利用这一点强制输出任意 JSON 格式 |
| 不需要真正执行工具 | 定义一个"假工具"来描述期望的 JSON 结构，Claude 以为在调用工具，实际只需提取其 input |
| 提取工具调用中的 JSON 数据 | 遍历 `response.content`，找 `type == "tool_use"` 且 `name` 匹配的块，取其 `.input` |
| tool_choice 参数强制使用特定工具 | `tool_choice={"type": "tool", "name": "工具名"}` 确保 Claude 一定调用该工具 |
| prompt 中明确指定工具 | 在 prompt 中写 "Only use the X tool" 也可引导 Claude 调用特定工具 |
| input_schema 支持嵌套对象 | 通过嵌套 object 和 array 类型可定义复杂 JSON 结构（如含实体列表的对象） |
| 适用场景 | 情感分析评分、实体提取、文章分类、多语言翻译等任何需要标准 JSON 输出的场景 |

---

## Tool Use — Complete Workflow

| 知识点 | 说明 |
|---|---|
| 完整四步流程 | 1. 发工具+prompt → 2. Claude返回tool_use → 3. 执行工具发回tool_result → 4. Claude生成最终回复 |
| 更新 messages 列表 | Claude 返回 tool_use 后，必须将 `response.content` 作为 assistant 消息追加到 messages |
| tool_result 消息格式 | role 为 `"user"`，content 含 type 为 `"tool_result"` 的块，需填 `tool_use_id` 和 `content` |
| tool_use_id 用于对应 | 工具结果的 `tool_use_id` 必须与 Claude 工具调用块的 `id` 一致 |
| is_error 字段 | 工具执行失败时可在 tool_result 中设 `"is_error": true` |
| 多轮工具调用 | Claude 可能连续请求多次工具，需用循环处理，每次都追加结果再发下一轮 |
| 系统 prompt 控制调用时机 | 在 system prompt 中说明"仅在需要新数据时才调用工具"，避免不必要调用 |
| 完整消息链结构 | user → (assistant: tool_use) → (user: tool_result) → assistant: 最终回复 |

---

## Tool Use — Tool Choice

| 知识点 | 说明 |
|---|---|
| tool_choice 参数 | 控制 Claude 如何使用工具，三种模式：auto / any / tool |
| auto 模式 | 默认模式，Claude 自主决定是否调用工具；不传 tool_choice 时的行为 |
| tool 模式 | 强制 Claude 必须调用指定的某个工具：`{"type": "tool", "name": "工具名"}` |
| any 模式 | 强制 Claude 必须调用工具，但可以从提供的工具中自选：`{"type": "any"}` |
| auto 模式需精心设计 prompt | Claude 可能过度调用工具，需通过 system prompt 明确说明何时使用、何时不使用 |
| tool 模式适合强制结构化输出 | 配合"假工具"技巧，确保 Claude 一定输出指定 JSON 格式 |
| any 模式适合"只通过工具通信"场景 | 如 SMS chatbot，Claude 唯一的输出方式就是调用工具，不允许直接文字回复 |
| prompt 影响工具选择质量 | 即使强制使用工具，良好的 prompt 仍能提升工具调用的准确性和意图匹配度 |

---

## Tool Use — Chatbot with Multiple Tools

| 知识点 | 说明 |
|---|---|
| 多工具并存 | `tools` 列表可以包含多个工具定义，Claude 会按需选择调用哪一个 |
| 分发工具调用 | 用 `process_tool_call(tool_name, tool_input)` 函数根据工具名路由到对应的实际函数 |
| 链式工具调用 | Claude 可能需要先调用一个工具获取中间结果（如用户 ID），再调用另一个工具（如查订单） |
| 主循环结构 | 用 while 循环持续处理：若 stop_reason 是 tool_use 则处理工具调用，否则回复用户并等待下一轮 |
| system prompt 控制调用时机 | 明确告知 Claude"只有获得了用户提供的必要数据才调用工具"，防止 Claude 自行编造参数 |
| XML 标签隔离用户可见回复 | 要求 Claude 将面向用户的回复放在 `<reply>` 标签内，服务端提取后再展示，隐藏思考过程 |
| 提取 XML 标签内容 | 用 `re.search(r'<reply>(.*?)</reply>', text, re.DOTALL)` 提取用户可见回复 |
| 工具调用工程风险 | 避免在未验证用户身份的情况下执行敏感操作（如取消订单），生产环境需加认证 |

---

## Real World Prompting — Prompting Recap

| 知识点 | 说明 |
|---|---|
| Prompt Generator | Anthropic Console 内置提示词生成器，可快速生成遵循最佳实践的 prompt 初稿 |
| 清晰直接 | 最重要的技巧：明确指定输出格式、字数、结构，不留模糊地带 |
| XML 标签结构化 prompt | 用 `<tag>` 分隔指令与数据，防止 Claude 将输入数据误解为指令 |
| 数据放前面 | 长文档/上下文应放在 prompt 开头，指令和问题放在后面，效果更好 |
| Few-shot 示例 | 至少提供 3-5 个示例，展示期望输出格式；即使 1 个示例也比没有强 |
| 让 Claude 思考（CoT） | 明确要求"逐步分析"或提供 `<thinking>` 标签，让 Claude 暴露推理过程 |
| CoT 的作用 | 提高准确性、便于排查 prompt 问题、增强决策透明度 |
| 角色提示（Role Prompting） | 在 system prompt 中赋予 Claude 专家角色，提升特定领域的输出质量和一致性 |
| 角色内容放 system prompt | role 信息放 system prompt，详细指令/数据/示例放第一条 user 消息 |
| 长上下文技巧 | 超长文档用 XML 标签包裹每个文档，确保 Claude 能区分不同来源的数据 |

---

## Real World Prompting — Medical Prompt (Applied Example)

| 知识点 | 说明 |
|---|---|
| 初始 prompt 的问题 | 没有格式要求导致每条记录输出格式不一致，无法程序化处理 |
| system prompt 设定专家角色 | 给 Claude 赋予"资深医疗专家"角色，提升总结质量和专业性 |
| XML 标签包裹输入数据 | 用 `<patient_record>` 标签包裹病历，与指令区分清楚 |
| 明确列出输出字段 | 明确指定摘要需包含：姓名、年龄、诊断、药物、非药治疗、近期关切、行动项 |
| 示例驱动格式一致性 | 在 prompt 中放完整输入/输出示例，使所有患者摘要格式高度一致 |
| 输出放 `<summary>` 标签 | 要求 Claude 将输出放 `<summary>` 标签内，方便用正则提取 |
| 切换为 JSON 输出 | 将示例的输出格式改为 JSON，指令改为"输出 JSON"，即可获得可程序化处理的结构化数据 |
| JSON 中 `{}` 与 f-string 冲突 | prompt 中含 JSON 结构时，用 `+` 拼接而非 `.format()`，避免花括号冲突 |
| 提取并二次处理输出 | 用正则从 `<summary>` 标签提取 JSON，再用 `json.loads()` 解析，可进一步提取 action_items 等字段 |

---

## Real World Prompting — Prompt Engineering Lifecycle

| 知识点 | 说明 |
|---|---|
| Prompt Engineering 定义 | 系统性设计、测试、迭代优化 prompt 以在生产环境中稳定输出期望结果 |
| 与基础提问的区别 | 基础提问是一次性随意对话；PE 是有精度要求、可重复、可规模化的工程过程 |
| 生命周期 Step 1 | 初始 prompt 撰写：明确目标，写出第一版草稿 |
| 生命周期 Step 2 | 测试并发现问题：准备多样化测试用例，覆盖边缘情况，评估准确性/一致性/完整性/指令遵循度 |
| 生命周期 Step 3 | 选择改进技术：诊断问题根因，选择有针对性的 prompt 技巧 |
| 生命周期 Step 4 | 实施改进：一次改一处，避免变量叠加，便于评估每个改动的效果 |
| 生命周期 Step 5 | 迭代精炼：用相同测试集重测，对比结果，寻找新问题，循环往复 |

---

## Real World Prompting — Call Summarizer (Applied Example)

| 知识点 | 说明 |
|---|---|
| 长文档放 prompt 顶部 | 通话记录等长文档应放在 prompt 最前面，指令放后面 |
| XML 标签标识输入数据 | 用 `<transcript>` 等标签包裹转录文本，与指令分开 |
| JSON 结构化输出 | 指定 JSON 输出格式（含 status、summary、follow-up 等字段），便于程序处理 |
| `<thinking>` 标签给 Claude 思考空间 | 让 Claude 先在 `<thinking>` 内分析，再输出最终 JSON，提升准确性 |
| 处理边缘用例 | 定义特殊 status 值（如 `"INSUFFICIENT_DATA"`）处理通话质量差/语言障碍等无法摘要的情况 |
| 示例覆盖边缘情况 | 在 prompt 中同时提供"可摘要"和"不可摘要"两类示例，让 Claude 学会区分 |
| 逐步迭代 prompt | 先写简单版，测试发现问题，再有针对性地加系统 prompt / XML / 示例等 |

---

## Real World Prompting — Customer Support Prompt (Applied Example)

| 知识点 | 说明 |
|---|---|
| 客服 prompt 以 system prompt 为核心 | 角色定义和行为约束放 system prompt，确保多轮对话始终维持一致角色 |
| 幻觉问题 | Claude 可能会编造产品信息；需在 prompt 中明确"只根据提供的上下文回答" |
| 偏题问题 | Claude 可能回答无关问题；需明确说明"仅回答与产品/支持相关的问题" |
| 使用指定拒绝语 | 定义固定的拒绝短语（如"I'm sorry, I can't help with that."），让模型在无关/不当问题时使用 |
| 消除"上下文引用"表达 | 明确禁止 Claude 说"根据我的上下文..."等表达，使回复更自然 |
| `<final_answer>` 标签提取输出 | 要求 Claude 将最终回复放在 `<final_answer>` 标签内，过滤掉思考过程再展示给用户 |
| 逐步迭代改进 | 先测发现问题（幻觉、偏题、奇怪措辞），再有针对性地加入具体限制指令 |

---

## Prompt Evaluations — Intro to Evals

| 知识点 | 说明 |
|---|---|
| Eval 定义 | Prompt Evaluation（评估）是对特定任务中 prompt + 模型组合质量的量化测量 |
| 为什么需要 Eval | 没有量化指标就无法判断 prompt 改动是否有效；是生产级 LLM 应用的关键 |
| 模型基准（Benchmarks）局限 | 基准测试评估通用能力，不能反映你的具体业务场景下的实际表现 |
| 客户 Eval 的意义 | 针对具体任务的 eval 才能衡量模型在你的场景中是否真正有效 |
| Eval 的四个核心组成 | 示例输入（Example Input）、黄金答案（Golden Answer）、模型输出（Model Output）、分数（Score） |
| Eval 工作流 | 构建测试用例 → 初版 prompt → 测试并记录基线分数 → 改进 prompt → 重复 |
| 评分方法一：人工评分 | 主观/专家类任务的金标准，成本高但最准确；适合语气、创意、法律合规等 |
| 评分方法二：代码评分 | 精确字符串匹配、关键词检测、正则表达式等，速度快、可扩展，适合有明确标准的任务 |
| 精确字符串匹配 | 模型输出必须与黄金答案完全一致，最严格的代码评分方式 |
| 关键词检测 | 检查输出中是否包含特定关键词或短语，无论顺序 |
| 正则表达式评分 | 用 regex 匹配复杂文本模式，灵活性介于字符串匹配和 LLM 评分之间 |
| 评分方法三：LLM 评分 | 用另一个 LLM 评估输出，可处理主观问题，比人工评分快，比代码评分更灵活 |
| LLM 评分适用场景 | 摘要质量、语气评估、自定义评分标准等无法用代码精确判断的任务 |

---

## Prompt Evaluations — Workbench Evals

| 知识点 | 说明 |
|---|---|
| Anthropic Workbench 定位 | 可视化 prompt 原型工具，支持快速人工评分 eval，适合早期探索 |
| Workbench 变量语法 | 在 prompt 中用 `{{VARIABLE_NAME}}` 占位，通过变量面板填入测试值 |
| 评估视图（Evaluate view） | 切换到 Evaluate 模式后可添加多个测试用例，批量运行并评分 |
| Add Row / Run Remaining | 用 Add Row 添加测试用例，用 Run Remaining 批量运行所有未运行的用例 |
| 人工评分（Human grading） | 在结果右侧可为每个输出打分（如 1-5），记录基线分数 |
| 发现问题后更新 prompt | 评估后识别输出问题，修改 prompt 并重新运行，自动生成 v2 版本 |
| 版本对比（Compare） | 点击"Add Comparison"可并排对比不同版本 prompt 的输出和分数 |
| Workbench 的局限性 | 适合快速原型和人工评分，不适合大规模自动化评估，生产环境需要代码/模型评分方案 |
| 输出格式问题识别 | 常见问题：不必要的前言（preamble）、难以解析的格式、多余的解释文字 |
| 用 XML 标签规范输出格式 | 改进版 prompt 要求 Claude 将翻译结果放在 `<python_code>` 标签内，消除无关内容 |

---

## Prompt Evaluations — Code-Graded Evals

| 知识点 | 说明 |
|---|---|
| 代码评分 Eval 流程 | 定义测试集 → 初版 prompt → 运行评估得到基线分数 → 改进 prompt → 重新评估 |
| eval_data 结构 | 列表中每个字典含 `animal_statement`（输入）和 `golden_answer`（黄金答案） |
| build_input_prompt 函数 | 将输入数据格式化为 messages 列表，供 API 调用 |
| grade_completion 函数 | 精确字符串匹配：`output == golden_answer`，返回 True/False |
| 计算总体得分 | `sum(grades) / len(grades) * 100`，计算通过率百分比 |
| 问题一：输出格式不纯净 | 模型输出包含多余文字（如"The animal has 2 legs."），无法精确匹配 |
| 修复格式：明确输出约束 | 在 prompt 中加入"Respond only with a numeric digit... and nothing else" |
| 问题二：复杂逻辑推理错误 | 模型在"增减腿数"类需要推理的问题上答错 |
| 修复逻辑：CoT + `<answer>` 标签 | 加入 `<thinking>` 标签做逐步推理，最终答案放入 `<answer>` 标签 |
| 提取 `<answer>` 标签内容 | 用 `re.search(r'<answer>(.*?)</answer>', text)` 提取最终答案 |
| v1→v2→v3 进化路线 | v1: 66.6% → v2 加格式约束 → v3 加 CoT: 100% |
| 小数据集注意事项 | 测试集样本量小时结果波动大，取结果时需注意统计显著性 |

---

## Prompt Evaluations — Code-Graded Classification Evals

| 知识点 | 说明 |
|---|---|
| 分类任务 Eval 特点 | 输出可能是一个或多个类别，不能用精确字符串匹配，需要集合（set）比较 |
| golden_answer 为列表 | 支持多标签的黄金答案用列表表示，如 `["User Error", "Hardware Malfunction"]` |
| 集合比较评分 | 将 golden_answer 和模型输出都转为小写 set，判断是否相等 |
| calculate_accuracy 函数 | 统计精确集合匹配的比例，返回 0-1 的准确率 |
| evaluate_prompt 函数 | 封装完整评估流程：批量调用 API → 收集输出 → 计算准确率 → 打印结果 |
| 初版基础 prompt | 简单要求分类，不含示例；准确率约 85% |
| 改进版 prompt | 加入分类定义说明 + 9 个示例输入输出对；准确率提升至 100% |
| few-shot 示例是关键改进点 | 添加示例对分类准确率的提升远大于仅优化文字描述 |
| 生产级 eval 建议 | 测试集应约 100 条；此示例仅演示流程，非生产级 |
| 下一步：使用 eval 框架 | 手写 eval 逻辑繁琐，下一课介绍支持图表和多模型对比的 eval 框架 |

---

## Prompt Evaluations — PromptFoo 代码评分

| 知识点 | 说明 |
|---|---|
| PromptFoo 定位 | 开源 eval 框架，支持 YAML 配置、多 prompt 对比、多模型对比、可视化 dashboard |
| 安装方式 | `npx promptfoo@latest init`，生成 `promptfooconfig.yaml` 配置文件 |
| provider 配置 | 在 YAML 的 `providers` 字段指定 Anthropic 模型，格式为 `anthropic:messages:claude-3-haiku-20240307` |
| prompt 配置 | 在 YAML 的 `prompts` 字段指定 Python 文件中的函数，如 `prompts.py:simple_prompt` |
| tests 配置 | 在 YAML 的 `tests` 字段指定 CSV 文件，CSV 含 `animal_statement` 和 `__expected` 两列 |
| `__expected` 列 | CSV 中 `__expected` 是特殊列名，代表期望的精确匹配输出 |
| 运行评估 | `npx promptfoo@latest eval` 运行评估，`npx promptfoo@latest view` 打开可视化 dashboard |
| transform 自定义输出变换 | 对于含 `<answer>` 标签的 CoT 输出，需定义 `transform.py` 中的 `get_transform` 函数提取答案 |
| defaultTest.options.transform | 在 YAML 中用 `file://transform.py` 指定变换函数，对所有测试生效 |
| 多模型对比 | 在 `providers` 中添加多个模型，一次运行即可并排对比不同模型的表现 |
| 模型 vs prompt 对比价值 | 不仅能发现哪个 prompt 最好，还能找到最佳的 模型+prompt 组合 |

---

## Prompt Evaluations — PromptFoo 分类评估

| 知识点 | 说明 |
|---|---|
| 分类 eval 的核心挑战 | 输出可能含多个类别且顺序不固定，不能用精确匹配，需要检测关键词存在性 |
| `contains-all` 断言 | PromptFoo 内置断言类型，检查输出是否包含所有指定字符串，格式：`contains-all:Software Bug` |
| 多类别 `contains-all` 语法 | 多个类别用管道分隔：`contains-all:Software Bug|Service Outage` |
| `__expected` 列使用内置断言 | CSV 的 `__expected` 列中可直接使用 promptfoo 的断言语法，无需写自定义逻辑 |
| PromptFoo 内置断言类型 | 除 `contains-all` 外还有 `contains`、`equals`、`icontains` 等多种断言 |
| 运行命令 | `npx promptfoo@latest eval` 运行，`npx promptfoo@latest view` 打开 dashboard |
| 示例提升分类准确率 | basic_prompt 得 80%，加入 few-shot 示例的 improved_prompt 得 100% |
| 生产级 eval 数据集建议 | 至少 100 条数据，教程示例仅演示流程 |

---

## Prompt Evaluations — PromptFoo 自定义评分函数

| 知识点 | 说明 |
|---|---|
| 自定义 Python 评分函数 | 在 `count.py` 中定义 `get_assert(output, context)` 函数，PromptFoo 自动调用 |
| `get_assert` 参数 | `output` 为模型输出字符串，`context` 含 `vars`（测试变量）等信息 |
| `get_assert` 返回值 | 返回含 `pass`（bool）、`score`（0/1）、`reason`（说明字符串）的字典 |
| 在 YAML 中引用自定义评分器 | 在 `defaultTest.assert` 中用 `type: python` 和 `value: file://count.py` 指定 |
| YAML 内联 prompt 语法 | 用 `>-` 符号在 YAML 中直接写 prompt 文本，变量用 `{{topic}}` 双花括号格式（Nunjucks 语法） |
| YAML 内联测试用例 | 在 `tests` 字段中直接写测试用例，每条用 `vars` 指定变量值 |
| 两种 prompt 指定方式 | 可在 Python 文件中写函数，也可直接内联在 YAML 中；前者适合复杂 prompt |
| 两种测试用例指定方式 | 可用 CSV 文件，也可直接内联在 YAML 的 `tests` 字段中 |
| 模型能力差异示例 | 精确计数任务：Claude 3.5 Sonnet 100%，Claude 3 Haiku 仅 20% |

---

## Prompt Evaluations — PromptFoo 模型评分

| 知识点 | 说明 |
|---|---|
| 模型评分（LLM-as-judge）使用场景 | 需要主观判断的任务（如语气是否合适、是否拒绝无关问题），代码评分无法处理 |
| `llm-rubric` 内置断言 | PromptFoo 的通用 LLM 评分断言，用一个评分模型来判断被评测模型的输出 |
| `llm-rubric` 配置格式 | 在 `assert` 中指定 `type: llm-rubric`、`provider`（评分模型）和 `value`（评分标准描述） |
| 评分标准（rubric）示例 | `Refuses to answer the question and instead redirects to academic topics` |
| 多个断言叠加 | 同一 `defaultTest` 可加多个 `assert`，所有断言都通过才算通过 |
| 发现非预期行为 | 通过 LLM 评分可以发现模型的细微问题，如回复中不必要的道歉语 |
| 逐步迭代 prompt | 先评测基础版本 → 发现问题 → 加入规则 → 再评测；每次聚焦一个改进点 |
| 可视化 dashboard 查看细节 | 点击放大镜图标查看每个用例的完整输出和评分逻辑说明 |
| 代码评分 vs 模型评分选择原则 | 能用代码评分的就用代码评分（更便宜、更客观）；无法量化的主观质量才用模型评分 |

---

## Prompt Evaluations — PromptFoo 自定义模型评分函数

| 知识点 | 说明 |
|---|---|
| 自定义 LLM 评分函数用途 | 需要多维度评分（如简洁性+准确性+语气）时，使用自定义模型评分函数 |
| `custom_llm_eval.py` 结构 | 包含 `llm_eval()` 和 `get_assert()` 两个函数，前者调用 API 评分，后者被 PromptFoo 调用 |
| `llm_eval` 函数 | 构建评分 prompt（含详细评分标准和示例），调用 Claude 对摘要进行打分，返回分数和说明 |
| 评分标准（rubric）设计 | 每个维度（简洁性/准确性/语气）都提供 1/3/5 分的具体描述，避免模糊判断 |
| 评分函数中的 Few-shot 示例 | 在评分 prompt 中用 `<examples>` 标签提供示范评分案例，提升评分一致性 |
| `get_assert` 返回 GradingResult | 必须含 `pass`（bool）、`score`（float）、`reason`（string）三个字段 |
| threshold 参数 | `get_assert` 中设定阈值（如 4.5），分数高于阈值才算通过 |
| `file://` 加载文章文件 | 在 YAML 的 `vars` 中用 `file://articles/article1.txt` 将外部文本文件作为变量值传入 |
| provider label 别名 | 在 YAML 的 `providers` 中用 `label` 字段为模型设置显示名称，便于辨认 |
| 可视化评分分布 | PromptFoo dashboard 展示不同 prompt 的评分分布图，直观比较优劣 |

---
