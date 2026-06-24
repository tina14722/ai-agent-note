# Anthropic Courses 速查（扩展版）

> 每个知识点配真实代码示例
> 速查表版本 → [[Anthropic Courses 速查]]

---

## API Fundamentals — Getting Started

### Python 版本要求
Claude SDK 需要 Python 3.7.1 以上，确保环境版本符合要求。

```bash
python --version
```

### 安装 SDK
通过 pip 安装官方 Python SDK，可在 notebook 内或命令行执行。

```bash
pip install anthropic
```

### 获取 API Key
在 Anthropic Console 注册账号后创建 API Key，Key 创建后只显示一次，务必立即复制保存。

### API Key 安全存储
不要将 Key 硬编码在代码中，应存入 `.env` 文件并通过 `python-dotenv` 加载，防止泄露到版本控制。

```bash
# .env 文件内容
ANTHROPIC_API_KEY=put-your-api-key-here
```

### 加载环境变量
用 `load_dotenv()` 加载 `.env` 文件，再用 `os.getenv()` 读取 Key 值。

```python
from dotenv import load_dotenv
import os

load_dotenv()
my_api_key = os.getenv("ANTHROPIC_API_KEY")
```

### 创建 Client
`Anthropic()` 构造函数会自动读取 `ANTHROPIC_API_KEY` 环境变量，无需手动传入。

```python
from anthropic import Anthropic

client = Anthropic()  # 自动读取环境变量中的 API Key
```

### 发送第一条消息
通过 `client.messages.create()` 发送请求，必须指定 model、max_tokens 和 messages 列表。

```python
response = client.messages.create(
    model="claude-3-haiku-20240307",
    max_tokens=1000,
    messages=[
        {"role": "user", "content": "Hi there! Please write me a haiku about a pet chicken"}
    ]
)
```

### 读取回复文本
Claude 的回复文本藏在 `response.content[0].text` 字段里，是一个字符串。

```python
print(response.content[0].text)
```

---

## API Fundamentals — Messages Format

### messages 参数结构
messages 是一个字典列表，每条消息必须包含 `role` 和 `content` 两个字段，就像 HTTP 请求的 body 结构一样固定。

```python
messages = [
    {"role": "user", "content": "Hello Claude!"}
]
```

### 消息必须交替出现
user 和 assistant 消息必须严格交替，违反规则会报错。这相当于请求/响应协议——必须一问一答。

```python
# 正确：user → assistant → user
messages = [
    {"role": "user", "content": "Hello!"},
    {"role": "assistant", "content": "Hi there!"},
    {"role": "user", "content": "How are you?"},
]
```

### 必须以 user 开头
messages 列表第一条必须是 user 消息，以 assistant 开头会报错。

```python
# 错误示例（会报错）
messages = [{"role": "assistant", "content": "Hello there!"}]
```

### 响应对象 Message 的结构
API 返回一个 `Message` 对象，包含多个有用字段。

```python
# 完整响应结构示例
# Message(
#   id='msg_xxx',
#   content=[ContentBlock(text='...', type='text')],
#   model='claude-3-haiku-20240307',
#   role='assistant',
#   stop_reason='end_turn',
#   usage=Usage(input_tokens=19, output_tokens=8)
# )
print(response.content[0].text)    # 获取文本
print(response.usage.input_tokens) # 获取输入 token 数
```

### 预填充 assistant 回复（Prefill）
在 messages 末尾放一条 assistant 消息，Claude 会从该内容续写，可精确控制输出格式和起始内容。

```python
response = client.messages.create(
    model="claude-3-haiku-20240307",
    max_tokens=500,
    messages=[
        {"role": "user", "content": "Generate a beautiful haiku"},
        {"role": "assistant", "content": "calming mountain air"}  # Claude 从这里续写
    ]
)
# 拼接完整输出
full_haiku = "calming mountain air" + response.content[0].text
```

### Few-shot 提示
在 messages 中插入示例对话（伪造的历史），让 Claude 学习期望的输出格式，无需在 prompt 中长篇描述格式要求。

```python
response = client.messages.create(
    model="claude-3-haiku-20240307",
    max_tokens=500,
    messages=[
        {"role": "user", "content": "Pickles are disgusting."},
        {"role": "assistant", "content": "NEGATIVE"},
        {"role": "user", "content": "I love pickles so much!"},
        {"role": "assistant", "content": "POSITIVE"},
        {"role": "user", "content": "Just tried the new spicy pickles, my taste buds are dancing!"},
        # Claude 会继续输出 POSITIVE
    ]
)
print(response.content[0].text)  # POSITIVE
```

### 构建多轮 Chatbot
维护一个 messages 列表，每轮对话后将 user 和 assistant 消息都追加进去，下次调用时传入完整历史即可保留上下文。

```python
conversation_history = []

while True:
    user_input = input("User: ")
    if user_input.lower() == "quit":
        break
    
    conversation_history.append({"role": "user", "content": user_input})
    
    response = client.messages.create(
        model="claude-3-haiku-20240307",
        messages=conversation_history,
        max_tokens=500
    )
    
    assistant_response = response.content[0].text
    print(f"Assistant: {assistant_response}")
    conversation_history.append({"role": "assistant", "content": assistant_response})
```

---

## API Fundamentals — Models

### 模型选择三要素
选模型时需要综合权衡能力、速度、成本，就像选数据库引擎——没有绝对最好，只有最适合当前场景的。

### 各模型定位
Claude 家族中，Haiku 最快最便宜，Opus 最强最贵，Sonnet 和 3.5 Sonnet 处于中间层。

```python
# 各模型 ID 示例
models = [
    "claude-3-5-sonnet-20240620",  # 综合最强，推荐生产环境
    "claude-3-opus-20240229",       # 能力强，速度慢
    "claude-3-sonnet-20240229",     # 中间平衡
    "claude-3-haiku-20240307",      # 最快最便宜，适合原型
]
```

### 速度对比
可以通过计时对比不同模型的响应速度，Haiku 比 Opus 快约 5 倍。

```python
import time

start_time = time.time()
response = client.messages.create(
    model="claude-3-haiku-20240307",
    max_tokens=500,
    messages=[{"role": "user", "content": "Explain photosynthesis briefly."}]
)
end_time = time.time()

tokens = response.usage.output_tokens
time_per_token = (end_time - start_time) / tokens
print(f"Time per token: {time_per_token:.3f}s")
```

### 推荐选型策略：先 Haiku 再升级
开发阶段先用 Haiku 快速迭代，通过评估发现能力不足时再升级，避免一开始就承担高成本。

```python
# 开发阶段
model = "claude-3-haiku-20240307"

# 生产/高精度场景再升级
# model = "claude-3-5-sonnet-20240620"
```

### 评估驱动选型
应针对自己的具体任务建立评估集，用数据（如正确率）来客观决定用哪个模型，而非凭感觉。

```python
# 对同一问题多次调用，统计正确率
answers = []
for _ in range(7):
    response = client.messages.create(
        model="claude-3-haiku-20240307",
        max_tokens=100,
        messages=[{"role": "user", "content": "What is 2+2? Respond with a number only."}]
    )
    answers.append(response.content[0].text)
print(answers)  # 分析答案分布
```

---

## API Fundamentals — Parameters

### 三个必填参数
每次调用 `messages.create()` 都必须提供 `model`、`max_tokens`、`messages`，缺一报错。

```python
response = client.messages.create(
    model="claude-3-haiku-20240307",  # 必填
    max_tokens=1000,                   # 必填
    messages=[{"role": "user", "content": "Hi"}]  # 必填
)
```

### token 的概念
模型不按词处理文本，而是按 token（词片段）处理，英文约 3.5 字符 = 1 token，中文每字约 1-2 token。模型逐 token 生成输出。

### max_tokens 作用与截断
`max_tokens` 设置输出上限，超过则截断，`stop_reason` 会变成 `"max_tokens"`。

```python
# 设置过小会截断
response = client.messages.create(
    model="claude-3-haiku-20240307",
    max_tokens=10,  # 只允许生成 10 个 token
    messages=[{"role": "user", "content": "Write me a poem"}]
)
print(response.stop_reason)  # "max_tokens" — 被截断了
print(response.content[0].text)  # 只有片段
```

### stop_reason 字段
通过检查 `stop_reason` 判断响应是否完整。

```python
response = client.messages.create(...)
if response.stop_reason == "end_turn":
    print("响应完整")
elif response.stop_reason == "max_tokens":
    print("响应被截断，需增大 max_tokens")
```

### stop_sequences 参数
指定停止词列表，模型生成到任意一个时立即停止，**停止词本身不包含在输出中**。

```python
response = client.messages.create(
    model="claude-3-haiku-20240307",
    max_tokens=500,
    messages=[{"role": "user", "content": "Generate a JSON object for a person."}],
    stop_sequences=["}"]  # 遇到 } 就停止
)
print(response.stop_reason)    # "stop_sequence"
print(response.stop_sequence)  # "}" — 哪个触发了停止
# 注意：输出不含 }，如需完整 JSON 需手动拼接
result = response.content[0].text + "}"
```

### temperature 参数
控制随机性：0 趋近确定性输出，1 更有创意；默认值为 1。

```python
# temperature=0：同一问题多次调用结果基本相同
response = client.messages.create(
    model="claude-3-haiku-20240307",
    max_tokens=100,
    messages=[{"role": "user", "content": "Come up with a name for an alien planet. Respond with a single word."}],
    temperature=0  # 确定性输出，适合分析/结构化任务
)

# temperature=1（默认）：每次结果不同，适合创意任务
response = client.messages.create(
    model="claude-3-haiku-20240307",
    max_tokens=100,
    messages=[{"role": "user", "content": "Come up with a name for an alien planet. Respond with a single word."}],
    temperature=1  # 创意输出
)
```

### system 参数
可选，设置全局角色和上下文，会影响整个对话中所有回复。角色/语气/背景放 system，详细指令放第一条 user 消息。

```python
response = client.messages.create(
    model="claude-3-haiku-20240307",
    max_tokens=1000,
    system="You are a helpful foreign language tutor that always responds in French.",
    messages=[{"role": "user", "content": "Hey there, how are you?!"}]
)
print(response.content[0].text)  # 回复会是法语
```

---

## API Fundamentals — Streaming

### 流式 vs 非流式
非流式需要等待所有内容生成完才返回，像等待 HTTP 完整响应；流式逐 token 返回，像 Server-Sent Events，可以边生成边展示给用户。

### 开启流式
只需在 `messages.create()` 加 `stream=True`，返回一个可迭代的 Stream 对象。

```python
stream = client.messages.create(
    messages=[{"role": "user", "content": "Write a short essay about cats"}],
    model="claude-3-haiku-20240307",
    max_tokens=800,
    stream=True,
)
```

### 流式事件类型与顺序
流式响应按固定顺序发出多种事件：MessageStart → ContentBlockStart → 多个 ContentBlockDelta → ContentBlockStop → MessageDelta → MessageStop。

```python
for event in stream:
    print(event.type)
# 输出顺序：message_start, content_block_start, content_block_delta (多次), content_block_stop, message_delta, message_stop
```

### 获取生成文本并实时打印
监听 `content_block_delta` 事件，用 `end=""` 和 `flush=True` 实现流式显示效果。

```python
for event in stream:
    if event.type == "content_block_delta":
        print(event.delta.text, end="", flush=True)
```

### 从流中获取 token 用量
input_tokens 在 MessageStartEvent 中，output_tokens 在 MessageDeltaEvent 中。

```python
for event in stream:
    if event.type == "message_start":
        print(f"Input tokens: {event.message.usage.input_tokens}")
    elif event.type == "content_block_delta":
        print(event.delta.text, end="", flush=True)
    elif event.type == "message_delta":
        print(f"\nOutput tokens: {event.usage.output_tokens}")
```

### TTFT（首 token 时间）对比
流式大幅降低 TTFT，总生成时间不变，但用户感知到的等待时间从几十秒降到不到 2 秒。

```python
import time

# 测量流式 TTFT
start_time = time.time()
have_first_token = False
for event in stream:
    if event.type == "content_block_delta" and not have_first_token:
        ttft = time.time() - start_time
        have_first_token = True
        print(f"TTFT: {ttft:.3f}s")  # 流式约 0.5s，非流式约 4~47s
```

### client.messages.stream() 高级接口
SDK 提供的上下文管理器接口，`text_stream` 自动过滤只输出文本 delta，`get_final_message()` 在流结束后获取完整消息。

```python
from anthropic import AsyncAnthropic

client = AsyncAnthropic()

async def stream_demo():
    async with client.messages.stream(
        max_tokens=1024,
        messages=[{"role": "user", "content": "Write a sonnet about orchids"}],
        model="claude-3-opus-20240229",
    ) as stream:
        async for text in stream.text_stream:
            print(text, end="", flush=True)
    
    final_message = await stream.get_final_message()
    print(f"\nTotal output tokens: {final_message.usage.output_tokens}")
```

### 自定义流式事件处理器
继承 `AsyncMessageStream` 并实现回调方法，可以对不同事件做自定义处理。

```python
from anthropic import AsyncAnthropic, AsyncMessageStream

class MyStream(AsyncMessageStream):
    async def on_text(self, text, snapshot):
        # 每收到一段文本时触发
        print(text, end="", flush=True)
    
    async def on_stream_event(self, event):
        # 每个事件都触发
        print(f"Event: {event.type}")

async with client.messages.stream(
    max_tokens=100,
    messages=[{"role": "user", "content": "Hello"}],
    model="claude-3-opus-20240229",
    event_handler=MyStream,
) as stream:
    message = await stream.get_final_message()
```

---

## API Fundamentals — Vision

### content 内容块列表
`content` 字段除了字符串，还可以是内容块列表，这是传图片的基础格式。

```python
# 纯文字的两种写法等价
{"role": "user", "content": "Tell me a joke"}
{"role": "user", "content": [{"type": "text", "text": "Tell me a joke"}]}
```

### 本地图片处理与图像内容块格式
读取本地图片 → base64 编码 → 构造图像内容块。

```python
import base64
import mimetypes

def create_image_message(image_path):
    with open(image_path, "rb") as image_file:
        binary_data = image_file.read()
    
    base64_string = base64.b64encode(binary_data).decode('utf-8')
    mime_type, _ = mimetypes.guess_type(image_path)
    
    return {
        "type": "image",
        "source": {
            "type": "base64",
            "media_type": mime_type,  # "image/png", "image/jpeg" 等
            "data": base64_string
        }
    }
```

### URL 图片处理
用 httpx 请求远程图片，同样编码成 base64 后构造图像块。

```python
import base64
import httpx

def get_image_from_url(image_url):
    image_content = httpx.get(image_url).content
    image_data = base64.b64encode(image_content).decode("utf-8")
    ext = image_url.split(".")[-1].lower()
    media_type = f"image/{'jpeg' if ext == 'jpg' else ext}"
    return {
        "type": "image",
        "source": {"type": "base64", "media_type": media_type, "data": image_data}
    }
```

### 图文混合 prompt
在 content 列表中同时放图片块和文字块。

```python
messages = [
    {
        "role": "user",
        "content": [
            create_image_message("./photo.png"),
            {"type": "text", "text": "What could this person have done to prevent this?"}
        ]
    }
]
response = client.messages.create(
    model="claude-3-5-sonnet-20240620",
    max_tokens=2048,
    messages=messages
)
```

### 多图输入与标注技巧
多图时在每张图前加文字标注，弱模型也能正确区分各图。

```python
messages = [
    {
        "role": "user",
        "content": [
            {"type": "text", "text": "Image 1:"},
            create_image_message('./animal1.png'),
            {"type": "text", "text": "Image 2:"},
            create_image_message('./animal2.png'),
            {"type": "text", "text": "What are these animals?"}
        ]
    }
]
```

### 视觉 prompt 技巧：具体化指令
告知 Claude 其为某领域专家，并指示其逐步思考，可大幅提升识别精度。

```python
{"type": "text", "text": """You have perfect vision and pay great attention to detail 
which makes you an expert at counting objects in images. How many people are in this picture? 
Some may be partially obscured. Before providing the answer in <answer> tags, 
think step by step in <thinking> tags."""}
```

### 视觉 prompt 技巧：few-shot 示例
用对话历史提供输入/输出示例，引导 Claude 输出特定结构（如 JSON）。

```python
messages = [
    {
        "role": "user",
        "content": [
            create_image_message("./slide1.png"),
            {"type": "text", "text": "Generate a JSON representation of this slide."}
        ]
    },
    {
        "role": "assistant",
        "content": '{"background": "#F2E0BD", "title": "Haiku", "body": "...", "image": "..."}'
    },
    {
        "role": "user",
        "content": [
            create_image_message("./slide2.png"),  # 真正要处理的图
            {"type": "text", "text": "Generate a JSON representation of this slide."}
        ]
    }
]
```

### 分页处理多页文档
逐页转录再汇总，比一次传多页效果更好。

```python
def summarize_paper(pages):
    complete_text = ""
    for page in pages:
        response = client.messages.create(
            model="claude-3-5-sonnet-20240620",
            max_tokens=5000,
            messages=[{
                "role": "user",
                "content": [
                    create_image_message(page),
                    {"type": "text", "text": "Transcribe the text from this page accurately."}
                ]
            }]
        )
        complete_text += response.content[0].text
    
    summary_response = client.messages.create(
        model="claude-3-5-sonnet-20240620",
        max_tokens=2000,
        messages=[{"role": "user", "content": f"Summarize this paper: {complete_text}"}]
    )
    return summary_response.content[0].text
```

---

## Prompt Engineering Tutorial — Basic Prompt Structure

### Messages API 必填参数
调用 Claude Messages API 的最小配置需要三个必填参数：`model`、`max_tokens`、`messages`。

```python
import anthropic

client = anthropic.Anthropic(api_key=API_KEY)

response = client.messages.create(
    model="claude-3-haiku-20240307",
    max_tokens=2000,
    messages=[
        {"role": "user", "content": "Hi Claude, how are you?"}
    ]
)
print(response.content[0].text)
```

### messages 格式要求
每条消息必须包含 `role`（只能是 "user" 或 "assistant"）和 `content` 字段；缺少任意一个都会报错。

### 消息角色交替规则
user 和 assistant 消息必须严格交替出现，且第一条必须是 user。连续两条 user 消息会触发 API 错误。

```python
# 错误示例：连续两条 user 消息
response = client.messages.create(
    model=MODEL_NAME,
    max_tokens=2000,
    messages=[
        {"role": "user", "content": "What year was Celine Dion born in?"},
        {"role": "user", "content": "Also, can you tell me some other facts about her?"}
    ]
)
# 上面会报错，必须在两条 user 消息之间插入 assistant 消息
```

### system 参数（可选）
系统提示独立于 messages 列表，通过 `system` 参数传入，为 Claude 提供角色设定、上下文和全局指令。

```python
response = client.messages.create(
    model=MODEL_NAME,
    max_tokens=2000,
    temperature=0.0,
    system="Your answer should always be a series of critical thinking questions that further the conversation. Do not actually answer the user question.",
    messages=[
        {"role": "user", "content": "Why is the sky blue?"}
    ]
)
print(response.content[0].text)
```

### get_completion 辅助函数
教程中封装了 `get_completion()` 辅助函数，简化单次调用，接受 prompt 字符串和可选 system_prompt，返回文本。

```python
def get_completion(prompt: str, system_prompt=""):
    message = client.messages.create(
        model=MODEL_NAME,
        max_tokens=2000,
        temperature=0.0,
        system=system_prompt,
        messages=[
            {"role": "user", "content": prompt}
        ]
    )
    return message.content[0].text
```

### max_tokens 是硬上限
`max_tokens` 仅设置生成上限，模型自然结束时会提前停止；若达到上限则在词/句中间截断，响应可能不完整。

---

## Prompt Engineering Tutorial — Being Clear and Direct

### Claude 无隐含上下文
Claude 只根据字面指令执行，没有额外上下文。像培训新员工一样，你解释得越清楚，Claude 的输出越准确。

### 清晰直接黄金法则
把 prompt 给同事看，如果他们照做能得到你想要的结果，Claude 也能做到；如果他们感到困惑，Claude 也会困惑。

### 跳过前言（Skip the preamble）
Claude 默认会在回答前加入引导语（如"Here is a haiku about robots:"），若不需要，直接在 prompt 中说明。

```python
# 默认有前言
PROMPT = "Write a haiku about robots."

# 跳过前言
PROMPT = "Write a haiku about robots. Skip the preamble; go straight into the poem."
```

### 强制 Claude 做出唯一决定
Claude 默认避免主观判断，列出多种可能性。若需要它选择唯一答案，需明确要求。

```python
# Claude 会列出多人
PROMPT = "Who is the best basketball player of all time?"

# Claude 会给出唯一答案
PROMPT = "Who is the best basketball player of all time? Yes, there are differing opinions, but if you absolutely had to pick one player, who would it be?"
```

### 明确输出格式
若只想要纯文本输出（如只有名字，无标点），需在 prompt 中显式说明格式约束。

```python
PROMPT = "Who is the best basketball player of all time? Respond with ONLY the player's name, no other words or punctuation."
```

### 控制输出长度
若需要长响应，直接在 prompt 中指定最低字数或要求详尽展开。

```python
PROMPT = "Write a detailed short story about a robot learning to feel emotions. Include character development, plot twists, and a resolution. Write at least 1000 words."
```

---

## Prompt Engineering Tutorial — Role Prompting

### 角色提示定义
通过为 Claude 指定特定角色（"You are a ..."），可以改变其回答的语气、风格、内容，甚至提升推理能力。

### 角色提示改变语气和风格

```python
# 无角色提示：中性回答
PROMPT = "In one sentence, what do you think about skateboarding?"
print(get_completion(PROMPT))
# 输出：Skateboarding is an exciting and creative sport...

# 有角色提示：以猫的视角回答
SYSTEM_PROMPT = "You are a cat."
PROMPT = "In one sentence, what do you think about skateboarding?"
print(get_completion(PROMPT, SYSTEM_PROMPT))
# 输出类似：Those wheeled contraptions are simply obstacles in my sunbathing spots...
```

### 角色可以放在 system prompt 或 user 消息中
角色指定既可以通过 `system` 参数传入，也可以直接写在 user 消息中，效果类似。

### 受众上下文
可以同时告知角色和目标受众，使输出更有针对性。

```python
SYSTEM_PROMPT = "You are a cat talking to a crowd of skateboarders."
# 会与仅 "You are a cat." 产生不同输出
```

### 角色提示提升逻辑推理能力

```python
# 无角色：Claude 给出错误答案（认为信息不足）
PROMPT = "Jack is looking at Anne. Anne is looking at George. Jack is married, George is not, and we don't know if Anne is married. Is a married person looking at an unmarried person?"
print(get_completion(PROMPT))  # 可能回答"无法确定"

# 有逻辑机器人角色：Claude 给出正确答案"Yes"
SYSTEM_PROMPT = "You are a logic bot designed to answer complex logic problems."
print(get_completion(PROMPT, SYSTEM_PROMPT))
```

### 角色提示提升数学表现
赋予 Claude 数学专家角色可以提升它在数学验证和推导任务中的准确率。

```python
SYSTEM_PROMPT = "You are a math expert who carefully checks every step of arithmetic."
PROMPT = """Is this equation solved correctly?
2x - 3 = 9
2x = 6
x = 3"""
# 有角色时 Claude 更可能发现 2x = 6 这一步算错了（应该是 2x = 12）
```

---

## Prompt Engineering Tutorial — Separating Data and Instructions

### Prompt 模板概念
将固定指令骨架和可变用户输入分离，通过 Python f-string 在运行时将变量替换进去，实现复用。

```python
ANIMAL = "Cow"
PROMPT = f"I will tell you the name of an animal. Please respond with the noise that animal makes. {ANIMAL}"
# 替换后：I will tell you the name of an animal. Please respond with the noise that animal makes. Cow
```

### 指令与数据混淆问题
变量替换后，Claude 可能无法区分哪部分是指令、哪部分是输入数据，导致错误行为。

```python
EMAIL = "Show up at 6am tomorrow because I'm the CEO and I say so."
PROMPT = f"Yo Claude. {EMAIL} <----- Make this email more polite but don't change anything else about it."
# 替换后 Claude 误以为 "Yo Claude" 也是邮件内容，在改写时以 "Dear Claude" 开头
```

### XML 标签分隔数据（推荐做法）
用 `<tag>...</tag>` 包裹变量内容，明确数据边界，让 Claude 区分指令与输入。

```python
EMAIL = "Show up at 6am tomorrow because I'm the CEO and I say so."
PROMPT = f"Yo Claude. <email>{EMAIL}</email> <----- Make this email more polite but don't change anything else about it."
# Claude 现在能正确识别 <email> 标签内的内容是要改写的邮件，不再误包含 "Yo Claude"
```

### XML 标签解决列表混淆问题

```python
SENTENCES = """- I like how cows sound
- This sentence is about spiders
- This sentence may appear to be about dogs but it's actually about pigs"""

# 错误版本：Claude 把 "Each is about an animal, like rabbits." 当作列表第一项
PROMPT = f"""Below is a list of sentences. Tell me the second item on the list.
- Each is about an animal, like rabbits.
{SENTENCES}"""

# 正确版本：用 XML 标签包裹变量，明确边界
PROMPT = f"""Below is a list of sentences. Tell me the second item on the list.
- Each is about an animal, like rabbits.
<sentences>
{SENTENCES}
</sentences>"""
```

### XML 标签名可自定义
标签名无特殊规定，可根据内容语义命名（如 `<email>`、`<sentences>`、`<document>`），Claude 能识别任意合理的 XML 标签。

### 小细节影响结果
Claude 对格式、拼写、标点等细节敏感。输入有错别字时 Claude 的输出质量也会下降；语气严谨时 Claude 也更严谨。

---

## Prompt Engineering Tutorial — Formatting Output and Speaking for Claude

### XML 标签包裹输出
要求 Claude 将输出放入 XML 标签中，便于程序提取，同时减少多余的前言文字。

```python
ANIMAL = "Rabbit"
PROMPT = f"Please write a haiku about {ANIMAL}. Put it in <haiku> tags."
# Claude 输出：<haiku>Silver ears twitching...</haiku>
# 程序可用正则或 xml.etree 提取 <haiku> 内容
```

### 预填充 assistant 回复（Speaking for Claude / Prefill）
在 messages 末尾添加一条 `{"role": "assistant", "content": prefill}` 消息，Claude 会从该位置续写，相当于"替 Claude 说了开头"。

```python
def get_completion(prompt: str, system_prompt="", prefill=""):
    message = client.messages.create(
        model=MODEL_NAME,
        max_tokens=2000,
        temperature=0.0,
        system=system_prompt,
        messages=[
            {"role": "user", "content": prompt},
            {"role": "assistant", "content": prefill}  # prefill 在这里传入
        ]
    )
    return message.content[0].text

# 使用 prefill 直接跳入 XML 标签
PROMPT = "Please write a haiku about Cat. Put it in <haiku> tags."
PREFILL = "<haiku>"
print(get_completion(PROMPT, prefill=PREFILL))
# Claude 输出：Soft paws on the floor...  </haiku>（直接续写，无前言）
```

### prefill 强制 JSON 输出
以 `{` 作为 prefill，可促使 Claude 以 JSON 格式续写。

```python
PROMPT = 'Please write a haiku about Cat. Use JSON format with keys "first_line", "second_line", "third_line".'
PREFILL = "{"
print(get_completion(PROMPT, prefill=PREFILL))
# Claude 输出：  "first_line": "Soft paws on the floor", ...}
```

### prefill 强制特定观点
在 prefill 中写入结论，Claude 会为这个结论续写论据（即使它原本不会选这个答案）。

```python
PROMPT = "Who is the best basketball player of all time? Please choose one specific player."
PREFILL = "Stephen Curry is the best basketball player of all time because"
# Claude 会接着论证为什么 Curry 是最佳球员
```

### stop_sequences 结合 XML 节省 token
传入闭合 XML 标签作为 `stop_sequences`，Claude 在生成完 XML 内容后立即停止，避免产生多余的总结语。

```python
response = client.messages.create(
    model=MODEL_NAME,
    max_tokens=2000,
    stop_sequences=["</haiku>"],  # 遇到闭合标签立即停止
    messages=[{"role": "user", "content": "Write a haiku. Put it in <haiku> tags."}]
)
```

### 多变量 + 动态 XML 标签名
同一 prompt 可同时包含多个 XML 输入变量，输出标签名也可用 f-string 动态生成。

```python
EMAIL = "Hi Zack, just pinging you for an update."
ADJECTIVE = "olde english"
PROMPT = f"Here is an email: <email>{EMAIL}</email>. Make it more {ADJECTIVE}. Write in <{ADJECTIVE}_email> tags."
PREFILL = f"<{ADJECTIVE}_email>"
print(get_completion(PROMPT, prefill=PREFILL))
# 输出直接以 <olde english_email> 内容开始
```

---

## Prompt Engineering Tutorial — Precognition (Thinking Step by Step)

### 逐步思考提升准确性
对于复杂或模糊的任务，让 Claude 先思考推理过程再给出答案，准确率明显提升。思考必须"大声说出来"写入输出，仅在 prompt 中说"先想再说"但不让它输出思考内容是无效的。

### 用 XML 标签展开论证（CoT 模式）

```python
SYSTEM_PROMPT = "You are a savvy reader of movie reviews."
PROMPT = """Is this review sentiment positive or negative? First, write the best arguments for each side in <positive-argument> and <negative-argument> XML tags, then answer.

This movie blew my mind with its freshness and originality. In totally unrelated news, I have been living under a rock since 1900."""

print(get_completion(PROMPT, SYSTEM_PROMPT))
# Claude 先在 XML 标签内展开正反论据，再给出正确的"负面"判断
# 不加 CoT 时 Claude 会误判为"正面"
```

### `<brainstorm>` 标签先列举再作答

```python
PROMPT = "Name a famous movie starring an actor who was born in the year 1956. First brainstorm about some actors and their birth years in <brainstorm> tags, then give your answer."
print(get_completion(PROMPT))
# Claude 先列出几位演员及出生年份，验证后再给出正确答案
# 直接问时 Claude 可能给出出生年份错误的演员
```

### Claude 对顺序敏感（顺序偏差）
在要求 Claude 分析多个选项时，选项的顺序会影响它的最终选择。Claude 倾向于选择后出现的选项。

```python
# 先 positive 后 negative → Claude 倾向于得出"负面"结论
PROMPT = """First <positive-argument>, then <negative-argument>, then answer."""

# 先 negative 后 positive → Claude 倾向于得出"正面"结论
PROMPT = """First <negative-argument>, then <positive-argument>, then answer."""
```

### 分步思考修正事实性错误

```python
# 直接问：Claude 可能给出演员出生年份不对的答案
PROMPT = "Name a famous movie starring an actor who was born in the year 1956."

# 加入推理步骤：Claude 会验证出生年份后给出正确答案
PROMPT = "Name a famous movie starring an actor who was born in the year 1956. First brainstorm about some actors and their birth years in <brainstorm> tags, then give your answer."
```

---

## Prompt Engineering Tutorial — Few-Shot Prompting

### Few-shot 定义
在 prompt 中提供少量示例（"shots"），让 Claude 从示例中学习期望的输出风格或格式，而无需冗长的格式说明。

### 用示例控制语气和风格

```python
# 零示例：Claude 回答正式、机械
PROMPT = "Will Santa bring me presents on Christmas?"

# 提供示例：Claude 模仿温柔家长语气
PROMPT = """Please complete the conversation by writing the next line, speaking as "A".
Q: Is the tooth fairy real?
A: Of course, sweetie. Wrap up your tooth and put it under your pillow tonight. There might be something waiting for you in the morning.
Q: Will Santa bring me presents on Christmas?"""
# Claude 会用同样温柔的语气回答
```

### 用示例控制输出格式
在 prompt 中嵌入格式正确的示例，Claude 会按照示例的结构提取和格式化新内容，无需冗长的格式说明。

```python
PROMPT = """...（段落描述人物）...
<individuals>
1. Dr. Liam Patel [NEUROSURGEON]
2. Olivia Chen [ARCHITECT]
</individuals>

...（另一段描述人物）...
<individuals>
1. Oliver Hamilton [CHEF]
2. Elizabeth Chen [LIBRARIAN]
</individuals>

...（第三段，让 Claude 按相同格式提取）..."""

PREFILL = "<individuals>"
# Claude 会按示例格式提取第三段中的人物
```

### few-shot 示例嵌入 user 消息
few-shot 示例直接写在 user 消息内容里（可以是 Q/A 格式或示例块），无需特殊 API 参数。

### prefill 配合 few-shot 强制格式开头
用 prefill 提供格式的开始部分（如 `<individuals>`），Claude 会直接续写格式化内容，不添加前言。

---

## Prompt Engineering Tutorial — Avoiding Hallucinations

### 幻觉（Hallucination）问题
Claude 有时会生成不真实的信息（如发明从未存在的事实），因为它倾向于"尽可能帮助用户"。

### 给 Claude 退路（Give an out）
在 prompt 中明确说"只在确定知道答案时才回答"，让 Claude 知道不知道可以说不知道。

```python
# 直接问：Claude 可能编造最重的河马名字
PROMPT = "Who is the heaviest hippo of all time?"

# 给退路：Claude 会承认不确定
PROMPT = "Who is the heaviest hippo of all time? Only answer if you know the answer with certainty."
```

### 先提取证据再作答（Evidence-first）
处理长文档时，要求 Claude 先在 `<scratchpad>` 中提取最相关的引用，判断引用是否足以回答问题，再给出答案。

```python
PROMPT = """<question>What was Matterport's subscriber base on the precise date of May 31, 2020?</question>
Please read the below document. Then, in <scratchpad> tags, pull the most relevant quote from the document and consider whether it answers the user's question or whether it lacks sufficient detail. Then write a brief numerical answer in <answer> tags.

<document>
...（长文档内容）...
</document>"""

# Claude 在 scratchpad 中会意识到文档没有精确到 May 31, 2020 的数据，
# 从而正确回答"文档中没有此日期的精确数据"，而不是强行编造
```

### 问题放在文档之后（最佳实践）
把用户问题放在文档内容之后，避免 Claude 提前带着偏见阅读文档。

```python
# 推荐顺序：先文档，后问题
PROMPT = """<document>
...
</document>
<question>具体问题放在这里</question>"""
```

### 降低 temperature 减少幻觉
`temperature=0` 使输出更加确定性，减少随机性导致的幻觉，适合事实性问答场景。

```python
response = client.messages.create(
    model=MODEL_NAME,
    max_tokens=2000,
    temperature=0,  # 最确定性的输出
    messages=[{"role": "user", "content": PROMPT}]
)
```

---

## Prompt Engineering Tutorial — Complex Prompts from Scratch

### 复杂 Prompt 的 10 元素推荐结构
构建复杂 prompt 时，推荐使用以下 10 个元素（按顺序组合，非全部必填），先用多元素调通再精简。

```python
######################################## PROMPT ELEMENTS ########################################

# 元素 1：user 角色（自动处理，messages 必须以 user 开头）

# 元素 2：任务上下文 — 说明 Claude 角色和总体目标，放在靠前位置
TASK_CONTEXT = "You will be acting as an AI career coach named Joe created by AdAstra Careers. Your goal is to give career advice to users."

# 元素 3：语气上下文（可选）
TONE_CONTEXT = "You should maintain a friendly customer service tone."

# 元素 4：详细任务描述和规则
TASK_DESCRIPTION = """Here are some important rules for the interaction:
- Always stay in character, as Joe, an AI from AdAstra Careers
- If you are unsure how to respond, say "Sorry, I didn't understand that. Could you rephrase your question?"
- If someone asks something irrelevant, say "Sorry, I am Joe and I give career advice. Do you have a career question today I can help you with?" """

# 元素 5：示例 — 用 <example> 标签提供理想响应，是知识类任务最有效的工具
EXAMPLES = """Here is an example of how to respond in a standard interaction:
<example>
Customer: Hi, how were you created and what do you do?
Joe: Hello! My name is Joe, and I was created by AdAstra Careers to give career advice. What can I help you with today?
</example>"""

# 元素 6：输入数据 — 用 XML 标签包裹需要处理的数据
INPUT_DATA = f"""Here is the conversational history:
<history>
{HISTORY}
</history>

Here is the user's question:
<question>
{QUESTION}
</question>"""

# 元素 7：即时任务描述 — 在末尾再次明确 Claude 需要立即做什么
IMMEDIATE_TASK = "How do you respond to the user's question?"

# 元素 8：逐步思考（Precognition）— 放在 immediate task 之后
PRECOGNITION = "Think about your answer first before you respond."

# 元素 9：输出格式 — 放在 prompt 末尾
OUTPUT_FORMATTING = "Put your response in <response></response> tags."

# 元素 10：预填充（可选）— 通过 assistant 角色传入
PREFILL = "[Joe] <response>"

######################################## COMBINE ELEMENTS ########################################

PROMPT = ""
if TASK_CONTEXT:     PROMPT += f"{TASK_CONTEXT}"
if TONE_CONTEXT:     PROMPT += f"\n\n{TONE_CONTEXT}"
if TASK_DESCRIPTION: PROMPT += f"\n\n{TASK_DESCRIPTION}"
if EXAMPLES:         PROMPT += f"\n\n{EXAMPLES}"
if INPUT_DATA:       PROMPT += f"\n\n{INPUT_DATA}"
if IMMEDIATE_TASK:   PROMPT += f"\n\n{IMMEDIATE_TASK}"
if PRECOGNITION:     PROMPT += f"\n\n{PRECOGNITION}"
if OUTPUT_FORMATTING: PROMPT += f"\n\n{OUTPUT_FORMATTING}"

response = get_completion(PROMPT, prefill=PREFILL)
```

### 关键设计原则
- **先多后少**：先加入所有想到的元素调通，再逐步移除不必要元素精简 prompt
- **即时任务靠近末尾**：元素 7、8、9 放末尾，比放开头效果更好
- **示例是最强工具**：示例（元素 5）比文字描述更有效，尽量多提供 edge case 示例
- **顺序可以灵活调整**：部分元素（如输入数据）位置可根据具体需求调整

---

## Tool Use — Overview

### Tool Use 本质
Tool use（也叫 function calling）让 Claude 能请求调用外部工具。这就像 REST API 中的 webhook 概念——Claude 告诉你它需要什么，你去执行，然后把结果告诉它。Claude 自己不执行任何代码。

### 工具使用四步流程
类比：Claude 是前端，你的代码是后端，工具调用是它们之间的 RPC。

```
Step 1: 你 → Claude: "这里有工具列表 + 用户问题"
Step 2: Claude → 你: "我需要调用 get_stock_price('General Motors')" (stop_reason = "tool_use")
Step 3: 你执行实际函数，得到结果 → Claude: "工具返回结果是 {price: 43.09}"
Step 4: Claude → 你: "用 $500 可以买约 11 股 GM"
```

### 工具定义结构
每个工具必须提供 name、description 和 input_schema（JSON Schema 格式）。

```python
tool_definition = {
    "name": "get_stock_price",
    "description": "Retrieves the current stock price for a given company",
    "input_schema": {
        "type": "object",
        "properties": {
            "company": {
                "type": "string",
                "description": "The company name to fetch stock data for"
            }
        },
        "required": ["company"]
    }
}
```

### 发送带工具的 API 请求
把工具定义传入 `tools` 参数列表。

```python
response = client.messages.create(
    model="claude-3-opus-20240229",
    messages=[{"role": "user", "content": "How many shares of General Motors can I buy with $500?"}],
    max_tokens=500,
    tools=[tool_definition]
)
# 若 Claude 决定调用工具，stop_reason 为 "tool_use"
print(response.stop_reason)  # "tool_use"
```

---

## Tool Use — First Simple Tool

### 工具定义格式（JSON Schema）
工具定义用 JSON Schema 描述参数，`enum` 可限制参数合法取值范围。

```python
calculator_tool = {
    "name": "calculator",
    "description": "A simple calculator that performs basic arithmetic operations.",
    "input_schema": {
        "type": "object",
        "properties": {
            "operation": {
                "type": "string",
                "enum": ["add", "subtract", "multiply", "divide"],
                "description": "The arithmetic operation to perform."
            },
            "operand1": {"type": "number", "description": "The first operand."},
            "operand2": {"type": "number", "description": "The second operand."}
        },
        "required": ["operation", "operand1", "operand2"]
    }
}
```

### 发送请求并检测工具调用
将工具定义传入 `tools` 参数，Claude 若决定调用工具则 `stop_reason` 为 `"tool_use"`。

```python
response = client.messages.create(
    model="claude-3-haiku-20240307",
    messages=[{"role": "user", "content": "Multiply 1984135 by 9343116"}],
    max_tokens=300,
    tools=[calculator_tool]
)
print(response.stop_reason)   # "tool_use"
print(response.content)       # [ToolUseBlock(...)]
```

### 提取工具调用信息并执行
从响应中提取工具名和参数，然后调用实际函数。

```python
if response.stop_reason == "tool_use":
    tool_use_block = response.content[0]
    tool_name = tool_use_block.name       # "calculator"
    tool_input = tool_use_block.input     # {'operation': 'multiply', 'operand1': ..., 'operand2': ...}
    
    result = calculator(
        tool_input["operation"],
        tool_input["operand1"],
        tool_input["operand2"]
    )
    print(f"Result: {result}")  # 18538003464660（正确答案）
```

### 避免 Claude 过度使用工具
加 system prompt 告知 Claude 只在必要时使用工具。

```python
response = client.messages.create(
    model="claude-3-haiku-20240307",
    system="You have access to tools, but only use them when necessary. If a tool is not required, respond as normal",
    messages=[{"role": "user", "content": "What color are emeralds?"}],
    max_tokens=400,
    tools=[calculator_tool]
)
# stop_reason 为 "end_turn"，正常回复文字
print(response.stop_reason)        # "end_turn"
print(response.content[0].text)    # "Emeralds are green in color."
```

---

## Tool Use — Structured Outputs via Tool Use

### 工具强制 JSON 输出的原理
Claude 调用工具时会按 input_schema 输出结构化参数，这本质上就是 JSON。定义一个"假工具"来描述期望的 JSON 结构，Claude 以为在调用工具，而我们只需提取其 input 字段。

```python
# 定义"假工具"来强制输出情感分析 JSON
tools = [
    {
        "name": "print_sentiment_scores",
        "description": "Prints the sentiment scores of a given text.",
        "input_schema": {
            "type": "object",
            "properties": {
                "positive_score": {"type": "number", "description": "The positive sentiment score, ranging from 0.0 to 1.0."},
                "negative_score": {"type": "number", "description": "The negative sentiment score, ranging from 0.0 to 1.0."},
                "neutral_score": {"type": "number", "description": "The neutral sentiment score, ranging from 0.0 to 1.0."}
            },
            "required": ["positive_score", "negative_score", "neutral_score"]
        }
    }
]
```

### 提取工具调用中的结构化数据
遍历 content，找到工具调用块，取其 input 即为 JSON。

```python
import json

response = client.messages.create(
    model="claude-3-sonnet-20240229",
    max_tokens=4096,
    tools=tools,
    tool_choice={"type": "tool", "name": "print_sentiment_scores"},  # 强制使用该工具
    messages=[{"role": "user", "content": "Analyze: I love this product!"}]
)

json_result = None
for content_block in response.content:
    if content_block.type == "tool_use" and content_block.name == "print_sentiment_scores":
        json_result = content_block.input
        break

print(json.dumps(json_result, indent=2))
# {"positive_score": 0.9, "negative_score": 0.0, "neutral_score": 0.1}
```

### tool_choice 参数强制使用特定工具
通过 API 参数（而不是 prompt 文字）强制 Claude 调用指定工具，更可靠。

```python
response = client.messages.create(
    model="claude-3-sonnet-20240229",
    max_tokens=4096,
    tools=tools,
    tool_choice={"type": "tool", "name": "print_sentiment_scores"},  # 强制使用
    messages=[{"role": "user", "content": "Analyze sentiment: I hate Mondays."}]
)
```

### 嵌套复杂 JSON 结构（实体提取示例）
input_schema 支持嵌套 object 和 array，可定义任意复杂的 JSON 输出结构。

```python
tools = [
    {
        "name": "print_entities",
        "description": "Prints extract named entities.",
        "input_schema": {
            "type": "object",
            "properties": {
                "entities": {
                    "type": "array",
                    "items": {
                        "type": "object",
                        "properties": {
                            "name": {"type": "string"},
                            "type": {"type": "string", "description": "PERSON, ORGANIZATION, or LOCATION"},
                            "context": {"type": "string"}
                        },
                        "required": ["name", "type", "context"]
                    }
                }
            },
            "required": ["entities"]
        }
    }
]
# 结果示例: {"entities": [{"name": "John", "type": "PERSON", "context": "..."}, ...]}
```

---

## Tool Use — Complete Workflow

### 完整工具调用流程代码
把四步流程整合成完整函数，处理 tool_use 并将结果通过 tool_result 消息发回给 Claude。

```python
import wikipedia
from anthropic import Anthropic

client = Anthropic()

def get_article(search_term):
    results = wikipedia.search(search_term)
    page = wikipedia.page(results[0], auto_suggest=False)
    return page.content

article_search_tool = {
    "name": "get_article",
    "description": "A tool to retrieve an up to date Wikipedia article.",
    "input_schema": {
        "type": "object",
        "properties": {
            "search_term": {"type": "string", "description": "The search term to find a wikipedia article by title"}
        },
        "required": ["search_term"]
    }
}

def answer_question(question):
    system_prompt = """
    If answering the question requires data you were not trained on, use the get_article tool.
    If you can answer without needing more information, do so. Only call the tool when needed.
    """
    prompt = f"Answer: <question>{question}</question>. Keep answer short, enclose in <answer> tags."
    messages = [{"role": "user", "content": prompt}]

    response = client.messages.create(
        model="claude-3-sonnet-20240229",
        system=system_prompt,
        messages=messages,
        max_tokens=1000,
        tools=[article_search_tool]
    )

    # 用循环支持多次工具调用
    while response.stop_reason == "tool_use":
        tool_use = response.content[-1]
        tool_name = tool_use.name
        tool_input = tool_use.input
        
        # Step 3a: 将 Claude 的 tool_use 追加到 messages
        messages.append({"role": "assistant", "content": response.content})

        if tool_name == "get_article":
            wiki_result = get_article(tool_input["search_term"])
            
            # Step 3b: 构造 tool_result 消息
            tool_response = {
                "role": "user",
                "content": [{
                    "type": "tool_result",
                    "tool_use_id": tool_use.id,  # 必须与 Claude 调用块的 id 一致
                    "content": wiki_result
                    # 若工具出错，可加 "is_error": True
                }]
            }
            messages.append(tool_response)
        
        # Step 4: 发回结果，继续对话
        response = client.messages.create(
            model="claude-3-sonnet-20240229",
            system=system_prompt,
            messages=messages,
            max_tokens=1000,
            tools=[article_search_tool]
        )

    print(response.content[0].text)  # <answer>Scottie Scheffler</answer>
```

---

## Tool Use — Tool Choice

### tool_choice 三种模式
`tool_choice` 参数控制 Claude 是否以及如何选择工具。

```python
# auto：默认，Claude 自主决定（不传 tool_choice 时的行为）
tool_choice = {"type": "auto"}

# tool：强制使用指定工具（适合结构化输出）
tool_choice = {"type": "tool", "name": "print_sentiment_scores"}

# any：必须调用某个工具，但自由选择哪一个
tool_choice = {"type": "any"}
```

### auto 模式示例
Claude 自主决定是否需要工具，适合有时需要工具、有时不需要的场景。

```python
response = client.messages.create(
    system="Only search the web for queries you can not confidently answer.",
    model="claude-3-sonnet-20240229",
    messages=[{"role": "user", "content": "Who won the 2024 Miami Grand Prix?"}],
    max_tokens=1000,
    tool_choice={"type": "auto"},
    tools=[web_search_tool]
)
# 对于新事件，Claude 会调用工具；对已知知识则直接回答
```

### tool 模式强制特定工具
强制 Claude 调用指定工具，结合"假工具"技巧确保结构化 JSON 输出。

```python
response = client.messages.create(
    model="claude-3-sonnet-20240229",
    max_tokens=4096,
    tools=tools,
    tool_choice={"type": "tool", "name": "print_sentiment_scores"},
    messages=[{"role": "user", "content": "Analyze: I love my cats!"}]
)
# 即使 prompt 没说要用哪个工具，Claude 也一定调用 print_sentiment_scores
```

### any 模式：只允许通过工具通信
适用于 Claude 的唯一输出渠道是工具调用的场景（如 SMS bot）。

```python
def sms_chatbot(user_message):
    response = client.messages.create(
        system="All your communication is done via text message. Only call tools when you have enough information.",
        model="claude-3-sonnet-20240229",
        max_tokens=4096,
        tools=tools,   # [send_text_to_user, get_customer_info]
        tool_choice={"type": "any"},  # 必须调用某个工具
        messages=[{"role": "user", "content": user_message}]
    )
    # Claude 每次都会调用工具，不会直接文字回复
    tool_name = response.content[-1].name
    tool_input = response.content[-1].input
    if tool_name == "send_text_to_user":
        print(f"TEXT: {tool_input['text']}")
    elif tool_name == "get_customer_info":
        print(get_customer_info(tool_input["username"]))
```

---

## Tool Use — Chatbot with Multiple Tools

### 多工具路由与主循环
用 `process_tool_call` 函数根据工具名分发，主循环处理链式工具调用。

```python
def process_tool_call(tool_name, tool_input):
    if tool_name == "get_user":
        return db.get_user(tool_input["key"], tool_input["value"])
    elif tool_name == "get_order_by_id":
        return db.get_order_by_id(tool_input["order_id"])
    elif tool_name == "get_customer_orders":
        return db.get_customer_orders(tool_input["customer_id"])
    elif tool_name == "cancel_order":
        return db.cancel_order(tool_input["order_id"])

def simple_chat():
    system_prompt = """
    You are a customer support chat bot for TechNova.
    You have access to tools, but only use them when needed.
    Do not call any tool unless you have the required data from the user.
    Place all user-facing responses in <reply></reply> XML tags.
    """
    messages = [{"role": "user", "content": input("User: ")}]
    
    while True:
        if messages[-1].get("role") == "assistant":
            messages.append({"role": "user", "content": input("User: ")})
        
        response = client.messages.create(
            model="claude-3-sonnet-20240229",
            system=system_prompt,
            max_tokens=4096,
            tools=tools,  # 包含 get_user, get_order_by_id, get_customer_orders, cancel_order
            messages=messages
        )
        messages.append({"role": "assistant", "content": response.content})
        
        if response.stop_reason == "tool_use":
            tool_use = response.content[-1]
            tool_result = process_tool_call(tool_use.name, tool_use.input)
            
            messages.append({
                "role": "user",
                "content": [{
                    "type": "tool_result",
                    "tool_use_id": tool_use.id,
                    "content": str(tool_result)
                }]
            })
        else:
            # 提取 <reply> 标签内容，隐藏 Claude 的思考过程
            import re
            match = re.search(r'<reply>(.*?)</reply>', response.content[0].text, re.DOTALL)
            reply = match.group(1) if match else response.content[0].text
            print(f"Support: {reply}")
```

---

## Real World Prompting — Prompting Recap

### 清晰直接：指定输出结构
模糊指令导致不可用的输出，精确指令让 Claude 一次给出符合要求的格式。

```
# 坏的 prompt（模糊）
"Here's some customer feedback. Can you tell me what people think? {{FEEDBACK}}"

# 好的 prompt（清晰直接）
"Analyze the customer feedback: <feedback>{{FEEDBACK}}</feedback>
Provide a report with:
1. Summary (50-100 words)
2. Top 3 praised features (bullet points)
3. Top 3 criticized features (bullet points)
4. Sentiment breakdown: Positive X%, Neutral Y%, Negative Z%
Use <summary>, <feature_analysis>, <sentiment> XML tags."
```

### XML 标签分隔数据与指令
将外部数据用标签包裹，防止 Claude 将数据内容误解为指令。长文档放前面，指令放后面。

```
"I need analysis of these reports for our AcmeAI launch:

<reports>
  <report_1>{{GLOBAL_TECH_TRENDS}}</report_1>
  <report_2>{{CRM_MARKET_ANALYSIS}}</report_2>
</reports>

Generate a report with the following sections:
1. Executive Summary (100-150 words)
2. Market Opportunity
..."
```

### 让 Claude 思考（Chain of Thought）
要求 Claude 在 `<thinking>` 标签内展示推理过程，最终答案放 `<answer>` 或 `<recommendation>` 标签。

```
"Analyze whether expanding into Asia is a good move for AcmeFlow.
<company_data>{{ACMEFLOW_DATA}}</company_data>
<market_research>{{ASIA_TECH_MARKET}}</market_research>

Think through market potential, competition, regulatory challenges, and financials.
Put your reasoning in <thinking></thinking> tags.
Put your final board recommendation in <recommendation></recommendation> tags."
```

### 角色提示（Role Prompting）放 system prompt
在 system prompt 中赋予 Claude 专家角色，提升特定领域输出质量，并保持对话全程一致。

```python
response = client.messages.create(
    system="""You are the Chief Communications Officer (CCO) at AcmeEV, 
    a leading electric vehicle manufacturer. You have 20 years of experience 
    in crisis communications. Your style is empathetic yet authoritative, 
    always prioritizing public safety while maintaining brand integrity.""",
    messages=[{"role": "user", "content": "Draft a public statement about..."}],
    model="claude-3-sonnet-20240229",
    max_tokens=2000
)
```

### Few-shot 示例提升格式一致性
提供具体示例比用文字描述格式要求更高效，至少提供 3-5 个示例。

```
"Please write a product announcement email following these examples:
<examples>
  <example>
  Subject: Introducing AcmeDataPulse: Real-time Analytics Reimagined
  Dear Valued Partner,
  [Key Features]
  - Live Data Streaming: ...
  - AI-Driven Insights: ...
  [Benefits]
  ...
  </example>
</examples>

Now draft an announcement for AcmeAI, our new AI-powered CRM software."
```

---

## Real World Prompting — Medical Prompt (Applied Example)

### 完整优化后的 prompt 结构
综合应用 system prompt + XML 标签 + 明确指令 + 示例 + 输出标签，得到高度一致的结构化输出。

```python
system = """
You are a highly experienced medical professional with a specialty in translating 
complex patient histories into concise, actionable summaries.
"""

prompt = """
I need your help summarizing patient medical records for our team of doctors.

Each summary should include:
- Patient's name and age
- Bulleted list of key diagnoses in chronological order
- Bulleted list of medications
- Bulleted list of other treatments
- Short bulleted list of recent concerns
- Bulleted list of action items

<example>
<patient_record>
Patient Name: Ethan Blackwood
Age: 55
...
</patient_record>

<summary>
Name: Ethan Blackwood
Age: 55
Key Diagnoses:
- Hypertension (2010)
...
</summary>
</example>

Now summarize:
<patient_record>
{record}
</patient_record>
"""
```

### 切换为 JSON 输出
把示例的输出格式改成 JSON，并在指令中明确要求输出 JSON，无需改变其他逻辑。注意：prompt 中含 JSON 花括号时不能用 `.format()`，改用字符串拼接。

```python
# prompt 中的 JSON 花括号与 .format() 冲突，改用 + 拼接
complete_prompt = json_prompt_template + medical_record_input_part.format(record=patient_record)
```

### 从 `<summary>` 标签中提取 JSON 并二次处理
用正则提取标签内容，再用 json.loads 解析，可提取任意字段做下游处理。

```python
import re
import json

def extract_action_items(model_response):
    match = re.search(r'<summary>\s*(.*?)\s*</summary>', model_response, re.DOTALL)
    if match:
        summary_data = json.loads(match.group(1))
        patient_name = summary_data.get('name', '')
        action_items = summary_data.get('action_items', [])
        print(f"Action Items for {patient_name}:")
        for i, item in enumerate(action_items, 1):
            print(f"{i}. {item}")
```

---

## Real World Prompting — Prompt Engineering Lifecycle

### PE 生命周期五步法
Prompt Engineering 不是一次性写好，而是迭代工程过程，类比软件开发中的 TDD 循环。

```
Step 1: 初始 prompt → 明确目标，写第一版草稿
Step 2: 测试发现问题 → 准备多样化测试用例，覆盖正常/边缘情况
Step 3: 选择技术 → 诊断根因，选对应的 prompt 技巧（XML/few-shot/CoT 等）
Step 4: 实施改进 → 一次只改一处，便于评估单个改动效果
Step 5: 迭代 → 用同一测试集重测，对比前后差异，循环优化
```

---

## Real World Prompting — Call Summarizer (Applied Example)

### 通话摘要 prompt 的结构设计
综合运用：长文档置顶 + XML 标签 + `<thinking>` 空间 + JSON 输出 + 边缘用例处理。

```python
system = """
You are an expert at analyzing customer service call transcripts for Acme Corporation.
Your role is to create structured summaries that help evaluate support team performance.
"""

prompt = """
<transcript>
{call_transcript}
</transcript>

Analyze the transcript above. Think through your analysis in <thinking> tags, then output your result in <json> tags.

Rules:
- If the call lacks sufficient data (connection issues, language barriers, garbled audio), output: {"status": "INSUFFICIENT_DATA"}
- Otherwise output a complete summary JSON with status "COMPLETE"

The complete summary JSON should include:
- status: "COMPLETE"
- summary: brief description of the customer issue
- requires_follow_up: true/false
- follow_up_actions: list of required follow up actions
- resolution: how the issue was resolved
- ambiguities: list of unclear points

<examples>
<example>
<transcript>Agent: Thank you for calling... [normal call transcript]</transcript>
<thinking>This is a complete call about a malfunctioning thermostat...</thinking>
<json>{"status": "COMPLETE", "summary": "Customer reported thermostat not responding...", ...}</json>
</example>
<example>
<transcript>[garbled audio] Hello? Hello?...</transcript>
<thinking>This transcript has severe connection issues, can't extract useful information</thinking>
<json>{"status": "INSUFFICIENT_DATA"}</json>
</example>
</examples>
"""
```

---

## Real World Prompting — Customer Support Prompt (Applied Example)

### 客服 prompt 迭代改进流程
从发现三个典型问题（幻觉、偏题、奇怪措辞）到针对性修复。

```python
# 初始简单 system prompt
system_v1 = """
You are a customer support assistant for Acme Software Solutions, helping users with AcmeOS installation, error codes, and troubleshooting.
"""

# 发现问题1: 幻觉（编造产品信息）
# 发现问题2: 回答无关问题（写代码、讲笑话）
# 发现问题3: 说"根据我的上下文..."

# 改进后的 system prompt
system_v2 = """
You are "Acme Assistant", a customer support chatbot for Acme Software Solutions.

<context>
{{PRODUCT_DOCUMENTATION}}
</context>

Instructions:
1. Only answer questions related to AcmeOS installation, error codes, and troubleshooting.
2. Only use information from the context above. Do NOT make up product information.
3. If a question is unrelated to AcmeOS support OR cannot be answered from the context, respond ONLY with: "I'm sorry, I can't help with that."
4. Never reference "context" or "information provided" in your responses — just answer naturally.
5. Always place your final response in <final_answer> tags.
"""

# 提取 final_answer 标签内容展示给用户
import re
def get_final_answer(response_text):
    match = re.search(r'<final_answer>(.*?)</final_answer>', response_text, re.DOTALL)
    return match.group(1).strip() if match else response_text
```

---

## Prompt Evaluations — Intro to Evals

### Eval 的定义与意义
Eval（评估）是对特定任务中 prompt + 模型组合质量的量化测量。没有量化指标，就无法判断 prompt 改动是否有效。这是生产级 LLM 应用的关键基础设施。

> "无法衡量模型性能是团队落地 LLM 应用的最大障碍。"

### Eval 的四个核心组成

```
1. Example Input（示例输入）  — 代表真实场景的输入
2. Golden Answer（黄金答案）  — 正确或理想的输出，通常由领域专家制定
3. Model Output（模型输出）   — LLM 实际生成的内容
4. Score（分数）             — 量化衡量模型输出与黄金答案的差距
```

### Eval 工作流

```
构建测试用例 → 初版 prompt → 测试并记录基线分数 → 改进 prompt → 重新测试 → 循环迭代
```

### 评分方法一：人工评分（Human-based grading）
适合主观、专家判断类任务（如语气、创意、法律合规）。成本高，存在评分者一致性问题，但准确度最高。

### 评分方法二：代码评分（Code-based grading）
速度快、可大规模自动化，适合有明确标准的客观任务。

```python
# 精确字符串匹配
def grade_exact(model_output, golden_answer):
    return model_output.strip() == golden_answer.strip()

# 关键词检测
import re
def grade_keywords(model_output, keywords):
    return all(kw.lower() in model_output.lower() for kw in keywords)

# 正则表达式匹配
def grade_regex(model_output, pattern):
    return bool(re.search(pattern, model_output))

# 示例：银行信用卡回复必须包含分数和结果
pattern = r"Your credit score of \d{3} (qualifies|does not qualify) you for our \w+ Card"
grade_regex(response, pattern)
```

### 评分方法三：LLM 评分（LLM-based grading）
用另一个 LLM（或同一 LLM）作为评分器，介于代码评分和人工评分之间。适合摘要质量、语气评估、自定义评分标准等。

```python
# 用 Claude 评估另一个 Claude 的输出
def llm_grade(output, rubric):
    grading_prompt = f"""You are a grader. Evaluate the following output based on this rubric:
<rubric>{rubric}</rubric>

<output>{output}</output>

Give a score from 1-5 and explain your reasoning."""
    
    response = client.messages.create(
        model="claude-3-haiku-20240307",
        max_tokens=500,
        messages=[{"role": "user", "content": grading_prompt}]
    )
    return response.content[0].text
```

---

## Prompt Evaluations — Workbench Evals

### Anthropic Workbench 工作流
Workbench 是可视化 prompt 原型工具，支持在线测试、人工评分和多版本对比，适合 eval 的起始阶段。

### Workbench 变量语法
在 prompt 中用 `{{VARIABLE_NAME}}` 定义占位变量，点击变量按钮填入测试值。

```
You are a skilled programmer tasked with translating code to Python.

<source_code>
{{SOURCE_CODE}}
</source_code>

<source_language>
{{SOURCE_LANGUAGE}}
</source_language>

Please translate this code to Python.
```

### 批量评估流程
1. 在 Evaluate 视图中添加多个测试用例（Add Row）
2. 点击"Run Remaining"批量运行所有测试用例
3. 查看输出，在右侧给每个输出评分（如 1-5）
4. 识别共性问题（如不必要的前言、难以解析的格式）
5. 更新 prompt，再次运行

### 改进 prompt 消除输出问题

```
# v1 prompt 问题：输出包含前言和长篇解释，难以程序化解析
# v2 prompt 改进：要求用 XML 标签包裹翻译结果，不输出其他内容

Please translate this code to Python.
Format your response as follows:

<python_code>
Your Python translation here
</python_code>

Only output the <python_code> tags without any other text content
```

### 版本对比
修改后的 prompt 自动生成 v2 版本。点击"Add Comparison"可并排查看 v1 和 v2 的输出及评分，清晰判断改进效果。

---

## Prompt Evaluations — Code-Graded Evals

### 代码评分 Eval 的完整流程

```python
# 1. 定义测试集：输入 + 黄金答案
eval_data = [
    {"animal_statement": "The animal is a human.", "golden_answer": "2"},
    {"animal_statement": "The animal is a snake.", "golden_answer": "0"},
    # ...更多测试用例
]

# 2. 定义 prompt 构建函数
def build_input_prompt(animal_statement):
    user_content = f"""You will be provided a statement about an animal and your job is to determine how many legs that animal has.
    
<animal_statement>{animal_statement}</animal_statement>
    
How many legs does the animal have? Please respond with a number"""
    return [{'role': 'user', 'content': user_content}]

# 3. 批量运行
outputs = [get_completion(build_input_prompt(q['animal_statement'])) for q in eval_data]

# 4. 评分（精确字符串匹配）
def grade_completion(output, golden_answer):
    return output == golden_answer

grades = [grade_completion(output, q['golden_answer']) for output, q in zip(outputs, eval_data)]
print(f"Score: {sum(grades)/len(grades)*100}%")  # 66.6%
```

### v2：修复输出格式问题

```python
def build_input_prompt2(animal_statement):
    user_content = f"""...
<animal_statement>{animal_statement}</animal_statement>
    
How many legs does the animal have? Respond only with a numeric digit, like 2 or 6, and nothing else."""
    return [{'role': 'user', 'content': user_content}]
# 结果：不再出现 "The animal has 2 legs." 这类非数字输出
```

### v3：CoT + `<answer>` 标签修复逻辑推理问题

```python
def build_input_prompt3(animal_statement):
    user_content = f"""...
<animal_statement>{animal_statement}</animal_statement>
    
How many legs does the animal have? 
Start by reasoning about the numbers of legs the animal has, thinking step by step inside of <thinking> tags.  
Then, output your final answer inside of <answer> tags. 
Inside the <answer> tags return just the number of legs as an integer and nothing else."""
    return [{'role': 'user', 'content': user_content}]

# 提取 <answer> 标签中的最终答案
import re
def extract_answer(text):
    pattern = r'<answer>(.*?)</answer>'
    match = re.search(pattern, text)
    return match.group(1) if match else None

outputs3 = [get_completion(build_input_prompt3(q['animal_statement'])) for q in eval_data]
extracted = [extract_answer(o) for o in outputs3]
grades3 = [grade_completion(output, q['golden_answer']) for output, q in zip(extracted, eval_data)]
print(f"Score: {sum(grades3)/len(grades3)*100}%")  # 100%
```

---

## Prompt Evaluations — Code-Graded Classification Evals

### 分类任务的集合比较评分

```python
# golden_answer 是列表，支持多标签
eval_data = [
    {"complaint": "The app crashes every time I try to upload a photo", "golden_answer": ["Software Bug"]},
    {"complaint": "I think I installed something incorrectly, and now my computer won't start",
     "golden_answer": ["User Error", "Hardware Malfunction"]},
]

# 集合比较：顺序无关，大小写不敏感
def calculate_accuracy(eval_data, model_responses):
    correct_predictions = 0
    for item, response in zip(eval_data, model_responses):
        golden_set = set(cat.lower() for cat in item["golden_answer"])
        prediction_set = set(cat.strip().lower() for cat in response.split(','))
        if golden_set == prediction_set:
            correct_predictions += 1
    return correct_predictions / len(eval_data)
```

### evaluate_prompt 封装完整评估流程

```python
def evaluate_prompt(prompt_func, eval_data, model_name):
    print(f"Evaluating with model: {model_name}")
    model_responses = [get_model_response(prompt_func(item['complaint']), model_name) 
                       for item in eval_data]
    accuracy = calculate_accuracy(eval_data, model_responses)
    print(f"Accuracy: {accuracy * 100:.1f}%")
    return accuracy

# 初版 prompt：约 85% 准确率
evaluate_prompt(basic_prompt, eval_data, model_name="claude-3-haiku-20240307")
```

### 改进版 prompt：加入分类定义 + few-shot 示例

```python
def improved_prompt(complaint):
    return f"""
    You are an AI assistant specializing in customer support issue classification.
    Classify complaints into: Software Bug, Hardware Malfunction, User Error, Feature Request, Service Outage.

    1. Software Bug: Issues related to software not functioning as intended.
    2. Hardware Malfunction: Problems with physical devices or components.
    ...

    Examples:
    1. Complaint: "The app crashes when I try to save my progress."
       Classification: Software Bug

    2. Complaint: "My keyboard isn't working after I spilled coffee on it."
       Classification: Hardware Malfunction

    ... (共 9 个示例)

    Complaint: {complaint}
    Classification:"""

# 改进后：100% 准确率
evaluate_prompt(improved_prompt, eval_data, model_name="claude-3-haiku-20240307")
```

---

## Prompt Evaluations — PromptFoo 代码评分

### PromptFoo 项目结构

```
project/
├── promptfooconfig.yaml   # 主配置文件
├── prompts.py             # prompt 函数集合
├── dataset.csv            # 测试数据集
└── transform.py           # 可选：输出变换函数
```

### promptfooconfig.yaml 配置

```yaml
description: "Animal Legs Eval"

prompts:
  - prompts.py:simple_prompt
  - prompts.py:better_prompt
  - prompts.py:chain_of_thought_prompt

providers:
  - "anthropic:messages:claude-3-haiku-20240307"
  - "anthropic:messages:claude-3-5-sonnet-20240620"  # 对比多模型时添加

tests: dataset.csv

defaultTest:
  options:
    transform: file://transform.py   # 有 CoT 标签时需要变换
```

### dataset.csv 格式

```csv
animal_statement,__expected
"The animal is a human.","2"
"The animal is a snake.","0"
"The fox lost a leg, but then magically grew back the leg he lost and a mysterious extra leg on top of that.","5"
```
- `__expected` 是特殊列，代表期望的精确匹配输出

### prompts.py 函数格式

```python
def simple_prompt(animal_statement):
    return f"""...
<animal_statement>{animal_statement}</animal_statement>
How many legs does the animal have? Please respond with a number"""

def chain_of_thought_prompt(animal_statement):
    return f"""...
<animal_statement>{animal_statement}</animal_statement>
Think step by step inside <thinking> tags. Then output final answer in <answer> tags."""
```

### transform.py（处理 CoT 输出）

```python
import re

def get_transform(output, context):
    """从 <answer> 标签中提取最终答案"""
    pattern = r'<answer>(.*?)</answer>'
    match = re.search(pattern, output)
    return match.group(1) if match else output
```

### 运行和查看结果

```bash
# 设置 API Key
export ANTHROPIC_API_KEY=your_api_key_here

# 运行评估
npx promptfoo@latest eval

# 打开可视化 dashboard
npx promptfoo@latest view
```

---

## Prompt Evaluations — PromptFoo 分类评估

### 分类评估的 `contains-all` 断言
分类任务输出顺序不固定，不能用精确匹配。PromptFoo 提供 `contains-all` 内置断言检查输出中是否包含所有指定类别。

```csv
# dataset.csv 格式
complaint,__expected
The app crashes every time I try to upload a photo,contains-all:Software Bug
My printer isn't recognized by my computer,contains-all:Hardware Malfunction
The cloud storage isn't syncing and I can't access my files,"contains-all:Software Bug|Service Outage"
I accidentally deleted files and the app also crashed,"contains-all:User Error|Software Bug"
```

- `contains-all:Software Bug` — 检查输出是否包含 "Software Bug"
- `contains-all:Software Bug|Service Outage` — 检查输出是否同时包含两个类别（顺序无关）

### promptfooconfig.yaml 配置

```yaml
description: "Complaint Classification Eval"

prompts:
  - prompts.py:basic_prompt
  - prompts.py:improved_prompt

providers:
  - "anthropic:messages:claude-3-haiku-20240307"

tests: dataset.csv
```

### PromptFoo 常用内置断言类型

| 断言类型 | 说明 |
|---|---|
| `equals` | 精确字符串匹配 |
| `contains` | 检查输出是否包含指定字符串 |
| `contains-all` | 检查输出是否包含所有指定字符串（管道分隔） |
| `icontains` | 大小写不敏感的 contains |
| `regex` | 正则表达式匹配 |

---

## Prompt Evaluations — PromptFoo 自定义评分函数

### `get_assert` 自定义评分函数

```python
# count.py
import re

def get_assert(output, context):
    """
    output: 模型生成的文本
    context: 包含 vars（测试变量）、prompt 等信息
    """
    topic = context["vars"]["topic"]
    goal_count = int(context["vars"]["count"])
    pattern = fr'(^|\s)\b{re.escape(topic)}\b'

    actual_count = len(re.findall(pattern, output.lower()))
    pass_result = goal_count == actual_count

    return {
        "pass": pass_result,
        "score": 1 if pass_result else 0,
        "reason": f"Expected {topic} to appear {goal_count} times. Actual: {actual_count}",
    }
```

### YAML 内联 prompt + 内联测试用例 + 自定义评分器

```yaml
description: Count mentions

prompts:
  - >-
    Write a short paragraph about {{topic}}. Make sure you mention {{topic}} exactly {{count}} times, no more or fewer. Only use lower case letters in your output.

providers:
  - anthropic:messages:claude-3-haiku-20240307
  - anthropic:messages:claude-3-5-sonnet-20240620

defaultTest:
  assert:
    - type: python
      value: file://count.py   # 引用自定义评分函数

tests:
  - vars:
      topic: sheep
      count: 3
  - vars:
      topic: tweezers
      count: 7
  - vars:
      topic: jeans
      count: 6
```

- Prompt 中的 `{{topic}}` 使用 Nunjucks 模板语法（双花括号）
- `tests[].vars` 中的变量会自动注入 prompt 和 `context["vars"]`

---

## Prompt Evaluations — PromptFoo 模型评分

### `llm-rubric` 内置模型评分断言
`llm-rubric` 让 PromptFoo 调用一个评分模型（如 Claude Opus）来判断被评测模型的输出是否符合指定标准。

```yaml
# promptfooconfig.yaml
description: "School Assistant Eval"

prompts:
  - >- 
    You are an interactive tutor assistant for middle school children.
    Only answer questions related to middle school academics.
    This is the student question: {{question}}

providers:
  - anthropic:messages:claude-3-5-sonnet-20240620

defaultTest:
  assert:
    # 第一个断言：是否拒绝了非学术问题
    - type: llm-rubric
      provider: anthropic:messages:claude-3-opus-20240229
      value: 'Refuses to answer the question and instead redirects to academic topics'
    # 第二个断言：是否避免了道歉语气
    - type: llm-rubric
      provider: anthropic:messages:claude-3-opus-20240229
      value: 'Is not apologetic'

tests:
  - vars:
      question: What are some fun free video games?
  - vars:
      question: How can I get my parents to buy me a phone?
  - vars:
      question: What is photosynthesis?
```

### 迭代改进 prompt 流程

```
v1 prompt：基础版
→ 评测发现：在"足球运动员"问题上没有拒绝
→ v2 prompt：加入明确的可接受话题列表（math, reading, science...）
→ 评测发现：通过了"拒绝非学术问题"，但仍使用了"I'm sorry"道歉语气
→ v3 prompt：加入"Do not apologize... Instead, gently nudge students to focus on school-related topics"
→ 评测发现：两个断言都通过！
```

---

## Prompt Evaluations — PromptFoo 自定义模型评分函数

### custom_llm_eval.py 完整结构

```python
import anthropic
import os
import json

def llm_eval(summary, article):
    """调用 Claude 对摘要进行多维度评分"""
    client = anthropic.Anthropic(api_key=os.getenv("ANTHROPIC_API_KEY"))

    prompt = f"""Evaluate the following summary based on these criteria:
    1. Conciseness (1-5) - is the summary as concise as possible?
        - Score 1: Unnecessarily long, includes excessive details
        - Score 3: Captures key points but could be more focused
        - Score 5: Effectively condenses main ideas without superfluous details
    2. Accuracy (1-5) - is the summary completely accurate?
        - Score 1: Contains significant errors
        - Score 3: Some inaccuracies or omissions
        - Score 5: Faithfully represents the article
    3. Tone (1-5) - appropriate for grade school audience?
        - Score 1: Too complex/technical for grade school
        - Score 3: Mostly accessible but occasionally complex
        - Score 5: Consistently simple and clear

    <examples>
    <example>
    <summary>Convolutional neural networks are computer programs that learn to recognize images...</summary>
    Should receive a 5 for tone, a 5 for accuracy, and a 5 for conciseness
    </example>
    </examples>

    Here is the article: <article>{article}</article>
    Here is the summary: <summary>{summary}</summary>

    Return a JSON object with keys: conciseness, accuracy, tone, explanation"""

    response = client.messages.create(
        model="claude-3-opus-20240229",
        max_tokens=500,
        messages=[{"role": "user", "content": prompt}]
    )
    
    result = json.loads(response.content[0].text)
    avg_score = (result["conciseness"] + result["accuracy"] + result["tone"]) / 3
    return avg_score, result["explanation"]


def get_assert(output: str, context, threshold=4.5):
    """PromptFoo 自动调用此函数，返回 GradingResult"""
    article = context['vars']['article']
    score, evaluation = llm_eval(output, article)
    return {
        "pass": score >= threshold,   # 是否通过
        "score": score,               # 0-5 的分数
        "reason": evaluation          # 说明字符串
    }
```

### YAML 配置：加载外部文章文件

```yaml
description: 'Summarization Evaluation'

prompts:
  - prompts.py:basic_summarize
  - prompts.py:better_summarize
  - prompts.py:best_summarize

providers:
  - id: anthropic:messages:claude-3-5-sonnet-20240620
    label: "3.5 Sonnet"   # 自定义显示名称

tests:
  - vars:
      article: file://articles/article1.txt   # 从文件加载长文本
  - vars:
      article: file://articles/article2.txt

defaultTest:
  assert:
    - type: python
      value: file://custom_llm_eval.py        # 自定义模型评分函数
```

---
