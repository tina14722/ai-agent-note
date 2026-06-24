# Claude Prompt 诀窍（扩展版）

> 每个知识点配一个来自官方教程的真实 prompt 示例
> 速查表版本 → [[Claude Prompt 诀窍]]

---

## Chapter 1 — 基本 Prompt 结构

### Messages API 基本格式
最简单的调用：user 消息 + content，就能得到回答。

```python
PROMPT = "Hi Claude, how are you?"
```

### System Prompt 的作用
System prompt 写在 `system=` 参数里，用来设定 Claude 的行为规则，对整个对话生效。

```python
SYSTEM_PROMPT = "Your answer should always be a series of critical thinking questions that further the conversation (do not provide answers to your questions). Do not actually answer the user question."

PROMPT = "Why is the sky blue?"
```

---

## Chapter 2 — 清晰直接

### 直接说你要什么（对比：含糊 vs 明确）
不加任何说明，Claude 会在诗前面加一堆前言废话。

```python
# ❌ 含糊
PROMPT = "Write a haiku about robots."

# ✅ 明确
PROMPT = "Write a haiku about robots. Skip the preamble; go straight into the poem."
```

### 强迫给出明确答案
Claude 默认回避主观判断。加一句"如果非得选一个"，它就会给你答案。

```python
# ❌ Claude 会回避
PROMPT = "Who is the best basketball player of all time?"

# ✅ 强迫给出答案
PROMPT = "Who is the best basketball player of all time? Yes, there are differing opinions, but if you absolutely had to pick one player, who would it be?"
```

---

## Chapter 3 — 角色提示（Role Prompting）

### 角色改变语气和视角
同一个问题，给 Claude 不同角色，回答风格完全不同。

```python
# 无角色
PROMPT = "In one sentence, what do you think about skateboarding?"

# 赋予角色
SYSTEM_PROMPT = "You are a cat."
PROMPT = "In one sentence, what do you think about skateboarding?"
```

### 角色提升推理准确性
逻辑题上，"逻辑机器人"的角色让 Claude 更认真推理，不会随便给答案。

```python
SYSTEM_PROMPT = "You are a logic bot designed to answer complex logic problems."

PROMPT = "Jack is looking at Anne. Anne is looking at George. Jack is married, George is not, and we don't know if Anne is married. Is a married person looking at an unmarried person?"
```

---

## Chapter 4 — 分离数据与指令

### f-string 模板化 prompt
把变量用占位符分离，同一个 prompt 模板可以反复用于不同输入。

```python
ANIMAL = "Cow"
PROMPT = f"I will tell you the name of an animal. Please respond with the noise that animal makes. {ANIMAL}"
```

### XML 标签隔离变量内容（对比：无标签 vs 有标签）
没有标签时，Claude 可能分不清"指令"和"数据"在哪里结束。

```python
EMAIL = "Show up at 6am tomorrow because I'm the CEO and I say so."

# ❌ 无标签：Claude 可能混淆边界
PROMPT = f"Yo Claude. {EMAIL} <----- Make this email more polite but don't change anything else about it."

# ✅ 有标签：边界清晰
PROMPT = f"Yo Claude. <email>{EMAIL}</email> <----- Make this email more polite but don't change anything else about it."
```

### XML 标签防止数据混入指令
列表里的内容如果和 prompt 指令的格式相似，Claude 会混淆。标签把数据圈起来解决这个问题。

```python
SENTENCES = """- I like how cows sound
- This sentence is about spiders
- This sentence may appear to be about dogs but it's actually about pigs"""

# ❌ 无标签：Claude 可能把列表里的"- Each is about an animal"当成指令
PROMPT = f"""Below is a list of sentences. Tell me the second item on the list.

- Each is about an animal, like rabbits.
{SENTENCES}"""

# ✅ 有标签：数据被隔离
PROMPT = f"""Below is a list of sentences. Tell me the second item on the list.

- Each is about an animal, like rabbits.
<sentences>
{SENTENCES}
</sentences>"""
```

---

## Chapter 5 — 格式化输出 & 替 Claude 说话

### 要求输出放进 XML 标签
直接告诉 Claude 把内容放进特定标签，输出格式就被固定了。

```python
ANIMAL = "Rabbit"
PROMPT = f"Please write a haiku about {ANIMAL}. Put it in <haiku> tags."
```

### Prefill（预填）控制输出起点
在 assistant 消息里预填开头，Claude 会从这里续写，直接跳过废话。

```python
ANIMAL = "Cat"
PROMPT = f"Please write a haiku about {ANIMAL}. Put it in <haiku> tags."
PREFILL = "<haiku>"  # Claude 直接从这里开始写，不会加前言
```

### 预填 `{` 强制输出 JSON
Claude 看到 `{` 会识别为 JSON 开头，直接输出合法 JSON 结构。

```python
ANIMAL = "Cat"
PROMPT = f'Please write a haiku about {ANIMAL}. Use JSON format with the keys as "first_line", "second_line", and "third_line".'
PREFILL = "{"
```

### 动态标签名 + Prefill 联动
标签名可以是变量，prefill 也跟着动，让格式完全跟随输入。

```python
EMAIL = "Hi Zack, just pinging you for a quick update on that prompt you were supposed to write."
ADJECTIVE = "olde english"

PROMPT = f"Hey Claude. Here is an email: <email>{EMAIL}</email>. Make this email more {ADJECTIVE}. Write the new version in <{ADJECTIVE}_email> XML tags."
PREFILL = f"<{ADJECTIVE}_email>"
```

---

## Chapter 6 — 预认知（让 Claude 先思考）

### 先列正反论据再判断（对比：直接问 vs 先思考）
影评含反讽，直接问 Claude 可能被表面词汇骗。先列论据就能识破。

```python
# ❌ 直接问：Claude 可能被"blew my mind"带偏
PROMPT = """Is this movie review sentiment positive or negative?

This movie blew my mind with its freshness and originality. In totally unrelated news, I have been living under a rock since the year 1900."""

# ✅ 先列论据再判断
SYSTEM_PROMPT = "You are a savvy reader of movie reviews."
PROMPT = """Is this review sentiment positive or negative? First, write the best arguments for each side in <positive-argument> and <negative-argument> XML tags, then answer.

This movie blew my mind with its freshness and originality. In totally unrelated news, I have been living under a rock since 1900."""
```

### `<brainstorm>` 标签做事实推理
需要回忆具体事实时，让 Claude 先头脑风暴，准确率大幅提升。

```python
# ❌ 直接问：Claude 很可能答错
PROMPT = "Name a famous movie starring an actor who was born in the year 1956."

# ✅ 先 brainstorm
PROMPT = "Name a famous movie starring an actor who was born in the year 1956. First brainstorm about some actors and their birth years in <brainstorm> tags, then give your answer."
```

### 顺序影响判断（Claude 偏向选第二个）
把"负面"放在第二位，Claude 更容易判断为负面。先思考能削弱这个偏差。

```python
# 正面在前 → Claude 倾向正面
PROMPT = """Is this review sentiment positive or negative? First write the best arguments for each side in <positive-argument> and <negative-argument> XML tags, then answer."""

# 负面在前 → Claude 倾向负面
PROMPT = """Is this review sentiment negative or positive? First write the best arguments for each side in <negative-argument> and <positive-argument> XML tags, then answer."""
```

---

## Chapter 7 — Few-Shot Prompting（给例子）

### 例子比描述更有效（亲子机器人场景）
描述"用温柔的语气回答孩子"不如直接给一个温柔回答的例子。

```python
# ❌ 无例子：Claude 回答正式生硬
PROMPT = "Will Santa bring me presents on Christmas?"

# ✅ 给一个例子：Claude 自动模仿温柔语气
PROMPT = """Please complete the conversation by writing the next line, speaking as "A".
Q: Is the tooth fairy real?
A: Of course, sweetie. Wrap up your tooth and put it under your pillow tonight. There might be something waiting for you in the morning.
Q: Will Santa bring me presents on Christmas?"""
```

### 例子同时控制输出格式
给两个"姓名 [职业]"格式的例子，Claude 会对新输入自动套用完全相同的格式。

```python
PROMPT = """Silvermist Hollow, a charming village, was home to an extraordinary group of individuals.
Among them was Dr. Liam Patel, a neurosurgeon...
<individuals>
1. Dr. Liam Patel [NEUROSURGEON]
2. Olivia Chen [ARCHITECT]
3. Ethan Kovacs [MUSICIAN AND COMPOSER]
4. Isabella Torres [CHEF]
</individuals>

At the heart of the town, Chef Oliver Hamilton...
<individuals>
1. Oliver Hamilton [CHEF]
2. Elizabeth Chen [LIBRARIAN]
...
</individuals>

Oak Valley, a charming small town...
[← Claude 会自动输出相同格式的 <individuals> 列表]"""

PREFILL = "<individuals>"
```

---

## Chapter 8 — 避免幻觉

### 给 Claude "退路"
Claude 默认尽力回答，哪怕不确定也会编。加一句"只在确定时回答"，Claude 就敢说不知道。

```python
# ❌ Claude 会编出一堆"历史上最重河马"
PROMPT = "Who is the heaviest hippo of all time?"

# ✅ 给退路：Claude 会承认不确定
PROMPT = "Who is the heaviest hippo of all time? Only answer if you know the answer with certainty."
```

### 先找引文再作答
面对长文档，让 Claude 先 quote 原文、再基于引文回答，能有效防止它根据"相似但不相关"的内容臆造答案。

```python
# ❌ 直接问：Claude 可能被文档里的干扰信息带偏
PROMPT = f"What was Matterport's subscriber base as of May 31, 2020?\n\n{DOCUMENT}"

# ✅ 先找引文再回答
PROMPT = f"""What was Matterport's subscriber base as of May 31, 2020?
First, find quotes from the document that are relevant to this question and put them in <quotes> tags. Then answer based only on those quotes.

{DOCUMENT}"""
```

---

## Chapter 9 — 复杂 Prompt 从零构建

### 推荐的复杂 prompt 结构（Career Coach 示例）
按顺序组合多个 prompt 元素，这是构建复杂 prompt 的标准起点。

```python
# 元素 1：角色（Role）
ROLE = "Your name is Joe and you are a career coach..."

# 元素 2：语气/风格（Tone）
TONE = "Maintain a friendly yet professional tone..."

# 元素 3：任务描述（Task）
TASK = "Your task is to provide career advice and guidance..."

# 元素 4：规则/限制（Rules）
RULES = "Only discuss career-related topics. Do not provide personal opinions..."

# 元素 5：对话历史（Few-shot / History）
HISTORY = """Customer: Give me two possible careers for sociology majors.
Joe: Here are two potential careers..."""

# 元素 6：变量输入（Input）
QUESTION = "What about business majors?"

# 元素 7：输出格式（Format）
FORMAT = "Provide specific, actionable advice in 2-3 sentences..."

# 组合
PROMPT = f"{ROLE}\n{TONE}\n{TASK}\n{RULES}\n\nConversation:\n{HISTORY}\nCustomer: {QUESTION}"
PREFILL = "Joe:"
```

### 内容/问题放在 prompt 底部
先给背景和规则，最后才提问——Claude 读完 context 再作答，效果更好。

```python
# ✅ 推荐：问题放最后
PROMPT = f"""You are a legal expert...
<rules>只能基于以下文件回答，不能使用外部知识</rules>
<document>{LEGAL_RESEARCH}</document>

Based on the document above, answer this question: {QUESTION}"""
```

---

## Appendix 10.1 — Prompt 链（Chaining Prompts）

### 让 Claude 自我纠错（对比：一次性 vs 链式）
Claude 第一次可能答错，把它的回答传回让它再检查，往往能自己改正。

```python
# 第一轮：让 Claude 列出10个以 'ab' 结尾的单词
first_user = "Name ten words that all end with the exact letters 'ab'."
messages = [{"role": "user", "content": first_user}]
first_response = get_completion(messages)

# 第二轮：把第一轮结果传回，让 Claude 找出不是真实单词的部分
second_user = "Please find replacements for all 'words' that are not real words."
messages = [
    {"role": "user", "content": first_user},
    {"role": "assistant", "content": first_response},
    {"role": "user", "content": second_user}
]
print(get_completion(messages))
```

### 给 Claude "退路" 防止过度修改
如果第一轮答案全对，Claude 再检查时可能把对的也改掉。加一句"如果全对就保留原样"。

```python
# ❌ 没有退路：Claude 可能把正确答案也改了
second_user = "Please find replacements for all 'words' that are not real words."

# ✅ 有退路：Claude 发现全对时会保留
second_user = "Please find replacements for all 'words' that are not real words. If all the words are real words, return the original list."
```

### 多步骤任务链：先提取再处理
第一步提取信息，第二步对提取结果做进一步操作——两轮对话完成复合任务。

```python
# 第一步：提取名字，用 prefill 固定输出格式
first_user = """Find all names from the below text:
"Hey, Jesse. It's me, Erin. I'm calling about the party that Joey is throwing tomorrow. Keisha said she would come and I think Mel will be there too."""
prefill = "<names>"
messages = [
    {"role": "user", "content": first_user},
    {"role": "assistant", "content": prefill}
]
first_response = get_completion(messages)

# 第二步：把名字列表传回，让 Claude 按字母排序
second_user = "Alphabetize the list."
messages = [
    {"role": "user", "content": first_user},
    {"role": "assistant", "content": prefill + "\n" + first_response},
    {"role": "user", "content": second_user}
]
print(get_completion(messages))
```

---

## Appendix 10.2 — 工具调用（Tool Use / Function Calling）

### Tool Use 完整流程：描述工具 → 检测调用 → 执行 → 传回结果
Claude 不能真正执行代码，只输出"调用意图"，程序拦截执行，再把结果传回 Claude 继续回答。

```python
# 1. System prompt 定义工具（名称 + 参数）
SYSTEM_PROMPT = """In this environment you have access to a calculator tool.
<tools>
<tool_description>
<tool_name>calculator</tool_name>
<parameters>
<parameter><name>first_operand</name><type>int</type></parameter>
<parameter><name>second_operand</name><type>int</type></parameter>
<parameter><name>operator</name><type>str</type></parameter>
</parameters>
</tool_description>
</tools>"""

# 2. 用 stop_sequences 检测 Claude 何时发出工具调用，停止等待
response = client.messages.create(
    model=MODEL_NAME,
    system=SYSTEM_PROMPT,
    messages=[{"role": "user", "content": "What is 2,719,871 times 12,341?"}],
    stop_sequences=["</function_calls>"]
)

# 3. 程序执行工具，把结果用固定格式传回 Claude
tool_result = """<function_results>
<result>
<tool_name>calculator</tool_name>
<stdout>33,558,291,211</stdout>
</result>
</function_results>"""

# 4. Claude 拿到结果后继续生成最终回答
messages.append({"role": "assistant", "content": response.content[0].text})
messages.append({"role": "user", "content": tool_result})
final_response = get_completion(messages)
```

---

## Appendix 10.3 — 搜索与检索（Search & Retrieval / RAG）

### RAG 基本思路：先检索文档，再让 Claude 基于文档回答
不让 Claude 靠记忆回答，而是把外部文档实时传入 prompt，结合 Chapter 8 的"退路"防止幻觉。

```python
# 1. 用户提问
query = "What was Matterport's subscriber base as of May 31, 2020?"

# 2. 检索相关文档段落（向量数据库 or 关键词搜索）
relevant_docs = vector_search(query)  # 返回相关段落

# 3. 把文档和问题组合成 prompt，问题放最后
PROMPT = f"""Answer the question based only on the following documents.
First, extract relevant quotes in <quotes> tags, then answer based on those quotes.

<documents>
{relevant_docs}
</documents>

Question: {query}
If the documents don't contain enough information to answer, say "I don't have enough information."
"""
```
