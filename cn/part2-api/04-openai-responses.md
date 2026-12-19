# 04 OpenAI Responses API：新一代接口有什么不同

> 系列：AI 研究所 · 第二部分 各家模型 API 的异同

上一篇讲的 Chat Completions 是行业里用得最广的接口。但 OpenAI 自己在 2025 年 3 月又推出了一个新接口，叫 Responses，并且建议新项目优先使用它。

这一篇回答三个问题：消息列表哪里不够用了，新接口改了什么，以及我们什么时候才需要换过去。读的时候可以把上一篇放在手边对照，两个接口做的是同一件事，只是组织数据的方式不同。

## 4.1 消息列表哪里不够用了

Chat Completions 的核心是一个消息列表：进去的是几条消息，出来的是一条 `assistant` 消息。在模型只会说话的年代，这个结构刚刚好。

后来模型能做的事多了起来。推理模型在回答之前要先思考，思考的内容既不属于用户的输入，也不算最终的回答。模型还可以自己搜索网页、运行代码，这些动作发生在服务端，同样需要一个地方来记录。一条 `assistant` 消息只有 `content` 和 `tool_calls` 两个位置，这些新东西放不进去。上一篇说 OpenAI 的推理模型在 Chat Completions 里不返回思考内容，根源就在这里，协议里没有给它留位置。

另一个问题是状态。Chat Completions 不保存任何东西，每一轮都要把全部历史重新发一遍。思考内容既然没有返回给你，你也就无法在下一轮把它带回去，模型每一轮都得从头想起。

OpenAI 更早的时候做过一次尝试，叫 Assistants 接口，把会话和消息都存在服务端，但用起来概念太多，一直没有流行开，已经在 2026 年 8 月下线。Responses 是在它和 Chat Completions 的经验之上重新设计的，Assistants 留下的位置也由它接替。

## 4.2 同一个请求，换一种写法

还是上一篇那个问题，用 Responses 接口来问：

```bash
curl https://api.openai.com/v1/responses \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -d '{
    "model": "gpt-6-luna",
    "instructions": "你是一个地理老师，回答要简短。",
    "input": "法国的首都是哪里？"
  }'
```
**代码 4.2.1 用 curl 调用 Responses 接口**

地址从 `/chat/completions` 换成了 `/responses`，鉴权方式没有变。请求体有两处不同。系统提示从消息列表里拿了出来，单独放在 `instructions` 字段。用户的输入放在 `input` 里，它可以直接是一个字符串，也可以是一个数组，里面放多条消息，写法和上一篇的 `messages` 很接近。

响应是这样的：

```json
{
  "id": "resp_67cb32528d6881909eb2859a55e18a85",
  "object": "response",
  "created_at": 1741369938,
  "status": "completed",
  "model": "gpt-6-luna",
  "output": [
    {
      "type": "message",
      "id": "msg_67cb3252cfac8190865744873aada798",
      "status": "completed",
      "role": "assistant",
      "content": [
        { "type": "output_text", "text": "法国的首都是巴黎。", "annotations": [] }
      ]
    }
  ],
  "usage": {
    "input_tokens": 31,
    "output_tokens": 8,
    "total_tokens": 39
  }
}
```
**代码 4.2.2 Responses 接口的响应**

对照上一篇的响应，能看出三处变化。

`choices` 没有了，换成了 `output`。它是一个数组，里面的每个元素叫一个条目（item），用 `type` 说明自己是什么。这个例子里只有一个条目，类型是 `message`，也就是模型说的话。回答的文字在这条消息的 `content` 数组里，是一个类型为 `output_text` 的内容块。官方 SDK 提供了一个叫 `output_text` 的便捷属性，可以直接取出全部文字，但它是 SDK 加的，原始的 JSON 里并没有这个字段。

`finish_reason` 也没有了，换成了顶层的 `status`。正常结束是 `completed`；没能正常说完时是 `incomplete`，具体原因写在 `incomplete_details.reason` 里，比如 `max_output_tokens` 表示被输出上限截断，`content_filter` 表示被安全策略拦截。

`usage` 里的字段改了名，`prompt_tokens` 变成 `input_tokens`，`completion_tokens` 变成 `output_tokens`，含义不变。

## 4.3 输出是一个条目列表

把输出做成条目列表，是这个接口最重要的设计。模型在一次请求里做的每一件事，都对应一个条目，按发生的先后排在 `output` 里。

用推理模型时就能看出它的用处。在请求里加上思考相关的设置：

```json
{
  "model": "gpt-6-luna",
  "input": "9.11 和 9.8 哪个大？",
  "reasoning": { "effort": "medium", "summary": "auto" }
}
```
**代码 4.3.1 带思考设置的请求**

思考强度在这里写成 `reasoning.effort`，对应上一篇的 `reasoning_effort`，可选的档位也一样。`summary` 设为 `auto`，表示希望拿到思考的摘要，不写这一项就不会返回摘要。响应的 `output` 里会出现两个条目：

```json
"output": [
  {
    "type": "reasoning",
    "id": "rs_6876cf02e0bc8192b74af0fb64b715ff",
    "summary": [
      { "type": "summary_text", "text": "比较两个小数：先看整数部分相同，再比较小数部分 0.11 和 0.8……" }
    ]
  },
  {
    "type": "message",
    "id": "msg_6876cf054f58819284ecc1058131305d",
    "role": "assistant",
    "content": [
      { "type": "output_text", "text": "9.8 更大。", "annotations": [] }
    ]
  }
]
```
**代码 4.3.2 包含思考条目的输出**

第一个条目的类型是 `reasoning`，记录的是模型的思考，第二个才是回答。思考在协议里终于有了自己的位置。

这里拿到的是摘要，是模型对自己思考过程的概述。思考的原文 OpenAI 不对外提供，这一点和上一篇一样。在不让服务端保存响应的用法下，这个条目里还会多出一个 `encrypted_content` 字段，里面是加密过的思考内容。它是给下一轮请求用的，下一节会讲到。早先要在请求里写上 `"include": ["reasoning.encrypted_content"]` 才会返回它，这个写法现在仍然被接受，但已经不是必需的了。

## 4.4 状态可以存在服务端

Responses 默认会把每次的请求和响应保存在服务端。有了这个前提，多轮对话就不必再重发历史，只要告诉服务端接着哪一次往下聊：

```json
{
  "model": "gpt-6-luna",
  "previous_response_id": "resp_67cb32528d6881909eb2859a55e18a85",
  "input": "那德国呢？"
}
```
**代码 4.4.1 用 previous_response_id 续接上一轮**

`previous_response_id` 填的是上一次响应的 `id`。服务端会把那一次以及更早的内容找出来，接在这次的输入前面，其中也包括模型之前的思考。推理模型因此能接着上一轮的思路往下想，这是它在这个接口里表现更好的主要原因。

用这个功能时有三件事要清楚。第一，不重发历史不等于不收费，之前的内容仍然要进入上下文窗口，照样按输入 token 计费。第二，`instructions` 不会被继承，每次请求都要重新带上，否则这一轮就没有系统提示。第三，你的对话存在了 OpenAI 那边，响应对象默认保存 30 天，数据政策以它的文档为准。

续接上一轮还有另一种写法。可以先用 Conversations 接口创建一个会话对象，之后每次请求用 `conversation` 参数指向它，这一轮的输入和输出会自动记进这个会话里，不必再一环一环地引用上一次响应的 `id`。

不想让服务端保存，可以把 `store` 设为 `false`。这时接口退回到和 Chat Completions 一样的用法，历史由你自己保管，每次放进 `input` 里发过去。上一节的加密思考内容就是为这种情况准备的。服务端不保存，就默认把思考加密后交给你，这时响应里的 `reasoning` 条目是这样的：

```json
{
  "type": "reasoning",
  "id": "rs_6876cf02e0bc8192b74af0fb64b715ff",
  "summary": [],
  "encrypted_content": "gAAAAABoeM8Fq3v1ZkX0r…"
}
```
**代码 4.4.2 带加密思考内容的 reasoning 条目**

`encrypted_content` 是一长串密文，只有 OpenAI 的服务端解得开，你的程序不需要也没办法读懂它。这个例子没有要求摘要，所以 `summary` 是空的。下一轮请求时，把上一轮 `output` 里的条目原样放回 `input`，再接上新的问题：

```json
{
  "model": "gpt-6-luna",
  "store": false,
  "input": [
    { "role": "user", "content": "9.11 和 9.8 哪个大？" },
    {
      "type": "reasoning",
      "id": "rs_6876cf02e0bc8192b74af0fb64b715ff",
      "summary": [],
      "encrypted_content": "gAAAAABoeM8Fq3v1ZkX0r…"
    },
    {
      "type": "message",
      "id": "msg_6876cf054f58819284ecc1058131305d",
      "role": "assistant",
      "content": [{ "type": "output_text", "text": "9.8 更大。", "annotations": [] }]
    },
    { "role": "user", "content": "那 9.11 和 9.9 呢？" }
  ]
}
```
**代码 4.4.3 自己保管历史时的第二轮请求**

`input` 里按顺序放着四样东西：第一轮的问题，模型当时的思考，模型当时的回答，以及这一轮的新问题。服务端收到后把密文解开，模型就能看到自己之前的思考，效果和用 `previous_response_id` 续接是一样的，区别只在于历史由谁保管。传回 `reasoning` 条目时不要改动里面的任何内容，密文一旦对不上就解不开了。

## 4.5 工具：自己的函数和内置工具

### 4.5.1 函数调用

声明自己的工具时，格式比 Chat Completions 少了一层嵌套，名字、描述和参数直接写在工具对象里：

```json
"tools": [
  {
    "type": "function",
    "name": "get_weather",
    "description": "查询某个城市当天的天气",
    "parameters": {
      "type": "object",
      "properties": { "city": { "type": "string" } },
      "required": ["city"]
    }
  }
]
```
**代码 4.5.1.1 声明函数工具**

模型决定调用时，`output` 里会出现一个类型为 `function_call` 的条目：

```json
{
  "type": "function_call",
  "id": "fc_67ca09c6bedc8190a7abfec07b1a1332",
  "call_id": "call_abc123",
  "name": "get_weather",
  "arguments": "{\"city\":\"巴黎\"}",
  "status": "completed"
}
```
**代码 4.5.1.2 模型要求调用函数时的 function_call 条目**

`arguments` 仍然是一个装着 JSON 的字符串。要留意的是这时顶层的 `status` 依然是 `completed`，这个接口没有专门表示"要调用工具"的状态，判断的办法是看 `output` 里有没有 `function_call` 条目。

你的程序执行完工具后，把结果作为一个 `function_call_output` 条目放进下一次请求的 `input`，用 `call_id` 和刚才那次调用对应起来：

```json
{ "type": "function_call_output", "call_id": "call_abc123", "output": "晴，18 摄氏度" }
```
**代码 4.5.1.3 把函数结果发回去的 function_call_output 条目**

流程和上一篇完全一样，都是模型提出请求、程序执行、把结果发回去再请求一次，只是工具结果从一条 `tool` 消息变成了一个条目。

### 4.5.2 内置工具

Responses 还提供了一批由 OpenAI 在服务端执行的工具，包括网页搜索、文件检索、代码解释器等，也可以直接连接远程的 MCP 服务器。使用时只需要在 `tools` 里写上类型：

```json
"tools": [{ "type": "web_search" }]
```
**代码 4.5.2.1 声明内置的网页搜索工具**

模型判断需要搜索时，搜索直接在服务端完成，你的程序不用做任何事。同一次响应的 `output` 里会先出现一个 `web_search_call` 条目，记录这次搜索，后面跟着的 `message` 条目就是根据搜索结果写出的回答，引用的网址放在文字块的 `annotations` 里。

内置工具省掉了调用方的一整轮往返，代价是它们只存在于 OpenAI 的平台上，另外计费，换一家厂商就没有了。

## 4.6 流式事件

流式响应仍然基于 SSE，但事件的组织方式变了。Chat Completions 的每个 chunk 长得都一样，要靠检查 `delta` 里有什么字段来判断发生了什么。Responses 给每种事件起了名字：

```
event: response.created
data: {"type":"response.created","response":{"id":"resp_abc123","status":"in_progress"}}

event: response.output_item.added
data: {"type":"response.output_item.added","output_index":0,"item":{"type":"message","id":"msg_abc123","role":"assistant","content":[]}}

event: response.output_text.delta
data: {"type":"response.output_text.delta","item_id":"msg_abc123","output_index":0,"content_index":0,"delta":"法国的首都"}

event: response.output_text.delta
data: {"type":"response.output_text.delta","item_id":"msg_abc123","output_index":0,"content_index":0,"delta":"是巴黎。"}

event: response.completed
data: {"type":"response.completed","response":{"id":"resp_abc123","status":"completed","usage":{"input_tokens":31,"output_tokens":8,"total_tokens":39}}}
```
**代码 4.6.1 流式响应的事件序列**

事件名说明了它是什么：一个条目开始了，文字增加了一段，整个响应结束了。文字的增量在 `response.output_text.delta` 事件的 `delta` 字段里，工具调用参数的增量有自己单独的事件，思考摘要的增量也有。每个增量事件都带着 `output_index`，指明它属于第几个条目，客户端按条目分别合并即可。

最后一个事件 `response.completed` 里带着完整的响应对象，用量也在里面，不需要像 Chat Completions 那样额外打开开关。流的末尾也不再有 `[DONE]` 这一行。

## 4.7 两个接口的对照

把前面提到的差异放在一起：

| | Chat Completions | Responses |
|---|---|---|
| 地址 | `/chat/completions` | `/responses` |
| 系统提示 | `messages` 里的 `system` 消息 | 顶层的 `instructions` |
| 输入 | `messages` | `input`，字符串或条目数组 |
| 输出 | `choices[0].message` | `output` 条目数组 |
| 结束原因 | `finish_reason` | `status` 与 `incomplete_details` |
| 输出上限 | `max_completion_tokens` | `max_output_tokens` |
| 思考强度 | `reasoning_effort` | `reasoning.effort` |
| 思考内容 | 不返回 | 可返回摘要和加密内容 |
| 工具调用 | 消息里的 `tool_calls` | `function_call` 条目 |
| 工具结果 | `tool` 消息 | `function_call_output` 条目 |
| 状态 | 不保存 | 默认保存，可用 `previous_response_id` 或 `conversation` 续接 |
| 内置工具 | 基本没有 | 网页搜索、文件检索、代码解释器等 |
| 用量字段 | `prompt_tokens`、`completion_tokens` | `input_tokens`、`output_tokens` |
| 流式结尾 | `[DONE]` | `response.completed` 事件 |

## 4.8 什么时候需要迁移

如果你只用 OpenAI 的模型，新项目可以直接从 Responses 开始。用推理模型时它的好处最明显，思考能跨轮次保留，多步工具调用的效果更好，缓存命中率也更高。想用网页搜索这类内置工具的话，更是只有这一个选择。OpenAI 的新功能也会优先出现在这个接口上，上一篇提到的那两个旗舰模型，工具调用就只能走它。

如果你的应用要同时支持多家厂商，情况就不一样了。上一篇说过，其他厂商兼容的是 Chat Completions，实现了 Responses 接口的还很少。服务端状态和内置工具这些特性又和 OpenAI 的平台绑在一起，用得越多，换厂商就越难。

本系列要写的 agent 不绑定任何一家厂商，历史消息由我们自己管理，工具由我们自己执行，所以后面的代码以 Chat Completions 作为 OpenAI 这一侧的接入方式。这样做的代价是 OpenAI 那几个只在 Responses 里支持工具调用的模型暂时用不上，需要时得为它们单独接一遍。学 Responses 的收获在于它的设计思路：把输出做成带类型的条目列表，让思考、工具调用和回答各有各的位置。下一篇的 Anthropic 接口用的是同一个思路，第 08 篇介绍的几个统一层，消息结构也都是这样设计的。

## 小结

- Responses 是 OpenAI 在 2025 年推出的新接口，地址是 `/responses`，系统提示放在 `instructions`，输入放在 `input`。
- 输出是一个条目列表，回答、思考、工具调用各是一种条目，按发生的顺序排列。结束状态看顶层的 `status`。
- 思考在这里有了位置：可以拿到摘要，也可以拿到加密后的内容留给下一轮用，原文仍然不提供。
- 服务端默认保存状态，用 `previous_response_id` 续接上一轮，历史照样计费；把 `store` 设为 `false` 就回到自己管理历史的用法。
- 工具分两类：自己的函数由调用方执行，写法和流程与 Chat Completions 对应；内置工具由 OpenAI 在服务端执行。
- 流式响应是一串有名字的事件，用量在最后的 `response.completed` 里。
- 只用 OpenAI 时值得用它，要兼容多家厂商时 Chat Completions 仍然是更稳妥的选择。

下一篇《05 Anthropic Messages API》，我们看第二家厂商的接口：系统提示为什么是独立字段，内容块是怎么回事，以及它在思考和缓存上与 OpenAI 有哪些不同的做法。

## 延伸阅读

- OpenAI API Reference 中的 [Responses](https://developers.openai.com/api/reference/resources/responses) 一节。
- OpenAI 文档中的 [Migrate to the Responses API](https://developers.openai.com/api/docs/guides/migrate-to-responses) 指南，有两个接口的逐项对照。
- OpenAI 文档中的 [Reasoning models](https://developers.openai.com/api/docs/guides/reasoning) 指南，讲思考摘要与加密内容的用法。
