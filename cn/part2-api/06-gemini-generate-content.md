# 06 Google Gemini generateContent：第三套写法

> 系列：AI 研究所 · 第二部分 各家模型 API 的异同

前面三篇看了 OpenAI 和 Anthropic 的接口。这一篇看第三家，Google 给 Gemini 系列模型提供的 generateContent 接口。

它做的仍然是同一件事，但从地址的写法到字段的名字，几乎每一处都和前两家不一样：模型名写在地址里，模型的角色叫 `model`，消息由 parts 组成，字段名用驼峰写法。好在有了前面几篇的底子，这些差别大多一眼就能对上号。这一篇的写法也和前面一样，从一个请求开始，再依次看请求体、工具调用、结束原因、思考、缓存和流式。

先交代一个背景。和 OpenAI 推出 Responses 一样，Google 也推出了新一代的接口，叫 Interactions，2026 年 6 月正式发布之后，官方文档已经把它作为新项目的推荐选择，generateContent 被称为旧接口，但仍然完整支持。我们还是讲 generateContent，理由和第 03 篇讲 Chat Completions 一样：现有的代码、SDK 和第三方工具绝大多数用的是它。Interactions 放在 6.9 节简单介绍。

## 6.1 发出第一个请求

还是那个问题，这次问 Gemini：

```bash
curl "https://generativelanguage.googleapis.com/v1beta/models/gemini-3.8-flash:generateContent" \
  -H "Content-Type: application/json" \
  -H "x-goog-api-key: $GEMINI_API_KEY" \
  -d '{
    "systemInstruction": {
      "parts": [{ "text": "你是一个地理老师，回答要简短。" }]
    },
    "contents": [
      { "role": "user", "parts": [{ "text": "法国的首都是哪里？" }] }
    ]
  }'
```
**代码 6.1.1 用 curl 调用 generateContent 接口**

最显眼的不同在地址上。前两家的地址是固定的，用哪个模型写在请求体里。这里模型名是地址的一部分，请求体里没有 `model` 字段。地址的结构是这样的：

```
https://generativelanguage.googleapis.com/v1beta/models/{模型名}:generateContent
```
**代码 6.1.2 generateContent 的地址结构**

模型名后面跟着一个冒号，再跟着要执行的操作。普通调用的操作是 `generateContent`，流式调用换成 `streamGenerateContent`，6.7 节会看到。换模型就是换地址，这对统一层的设计有一点影响：别家只需要改请求体里的一个字段，这一家要重新拼地址。

地址里的 `v1beta` 是接口的版本。第五篇说过 Anthropic 的 baseUrl 不带 `/v1`，这里正相反，baseUrl 要写到 `https://generativelanguage.googleapis.com/v1beta` 为止，漏掉这一段会得到 404。名字里虽然有 beta，官方文档的示例用的一直是它，新功能也都先出现在这个版本上。

密钥放在 `x-goog-api-key` 请求头里。也可以把它写在地址后面，作为 `?key=` 参数，官方的示例里两种写法都能见到。写在地址里的密钥容易被日志记录下来，所以放在请求头里更稳妥。

请求体里，系统提示放在 `systemInstruction`，对话放在 `contents`，下一节细说。响应是这样的：

```json
{
  "candidates": [
    {
      "content": {
        "role": "model",
        "parts": [{ "text": "法国的首都是巴黎。" }]
      },
      "finishReason": "STOP",
      "index": 0
    }
  ],
  "usageMetadata": {
    "promptTokenCount": 21,
    "candidatesTokenCount": 8,
    "thoughtsTokenCount": 35,
    "totalTokenCount": 64
  },
  "modelVersion": "gemini-3.8-flash",
  "responseId": "mAitaLmkHPPlz7IPvtfUqQ4"
}
```
**代码 6.1.3 generateContent 接口的响应**

`candidates` 相当于 Chat Completions 的 `choices`，是一个候选答案的数组，通常只有一个元素。回答的文字在 `candidates[0].content.parts[0].text` 里。结束原因叫 `finishReason`，值是大写的 `STOP`。用量在 `usageMetadata` 里，字段名又是另一套。

用量里有一处要留意。例子里的 `candidatesTokenCount` 是 8，`thoughtsTokenCount` 是 35，这两个数是分开的。前两家的输出 token 数里包含了思考，思考用了多少是其中的一项明细。这里的 `candidatesTokenCount` 只算回答本身，思考另外记在 `thoughtsTokenCount` 里，两项都按输出计费，所以实际的输出量要把它们加起来。把三家的用量换算成统一格式时，这是又一处要处理的地方。

## 6.2 请求体里有什么

### 6.2.1 contents、parts 和角色

`contents` 相当于前两家的 `messages`，是一个数组，每个元素是一条消息。一条消息有 `role` 和 `parts` 两个字段。

角色只有两种，`user` 和 `model`。模型的角色叫 `model`，前两家都叫 `assistant`，这是转换格式时最容易漏掉的一处，把 `assistant` 原样发过来会直接报错。这里同样没有 `tool` 角色，工具结果的归属 6.3 节再说。

`parts` 是一个数组，里面的每个元素是一个 part，作用和第五篇的内容块相同。区别在写法上。Anthropic 的内容块用 `type` 字段说明自己的类型，这里的 part 没有 `type`，靠里面出现了哪个字段来区分：

| part 里的字段 | 内容 | 对应 Anthropic 的内容块 |
|---|---|---|
| `text` | 一段文字 | `text` |
| `inlineData` | 内嵌的图片、音频等数据 | `image`、`document` |
| `fileData` | 引用一个已上传的文件 | `image`、`document` |
| `functionCall` | 模型提出的一次工具调用 | `tool_use` |
| `functionResponse` | 一次工具调用的结果 | `tool_result` |

一个 part 只能装一样东西。带 `text` 字段的就是文字，带 `functionCall` 字段的就是工具调用。解析响应时，判断的方式也就从检查 `type` 的值变成了检查某个字段在不在。

这个接口没有简写的形式，哪怕只发一句话，也要老老实实写成 `"parts": [{ "text": "..." }]`。

### 6.2.2 系统提示

系统提示放在顶层的 `systemInstruction` 字段，这一点和 Anthropic 的思路一致，没有放进对话列表。写法上它是一个和消息同样结构的对象，里面是 `parts`，目前只支持文字。

### 6.2.3 generationConfig

前两家的生成参数都直接写在请求体的顶层。这里多了一层，统一收在 `generationConfig` 对象里：

```json
{
  "contents": [
    { "role": "user", "parts": [{ "text": "用一句话介绍巴黎。" }] }
  ],
  "generationConfig": {
    "maxOutputTokens": 1024,
    "stopSequences": ["\n\n"]
  }
}
```
**代码 6.2.3.1 带生成参数的请求**

`maxOutputTokens` 是输出上限，`stopSequences` 是停止词，最多写五个。字段名是驼峰写法，前两家用的都是下划线。

抽样参数的情况和第五篇讲的很像。`temperature`、`topP`、`topK` 这三个字段还在，但在 Gemini 3.6 Flash 以及更新的模型上已经不起作用，传了会被直接忽略，文档还预告以后会改成返回 400 错误。三家里已经有两家在新模型上取消了这些参数，写多厂商代码时，稳妥的做法是默认不传，只在确定目标模型支持时才带上。

## 6.3 工具调用

流程还是那三步，先看带工具声明的请求：

```json
{
  "contents": [
    { "role": "user", "parts": [{ "text": "巴黎今天天气怎么样？" }] }
  ],
  "tools": [
    {
      "functionDeclarations": [
        {
          "name": "get_weather",
          "description": "查询某个城市当天的天气",
          "parameters": {
            "type": "object",
            "properties": {
              "city": { "type": "string", "description": "城市名" }
            },
            "required": ["city"]
          }
        }
      ]
    }
  ]
}
```
**代码 6.3.1 带工具声明的请求**

工具的声明比前两家多一层。`tools` 数组里的元素是工具组，自己写的函数都放在一个工具组的 `functionDeclarations` 数组里。每个函数的声明有名字、描述和参数格式，参数格式的字段叫 `parameters`，和 Chat Completions 一样。

模型决定调用时，响应是这样的：

```json
{
  "candidates": [
    {
      "content": {
        "role": "model",
        "parts": [
          {
            "functionCall": {
              "id": "call_8f3a2c",
              "name": "get_weather",
              "args": { "city": "巴黎" }
            },
            "thoughtSignature": "CiQBjz1rX4u2Yk0dQ7m1nB3pZx9vT…"
          }
        ]
      },
      "finishReason": "STOP"
    }
  ]
}
```
**代码 6.3.2 模型要求调用工具时的响应**

工具调用是 `parts` 里的一个带 `functionCall` 字段的 part。参数叫 `args`，和 Anthropic 一样是现成的 JSON 对象，不需要再解析。`id` 是这次调用的编号，文档里把它标成可选的，响应里带了就要在返回结果时原样带回去。

这里有两处和前两家不同。第一处是结束原因。前两家在模型要调用工具时有专门的结束原因，这里的 `finishReason` 仍然是 `STOP`，和正常说完没有区别。判断模型是不是要调用工具，只能去看 `parts` 里有没有 `functionCall`。这一点和第 04 篇的 Responses 相同。

第二处是那个 `thoughtSignature`，它是思考签名，6.5 节会讲。现在只需要知道，把这个 part 放回对话时要连它一起带上。

程序执行完工具后，带着结果发出第二次请求：

```json
{
  "contents": [
    { "role": "user", "parts": [{ "text": "巴黎今天天气怎么样？" }] },
    {
      "role": "model",
      "parts": [
        {
          "functionCall": {
            "id": "call_8f3a2c",
            "name": "get_weather",
            "args": { "city": "巴黎" }
          },
          "thoughtSignature": "CiQBjz1rX4u2Yk0dQ7m1nB3pZx9vT…"
        }
      ]
    },
    {
      "role": "user",
      "parts": [
        {
          "functionResponse": {
            "id": "call_8f3a2c",
            "name": "get_weather",
            "response": { "result": "晴，18 摄氏度" }
          }
        }
      ]
    }
  ],
  "tools": [
    {
      "functionDeclarations": [
        {
          "name": "get_weather",
          "description": "查询某个城市当天的天气",
          "parameters": {
            "type": "object",
            "properties": {
              "city": { "type": "string", "description": "城市名" }
            },
            "required": ["city"]
          }
        }
      ]
    }
  ]
}
```
**代码 6.3.3 带着工具结果的第二次请求**

模型的那条消息原样放回 `contents`。工具结果是一条 `user` 消息里的 `functionResponse` part，归属和 Anthropic 一样，放在用户这一侧。

`functionResponse` 有两个细节。它要带上函数的名字 `name`，前两家只凭编号就能对应上，这里名字是必填的。另外 `response` 必须是一个 JSON 对象，不能直接写一个字符串。工具返回的如果只是一段文字，要自己包一层，例子里包成了 `{ "result": "..." }`，里面的键名可以自己定。

## 6.4 结束原因

`finishReason` 的取值很多，常用的几个可以和前两家对上：

| 含义 | Chat Completions | Messages | generateContent |
|---|---|---|---|
| 正常说完 | `stop` | `end_turn` | `STOP` |
| 达到输出上限，被截断 | `length` | `max_tokens` | `MAX_TOKENS` |
| 要调用工具 | `tool_calls` | `tool_use` | `STOP`，看 parts |
| 被安全策略拦截 | `content_filter` | `refusal` | `SAFETY` 等 |
| 工具调用的格式不合法 | 没有对应 | 没有对应 | `MALFORMED_FUNCTION_CALL` |

安全相关的结束原因在这里分得很细，除了 `SAFETY`，还有表示内容与已有作品过于相似的 `RECITATION`、表示命中禁用内容的 `PROHIBITED_CONTENT` 等好几种。处理时不必一一区分，把 `STOP` 和 `MAX_TOKENS` 之外的值都当作没有正常完成来对待，再把具体的值记进日志就够了。

`MALFORMED_FUNCTION_CALL` 是这一家特有的，表示模型想调用工具，但生成出来的调用不合法，这时 `parts` 里通常没有可用的内容，一般的处理是重试。

还有一种情况要单独处理。如果问题出在输入上，比如提示词本身被安全策略拦截，响应里根本不会有 `candidates`，取而代之的是 `promptFeedback.blockReason`，说明输入为什么被拦。代码里如果想当然地去读 `candidates[0]`，就会在这里出错。

## 6.5 思考

### 6.5.1 参数

思考的设置放在 `generationConfig` 的 `thinkingConfig` 里：

```json
{
  "contents": [
    { "role": "user", "parts": [{ "text": "9.11 和 9.8 哪个大？" }] }
  ],
  "generationConfig": {
    "thinkingConfig": {
      "thinkingLevel": "HIGH",
      "includeThoughts": true
    }
  }
}
```
**代码 6.5.1.1 带思考设置的请求**

`thinkingLevel` 是思考的强度，对应 OpenAI 的 `reasoning_effort` 和 Anthropic 的 `effort`。文档里列出的档位有 `MINIMAL`、`LOW`、`MEDIUM`、`HIGH`、`XHIGH`，每个模型只支持其中的一部分，默认值也各不相同。Gemini 3 和 Gemini 4 的模型不能关闭思考，最低只能调到各自支持的最低档。

这组参数同样换过一次写法。Gemini 2.5 那一代用的是 `thinkingBudget`，直接指定思考最多用多少 token，和 Anthropic 早先的 `budget_tokens` 是同一种思路。到了 Gemini 3，改成了按档位设置的 `thinkingLevel`，在旧模型上用这个字段会报错。三家在这件事上走了同一条路，都从指定 token 数改成了指定档位。

`includeThoughts` 设为 `true`，表示希望拿到思考的摘要。

### 6.5.2 思考摘要和思考签名

开启 `includeThoughts` 之后，响应的 `parts` 里会多出带 `thought` 标记的 part：

```json
"parts": [
  {
    "text": "比较两个小数：整数部分相同，再比较小数部分 0.11 和 0.8……",
    "thought": true
  },
  {
    "text": "9.8 更大。",
    "thoughtSignature": "CiQBjz1rX4u2Yk0dQ7m1nB3pZx9vT…"
  }
]
```
**代码 6.5.2.1 包含思考摘要和思考签名的响应内容**

第一个 part 的 `thought` 是 `true`，说明它里面的文字是思考的摘要。它同样用的是 `text` 字段，所以取回答的时候要把带 `thought` 标记的 part 跳过去，否则思考的内容会混进回答里。和另外两家一样，这里给的是摘要，原文不提供。

`thoughtSignature` 是思考签名，文档对它的说明是模型内部推理过程的加密表示。它的作用和第 04 篇的 `encrypted_content`、第五篇的 `signature` 相同，是留给下一轮用的，要原样传回去，模型才能接上之前的思路。

它出现的位置和另外两家不同。OpenAI 和 Anthropic 都把这段数据放在专门表示思考的条目或内容块里。这里的签名可以挂在任何一个 part 上，常见的位置是 `functionCall` 的 part，或者回答的最后一个 part。上一节的工具调用示例里，签名就挂在 `functionCall` 那个 part 上。所以处理起来的原则很简单，模型返回的 `parts` 整个原样放回 `contents`，不要只挑出自己认识的字段重新拼一遍，那样会把签名丢掉。

接着上面的例子看一下具体怎么带。用户追问了一句，第二轮的请求是这样的：

```json
{
  "contents": [
    { "role": "user", "parts": [{ "text": "9.11 和 9.8 哪个大？" }] },
    {
      "role": "model",
      "parts": [
        {
          "text": "比较两个小数：整数部分相同，再比较小数部分 0.11 和 0.8……",
          "thought": true
        },
        {
          "text": "9.8 更大。",
          "thoughtSignature": "CiQBjz1rX4u2Yk0dQ7m1nB3pZx9vT…"
        }
      ]
    },
    { "role": "user", "parts": [{ "text": "那 9.11 和 9.9 呢？" }] }
  ],
  "generationConfig": {
    "thinkingConfig": {
      "thinkingLevel": "HIGH",
      "includeThoughts": true
    }
  }
}
```
**代码 6.5.2.2 第二轮请求：把上一轮的 parts 原样带上**

`contents` 里有三条消息：第一轮的问题，模型上一轮的回复，以及这一轮的新问题。中间那条 `model` 消息的 `parts` 和上一轮响应里的一模一样，带 `thought` 标记的摘要和挂着 `thoughtSignature` 的回答都在。服务端靠那段签名还原出模型上一轮的推理，模型就能接着想，不必从头再来。

这里容易犯的错误是只保存了回答的文字。很多代码在收到响应后，只把 `9.8 更大。` 这几个字存进历史，下一轮再拼成 `{ "text": "9.8 更大。" }` 发回去。这样的请求在格式上没有问题，文字也一个不差，但签名已经丢了，模型看不到自己上一轮是怎么想的。所以保存历史时要存整个 `parts` 数组，不能只存从里面取出来的文字。

丢了签名的后果在工具调用的循环里最明显。结束原因的取值里专门有一个 `MISSING_THOUGHT_SIGNATURE`，表示请求里缺少必需的思考签名。

三家放在一起看，做法已经相当一致：思考的原文不给，摘要要主动打开才返回，另外附上一段加密或签名过的数据，要求调用方原样传回。所以统一的消息结构必须给"看不懂但要原样保存"的数据留一个位置，第 08 篇会看到各个统一层是怎么做的。

## 6.6 缓存

缓存有两种用法。

第一种是隐式缓存，和 OpenAI 一样是自动的。Gemini 2.5 以及更新的模型默认开启，前缀够长就会尝试命中，调用方什么都不用做。命中了多少在 `usageMetadata.cachedContentTokenCount` 里：

```json
"usageMetadata": {
  "promptTokenCount": 5021,
  "cachedContentTokenCount": 4096,
  "candidatesTokenCount": 180,
  "totalTokenCount": 5201
}
```
**代码 6.6.1 带缓存明细的用量**

这里的口径和 OpenAI 相同，`promptTokenCount` 是输入的总量，命中缓存的部分包含在里面。第五篇说过 Anthropic 的 `input_tokens` 不含缓存的部分，三家里只有它是另一种算法。生效的门槛也因模型而异，较新的模型要求前缀达到四千多个 token。

第二种是显式缓存，做法和前两家都不一样。Anthropic 是在请求里标记断点，这里是先单独发一个请求，把要缓存的内容创建成一个服务端的缓存对象，并指定保留多久：

```json
{
  "model": "models/gemini-3.8-flash",
  "systemInstruction": {
    "parts": [{ "text": "你是一个合同审查助手。以下是公司的合同审查规范全文：……" }]
  },
  "ttl": "3600s"
}
```
**代码 6.6.2 创建缓存对象的请求体，发往 /v1beta/cachedContents**

创建成功后会得到一个形如 `cachedContents/abc123` 的名字。之后的请求里不再重复发送这段内容，只在请求体里用 `cachedContent` 字段引用这个名字：

```json
{
  "cachedContent": "cachedContents/abc123",
  "contents": [
    { "role": "user", "parts": [{ "text": "这份合同的违约条款有什么问题？" }] }
  ]
}
```
**代码 6.6.3 引用缓存对象的请求**

这种做法适合一大段固定材料被反复提问的场景，比如一份很长的文档或者一段视频。它的代价是多了一个要管理的服务端对象，有创建、有过期，保留期间还可能要付存储费用。也不是所有模型都支持，文档里写明 Gemini 4 的模型只支持隐式缓存。

对 agent 来说，隐式缓存已经够用，要做的事和第二篇讲的一样，把稳定的内容放在前面，保持前缀不变。

## 6.7 流式响应

流式调用要换一个地址，把操作从 `generateContent` 换成 `streamGenerateContent`，并在后面加上 `?alt=sse`，请求体不变：

```
https://generativelanguage.googleapis.com/v1beta/models/gemini-3.8-flash:streamGenerateContent?alt=sse
```
**代码 6.7.1 流式调用的地址**

前两家开启流式都是在请求体里加一个 `stream` 字段，这里是换地址。`alt=sse` 不能省，带上它，响应才是我们熟悉的 SSE 格式。

响应的事件是这样的：

```
data: {"candidates":[{"content":{"role":"model","parts":[{"text":"法国的首都"}]},"index":0}]}

data: {"candidates":[{"content":{"role":"model","parts":[{"text":"是巴黎。"}]},"finishReason":"STOP","index":0}],"usageMetadata":{"promptTokenCount":21,"candidatesTokenCount":8,"thoughtsTokenCount":35,"totalTokenCount":64}}
```
**代码 6.7.2 流式响应的事件序列**

这是三家里最简单的一种流式格式。事件没有名字，也没有专门的增量结构，每个事件就是一个完整的响应对象，形状和非流式的响应一模一样，只是 `parts` 里装的是这一小段新增的内容。结束原因和用量出现在最后一个事件里。

客户端要做的仍然是合并，把每个事件里的文字按顺序接起来。因为每个事件的形状和完整响应相同，解析的代码可以和非流式共用，这是它省事的地方。

有两处细节和前两家不同。工具调用的参数在这里通常是整个送到的，一个事件里就是一个完整的 `functionCall`，不像前两家那样被切成字符串片段，也就省掉了拼接再解析的步骤。另外，文档没有提到流的末尾有 `[DONE]` 这样的结束标记，连接关闭就表示结束，判断是否正常完成还是要看最后一个事件里的 `finishReason`。

## 6.8 出错的时候

错误响应的格式是 Google 各个云服务通用的那一种：

```json
{
  "error": {
    "code": 400,
    "message": "API key not valid. Please pass a valid API key.",
    "status": "INVALID_ARGUMENT"
  }
}
```
**代码 6.8.1 出错时的响应体**

`code` 是 HTTP 状态码，`status` 是一个大写的类别名，`message` 是给人看的说明。常见的几种是：400 对应 `INVALID_ARGUMENT`，请求有问题；403 对应 `PERMISSION_DENIED`，密钥没有权限；404 对应 `NOT_FOUND`，模型名或地址不对；429 对应 `RESOURCE_EXHAUSTED`，超过了频率或配额限制；500 和 503 是服务端的问题。

留意上面这个例子，密钥无效时返回的是 400，前两家返回的是 401。按状态码来判断错误类型的代码，换厂商之后要重新核对一遍。重试的原则则是一样的，只对 429 和 5xx 这类暂时性的错误重试，400、403 这类错误重试多少次都是同样的结果。

## 6.9 三家接口的对照

到这里三家的接口都看过了，把主要的差别放在一起：

| | OpenAI Chat Completions | Anthropic Messages | Gemini generateContent |
|---|---|---|---|
| 模型名的位置 | 请求体 | 请求体 | 地址 |
| 鉴权 | `Authorization: Bearer` | `x-api-key` | `x-goog-api-key` |
| 系统提示 | `system` 消息 | 顶层 `system` | 顶层 `systemInstruction` |
| 消息列表 | `messages` | `messages` | `contents` |
| 模型的角色名 | `assistant` | `assistant` | `model` |
| 消息内容 | 字符串或数组 | 内容块，靠 `type` 区分 | parts，靠字段区分 |
| 生成参数 | 顶层 | 顶层 | `generationConfig` 里 |
| 工具声明 | `tools[].function` | `tools[]` | `tools[].functionDeclarations[]` |
| 工具调用的参数 | 字符串 | 对象 | 对象 |
| 工具结果 | `tool` 消息 | `user` 消息里的 `tool_result` | `user` 消息里的 `functionResponse` |
| 要调用工具时的结束原因 | `tool_calls` | `tool_use` | `STOP` |
| 思考强度 | `reasoning_effort` | `output_config.effort` | `thinkingConfig.thinkingLevel` |
| 要原样传回的思考数据 | 没有 | `thinking` 块的 `signature` | part 上的 `thoughtSignature` |
| 输出用量是否含思考 | 含 | 含 | 不含，另记 |
| 输入用量是否含缓存 | 含 | 不含 | 含 |
| 缓存 | 自动 | 标记断点 | 自动，或单独创建缓存对象 |
| 开启流式 | `stream: true` | `stream: true` | 换地址 |
| 流式事件 | 匿名 chunk | 有名字的事件 | 完整的响应对象 |

表里的差别看着多，归纳起来只有三类。一类是名字和位置不同，写一层映射就能解决。一类是口径不同，比如用量怎么算、结束原因怎么分，转换时要做换算。还有一类是结构不同，比如内容块和 parts、思考数据挂在哪里，这决定了统一的消息结构该长什么样。第 08 篇会拿这三类差别去对照各个统一层的做法。

最后说一下开头提到的 Interactions。它是 Google 新一代的接口，地址是 `/v1beta/interactions`，模型名回到了请求体里，输入放在 `input`，字段名改成了下划线写法，可以由服务端保存对话状态，流式事件也有了名字。把这些特点和第 04 篇对一下，会发现它和 OpenAI 的 Responses 非常接近。官方文档说新的模型能力今后会优先出现在它上面，generateContent 则继续支持。另外 Google 还提供了一个 OpenAI 兼容的地址 `https://generativelanguage.googleapis.com/v1beta/openai/`，可以直接用 Chat Completions 的格式调用 Gemini，文档里标明它还在测试阶段，支持的功能不全。兼容接口到底能兼容到什么程度，正是下一篇要讲的。

## 小结

- generateContent 的模型名写在地址里，格式是 `/v1beta/models/{模型名}:generateContent`，baseUrl 要带 `/v1beta`，密钥放在 `x-goog-api-key`。
- 对话放在 `contents`，角色只有 `user` 和 `model`；消息由 parts 组成，靠出现的字段来区分类型。
- 系统提示放在 `systemInstruction`，生成参数收在 `generationConfig`，字段名是驼峰写法；新模型上抽样参数已不起作用。
- 工具声明在 `functionDeclarations` 里，调用是 `functionCall`，参数是对象；结果是 `user` 消息里的 `functionResponse`，内容必须是对象。
- 模型要调用工具时 `finishReason` 仍是 `STOP`，要看 parts；输入被拦截时没有 `candidates`，要看 `promptFeedback`。
- 思考用 `thinkingConfig` 设置，摘要是带 `thought` 标记的 part；思考签名挂在 part 上，模型返回的 parts 要整个原样传回。
- 用量里回答和思考分开记，输入包含缓存的部分。缓存默认自动，也可以单独创建缓存对象再引用。
- 流式要换成 `streamGenerateContent?alt=sse`，每个事件是一个完整的响应对象。

下一篇《07 "OpenAI 兼容"的现实》，我们看国产模型和开源推理框架：它们都说自己兼容 OpenAI，实际用起来差在哪里。

## 延伸阅读

- Google 文档中的 [generateContent API 参考](https://aistudio.google.com/api-reference/generate-content)，字段的完整列表以它为准。
- Google 文档中的 [Function calling](https://aistudio.google.com/docs/function-calling) 与 [Thinking](https://aistudio.google.com/docs/thinking) 指南。
- Google 文档中的 [Caching](https://aistudio.google.com/docs/caching) 指南，讲隐式缓存和显式缓存。
- Google 文档中的 [Interactions API 概览](https://aistudio.google.com/docs/interactions-overview)，了解新一代接口。
