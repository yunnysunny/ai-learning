# 05 Anthropic Messages API：内容块贯穿始终

> 系列：AI 研究所 · 第二部分 各家模型 API 的异同

前两篇看的都是 OpenAI 的接口。这一篇换一家厂商，看 Anthropic 给 Claude 系列模型提供的 Messages 接口。

它和 Chat Completions 做的是同一件事，发一个消息列表过去，拿一条模型的回复回来。但它在几个关键的地方做了不同的选择：系统提示是独立的字段，消息的内容统一用内容块表示，思考有自己的内容块并且要求原样传回，缓存要由调用方显式标记。上一篇说 Responses 把输出做成了带类型的条目列表，Anthropic 的内容块是更早的同一种思路。读这一篇时可以把第 03 篇放在手边对照。

## 5.1 发出第一个请求

还是那个问题，这次问 Claude：

```bash
curl https://api.anthropic.com/v1/messages \
  -H "Content-Type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -d '{
    "model": "claude-opus-5-5",
    "max_tokens": 1024,
    "system": "你是一个地理老师，回答要简短。",
    "messages": [
      { "role": "user", "content": "法国的首都是哪里？" }
    ]
  }'
```
**代码 5.1.1 用 curl 调用 Messages 接口**

对照第 03 篇的第一个请求，能看出四处不同。

第一处是鉴权。密钥放在 `x-api-key` 请求头里，直接写密钥本身，没有 `Bearer` 前缀。

第二处是多了一个必填的请求头 `anthropic-version`，它的值是一个日期，表示你按哪一版接口规范来调用。Anthropic 用它来发布不兼容的改动：接口行为要变的时候，会推出一个新的日期，老代码继续发旧日期，行为就保持不变，等准备好了再切换。本文的示例都按 `2026-10-21` 这一版来写，它之前的版本是 `2023-06-01`，网上的大量旧教程用的还是那一版。

第三处是 `max_tokens` 成了必填项。Chat Completions 里输出上限可以不写，这里不写会直接报错。

第四处是系统提示。它没有放在消息列表里，单独占了顶层的 `system` 字段，下一节细说。

地址是 `https://api.anthropic.com` 加上 `/v1/messages`。这里有一个很容易踩的坑：OpenAI 的 SDK 习惯把 `/v1` 算在 baseUrl 里，Anthropic 的 SDK 则把 `/v1` 算在路径里，baseUrl 只写到域名为止。在配置里把 baseUrl 写成 `https://api.anthropic.com/v1`，SDK 实际请求的就是 `/v1/v1/messages`，得到一个 404。接第三方的 Anthropic 兼容服务时，这是最常见的配置错误。

响应是这样的：

```json
{
  "id": "msg_01XFDUDYJgAACzvnptvVoYEL",
  "type": "message",
  "role": "assistant",
  "model": "claude-opus-5-5",
  "content": [
    { "type": "text", "text": "法国的首都是巴黎。" }
  ],
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "usage": {
    "input_tokens": 28,
    "output_tokens": 9
  }
}
```
**代码 5.1.2 Messages 接口的响应**

响应本身就是一条 `assistant` 消息，外面没有 `choices` 那一层，这个接口一次只生成一个回答。回答的文字在 `content` 数组的第一个元素里。结束原因叫 `stop_reason`，正常说完时的值是 `end_turn`。`usage` 里的字段名和上一篇的 Responses 一样，是 `input_tokens` 和 `output_tokens`。

## 5.2 请求体里有什么

### 5.2.1 系统提示是独立字段

在 Chat Completions 里，系统提示是消息列表的第一条消息，角色是 `system`。在 Messages 接口里，它被拿到了消息列表外面，放在顶层的 `system` 字段，`messages` 里只放对话本身。

`system` 可以直接写成一个字符串，也可以写成一个数组，里面是若干个文字块。写成数组的用处在 5.6 节讲缓存时会看到，缓存标记要挂在具体的块上。

这样设计的理由是系统提示和对话的性质不同。系统提示是开发者对模型的设定，在整个对话里通常不变，对话则是一轮一轮增长的。把两者分开以后，消息列表里就只剩下两种角色，规则也变得简单：列表从 `user` 开始，`user` 和 `assistant` 交替出现。

这条规则在较新的模型上有了一点松动，它们允许在对话中途插入一条角色为 `system` 的消息，用来追加开发者的指令。这是为了不破坏缓存而加的能力，开头的系统提示仍然要写在顶层的 `system` 字段里。

### 5.2.2 内容块

这个接口最核心的设计是内容块（content block）。一条消息的 `content` 是一个数组，里面的每个元素是一个内容块，用 `type` 说明自己是什么。

第二篇讲多模态时见过这种结构，Chat Completions 只在发图片时才用到它。在 Messages 接口里，所有内容都是内容块，种类也多得多：

| 类型 | 出现在 | 内容 |
|---|---|---|
| `text` | 用户消息和模型消息 | 一段文字 |
| `image` | 用户消息 | 一张图片 |
| `document` | 用户消息 | 一份文档，比如 PDF |
| `thinking` | 模型消息 | 模型的思考 |
| `tool_use` | 模型消息 | 模型提出的一次工具调用 |
| `tool_result` | 用户消息 | 一次工具调用的结果 |

请求里的 `content` 可以简写成一个字符串，上面第一个请求就是这么写的，它等价于只有一个 `text` 块的数组。响应里的 `content` 永远是数组。

内容块带来的好处是一条消息可以按顺序包含好几样东西。模型的一次回复里可以先有一段思考，再有一句说明，然后是两次工具调用，它们在 `content` 数组里依次排开。Chat Completions 的 `assistant` 消息只有 `content` 和 `tool_calls` 两个固定的位置，谁先谁后、中间穿插了什么都表达不出来。

### 5.2.3 生成参数

常用的参数和 Chat Completions 是对应的：`max_tokens` 是输出上限，`stop_sequences` 对应那边的 `stop`，`stream` 和 `tools` 的名字都没有变。

抽样参数是一个明显的差别。第二篇讲的 temperature 和 top_p，在 `2026-10-21` 这一版接口里已经不能用了。请求里带上 `temperature`、`top_p` 或 `top_k` 中的任何一个，哪怕写的是默认值，都会得到 400 错误，模型一律按默认的方式抽样。在旧版本 `2023-06-01` 上，较早的模型仍然接受这些参数，较新的模型同样只认默认值。

这对写多厂商代码有直接的影响。在 OpenAI 那边习惯性地带上 `temperature: 0`，换到这里会直接报错，统一层要负责把这类参数去掉。想让输出更稳定，只能靠提示词和结构化输出这类手段。

## 5.3 工具调用

工具调用的流程和第 03 篇完全一样，区别都在格式上。先看带工具声明的请求：

```json
{
  "model": "claude-opus-5-5",
  "max_tokens": 1024,
  "messages": [
    { "role": "user", "content": "巴黎今天天气怎么样？" }
  ],
  "tools": [
    {
      "name": "get_weather",
      "description": "查询某个城市当天的天气",
      "input_schema": {
        "type": "object",
        "properties": {
          "city": { "type": "string", "description": "城市名" }
        },
        "required": ["city"]
      }
    }
  ]
}
```
**代码 5.3.1 带工具声明的请求**

工具的声明比 Chat Completions 少一层嵌套，名字和描述直接写在工具对象里。描述参数格式的字段叫 `input_schema`，那边叫 `parameters`，内容都是 JSON Schema。

模型决定调用时，响应是这样的：

```json
{
  "role": "assistant",
  "content": [
    { "type": "text", "text": "我来查一下巴黎的天气。" },
    {
      "type": "tool_use",
      "id": "toolu_01A09q90qw90lq917835lq9",
      "name": "get_weather",
      "input": { "city": "巴黎" }
    }
  ],
  "stop_reason": "tool_use"
}
```
**代码 5.3.2 模型要求调用工具时的响应**

工具调用是 `content` 里的一个 `tool_use` 块，它前面还可以有一个 `text` 块，是模型在调用之前说的一句话。`stop_reason` 是 `tool_use`，对应 OpenAI 那边的 `tool_calls`。

最值得注意的是 `input`。它是一个 JSON 对象，可以直接使用。Chat Completions 的 `arguments` 是一个装着 JSON 的字符串，拿到后要自己再解析一次。这是两家接口之间最容易写错的差别之一，从一边转换到另一边时，要记得做一次序列化或者解析。

程序执行完工具后，带着结果发出第二次请求：

```json
{
  "model": "claude-opus-5-5",
  "max_tokens": 1024,
  "messages": [
    { "role": "user", "content": "巴黎今天天气怎么样？" },
    {
      "role": "assistant",
      "content": [
        { "type": "text", "text": "我来查一下巴黎的天气。" },
        {
          "type": "tool_use",
          "id": "toolu_01A09q90qw90lq917835lq9",
          "name": "get_weather",
          "input": { "city": "巴黎" }
        }
      ]
    },
    {
      "role": "user",
      "content": [
        {
          "type": "tool_result",
          "tool_use_id": "toolu_01A09q90qw90lq917835lq9",
          "content": "晴，18 摄氏度"
        }
      ]
    }
  ],
  "tools": [
    {
      "name": "get_weather",
      "description": "查询某个城市当天的天气",
      "input_schema": {
        "type": "object",
        "properties": {
          "city": { "type": "string", "description": "城市名" }
        },
        "required": ["city"]
      }
    }
  ]
}
```
**代码 5.3.3 带着工具结果的第二次请求**

模型的那条回复原样放回消息列表，这一点和第 03 篇相同。工具结果的写法则不一样：这个接口没有 `tool` 角色，工具结果是 `user` 消息里的一个 `tool_result` 块，用 `tool_use_id` 和刚才那次调用对应起来。从模型的角度看，工具结果和用户说的话一样，都是外面交给它的输入，所以归在 `user` 这一侧。

有两个细节要留意。工具执行失败时，不要把这个块省掉，照样返回一个 `tool_result`，在里面加上 `"is_error": true`，把错误信息写进 `content`，模型看到后会自己想办法。另外，模型可能在一次回复里提出好几次工具调用，这时要把所有的结果放在同一条 `user` 消息里，每个结果一个 `tool_result` 块，不要拆成好几条消息。

## 5.4 结束原因

`stop_reason` 的取值和 Chat Completions 的 `finish_reason` 大致能对上：

| 含义 | Chat Completions | Messages |
|---|---|---|
| 正常说完 | `stop` | `end_turn` |
| 遇到了指定的停止词 | `stop` | `stop_sequence` |
| 达到输出上限，被截断 | `length` | `max_tokens` |
| 要调用工具 | `tool_calls` | `tool_use` |
| 被安全策略拒绝 | `content_filter` | `refusal` |
| 服务端工具还没跑完，需要继续 | 没有对应 | `pause_turn` |

这里比 OpenAI 分得更细。正常说完和遇到停止词是两个不同的值，遇到停止词时，响应里的 `stop_sequence` 字段还会告诉你具体是哪一个。`pause_turn` 只在使用 Anthropic 服务端执行的工具时才会出现，表示这一轮还没有做完，把响应原样追加到消息列表再请求一次就能继续。

`refusal` 要特别注意。模型被安全策略拒绝时，HTTP 状态码仍然是 200，看起来是一次成功的调用，只有 `stop_reason` 能告诉你发生了什么。第二篇说每次都要检查结束原因，在这里尤其如此，应该先看 `stop_reason` 再去读 `content`。

## 5.5 思考

### 5.5.1 参数

第 03 篇和第 04 篇讲了 OpenAI 的思考参数，Anthropic 这边的写法是两个字段配合：

```json
{
  "model": "claude-opus-5-5",
  "max_tokens": 16000,
  "thinking": { "type": "adaptive", "display": "summarized" },
  "output_config": { "effort": "high" },
  "messages": [
    { "role": "user", "content": "9.11 和 9.8 哪个大？" }
  ]
}
```
**代码 5.5.1.1 带思考设置的请求**

`thinking` 决定思考的方式。`adaptive` 的意思是让模型自己判断要不要想、想多久，简单的问题少想，难的问题多想。`output_config.effort` 决定思考的强度，有 `low`、`medium`、`high`、`xhigh`、`max` 五档，作用和 OpenAI 的 `reasoning_effort` 相同。

这组参数经历过一次大的改动，查资料时很容易看到旧写法。早先的写法是 `"thinking": {"type": "enabled", "budget_tokens": 10000}`，由调用方直接指定思考最多用多少 token。较新的模型已经不接受这种写法，传了会报错，思考深度统一用 `effort` 来控制。各个模型的默认行为也不一样，有的默认开启思考，有的不允许关闭，用之前要查这个模型自己的说明。

和 OpenAI 一样，思考和回答共用 `max_tokens` 这个额度，思考按输出 token 计费，所以用推理模型时 `max_tokens` 要留得宽裕一些。

### 5.5.2 思考块

开启思考后，响应的 `content` 里会多出一个 `thinking` 块，排在回答的前面：

```json
"content": [
  {
    "type": "thinking",
    "thinking": "比较两个小数：整数部分相同，再比较小数部分 0.11 和 0.8……",
    "signature": "EqQBCgIYAhIM1gbcDa9GJwZA2b3hGgxBdjrkzLoky3dl1pk…"
  },
  { "type": "text", "text": "9.8 更大。" }
]
```
**代码 5.5.2.1 包含思考块的响应内容**

`thinking` 字段里是思考的内容。和 OpenAI 一样，这里给出的是一份摘要，思考的原文不对外提供。请求里的 `display` 控制要不要这份摘要：写 `summarized` 会返回，较新的模型上默认值是 `omitted`，这时思考块照样出现，但 `thinking` 字段是一个空字符串。不管怎么设置，思考都照常进行，也照常计费，`display` 只影响你能不能看到。

`signature` 是一段签名，作用相当于上一篇的 `encrypted_content`。多轮对话或者工具调用循环里，要把之前的 `thinking` 块连同签名原样放回消息列表，服务端验证签名之后，模型才能接着之前的思路往下想。上一节的工具调用示例如果开了思考，`assistant` 那条消息的 `content` 里就会多一个 `thinking` 块，放回去的时候不能把它删掉，也不能改动其中的任何内容，`thinking` 字段是空字符串的块同样要保留。

思考块还和模型绑定。一个模型产生的思考块，换一个模型往往读不了，服务端会把它丢弃。对话中途切换模型是可以的，代价是之前的思考用不上了。

和上一篇对照起来看，两家做的是同一件事：思考的原文不给，摘要可选，另外交给你一段读不懂的数据，下一轮原样传回。差别在于 Anthropic 把它做成了消息内容的一部分，不依赖服务端保存状态，而 OpenAI 要在 Responses 接口里才有这个机制。

### 5.5.3 前缀检查：思考块和它之前的对话绑定

较新的模型在签名上又加了一层约束，文档里叫前缀检查（prefix check）。思考块的签名里记录了产生它时的对话前缀，也就是顶层的 `system`、`tools` 里的那组工具，以及这个块之前的所有消息。把思考块传回去的时候，服务端会核对这段前缀有没有变过。变了，这个块就失效，它后面的思考块也跟着一起失效。

这个规则和第二篇讲的缓存前缀匹配很像，都要求前面的内容一个字节都不能变。两者的后果不一样：缓存没对上只是多花钱，前缀检查没通过则可能让请求直接失败。在 Claude Fable 5.2 上，没通过检查的请求一律返回 400，报错信息大致是这样：

```
messages.5.content.0: Invalid `signature` in `thinking` block. The block is bound to a different conversation.
```
**代码 5.5.3.1 前缀检查没有通过时的报错**

其他几个较新的模型也做这项检查，没通过时可能报错，也可能放行，各个模型和平台的处理不完全相同。写代码时按最严格的情况来准备比较稳妥。

哪些做法会让检查失败，可以对照自己的代码看一下。对话中途改写系统提示或者工具列表会失败。修改、删除或者调换前面的某一条消息会失败，常见的例子是为了省 token 把旧的工具结果删掉。每次请求往前面的消息里塞一段提醒，下次请求再把它拿掉，同样会失败。从一串思考块的中间抽掉一个、保留后面的，也不行。

举一个最常见的例子。很多应用喜欢在系统提示里写上当前时间，每次请求都重新生成一遍。第一次请求是这样的：

```json
{
  "model": "claude-fable-5-2",
  "max_tokens": 16000,
  "system": "你是一个出行助手。当前时间：2026-12-13 10:00",
  "tools": [{ "name": "get_weather", "description": "查询某个城市当天的天气", "input_schema": { "type": "object", "properties": { "city": { "type": "string" } }, "required": ["city"] } }],
  "messages": [
    { "role": "user", "content": "巴黎今天适合出门吗？" }
  ]
}
```
**代码 5.5.3.2 第一次请求：系统提示里带着当前时间**

模型先思考，然后提出调用 `get_weather`。响应里有一个 `thinking` 块和一个 `tool_use` 块，这个思考块的签名里记下了当时的前缀，其中就包括那句"当前时间：2026-12-13 10:00"。

程序执行完工具，带着结果发出第二次请求。这时已经过了一分钟，系统提示被重新生成了一遍：

```json
{
  "model": "claude-fable-5-2",
  "max_tokens": 16000,
  "system": "你是一个出行助手。当前时间：2026-12-13 10:01",
  "tools": [{ "name": "get_weather", "description": "查询某个城市当天的天气", "input_schema": { "type": "object", "properties": { "city": { "type": "string" } }, "required": ["city"] } }],
  "messages": [
    { "role": "user", "content": "巴黎今天适合出门吗？" },
    {
      "role": "assistant",
      "content": [
        { "type": "thinking", "thinking": "", "signature": "EqQBCgIYAhIM1gbcDa9GJwZA2b3hGgxBdjrkzLoky3dl1pk…" },
        { "type": "tool_use", "id": "toolu_01A09q90qw90lq917835lq9", "name": "get_weather", "input": { "city": "巴黎" } }
      ]
    },
    {
      "role": "user",
      "content": [
        { "type": "tool_result", "tool_use_id": "toolu_01A09q90qw90lq917835lq9", "content": "晴，18 摄氏度" }
      ]
    }
  ]
}
```
**代码 5.5.3.3 第二次请求：系统提示变了，思考块却原样传了回来**

消息列表本身没有任何问题，模型的回复原样放了回去，工具结果也接在了后面。出问题的是 `system`，它和第一次请求相比只差了一个字符，`10:00` 变成了 `10:01`。思考块的签名对应的是旧的系统提示，服务端一核对就发现前缀变了，这个请求得到的就是上面那条 400 报错。

第二篇讲缓存时，把当前时间写在系统提示开头是当作反面例子来讲的，后果是缓存永远不命中。同样的写法放到这里，后果是带工具调用的对话从第二次请求开始就走不下去。改法也是一样的：系统提示保持不变，当前时间这类会变的信息放到最新的那条用户消息里。

不受影响的做法也有不少。往消息列表末尾追加新消息没有问题，这是正常的对话过程。修改 `system`、`tools`、`messages` 之外的参数没有问题，比如 `max_tokens` 和 `effort`。增减或者移动 `cache_control` 标记也没有问题。

遇到这个报错时，把请求原样重发是没有用的。最简单的恢复办法是把历史里所有的思考块都去掉，每一轮的文字和工具调用留着，然后重试，模型会在没有之前那些思考的情况下继续。另一个办法是让服务端自动丢弃失效的块，这需要在请求里打开一个目前还在测试阶段的选项。两种办法都只适合应急，长期的做法是让历史保持只追加：系统提示和工具列表在一次会话里固定不变，要追加指令时用 5.2.1 节提到的对话中途的 `system` 消息，要压缩上下文时用服务端提供的压缩功能，或者干脆把整段对话总结成一条消息、另起一段新的对话。

这对 agent 的设计有直接的影响：历史消息只能往后追加，不能回头改写。第二篇讲缓存时得出过同样的结论，现在它从一条省钱的建议变成了一条硬性的要求。第四部分讲 transcript 时，我们把系统提示和工具的变化做成追加的记录，原因就在这里。

## 5.6 缓存要显式标记

第二篇讲过 prompt caching 的原理。OpenAI 的缓存是自动的，前缀够长就会尝试命中，调用方什么都不用做。Anthropic 的做法是让调用方自己标出缓存到哪里为止，这个标记叫缓存断点：

```json
{
  "model": "claude-opus-5-5",
  "max_tokens": 1024,
  "system": [
    {
      "type": "text",
      "text": "你是一个合同审查助手。以下是公司的合同审查规范全文：……",
      "cache_control": { "type": "ephemeral" }
    }
  ],
  "messages": [
    { "role": "user", "content": "这份合同的违约条款有什么问题？" }
  ]
}
```
**代码 5.6.1 在系统提示上标记缓存断点**

`cache_control` 挂在一个内容块上，意思是从请求的开头到这个块为止的内容可以缓存。这就是 `system` 要支持数组写法的原因，标记得有一个块可以挂。请求的内容按工具定义、系统提示、消息列表的顺序排列，断点前面的所有内容都算在前缀里。一个请求最多可以放四个断点，用来应付变化频率不同的几段内容。

缓存默认保留 5 分钟，每次命中都会重新计时。把标记写成 `{"type": "ephemeral", "ttl": "1h"}` 可以保留 1 小时，写入的价格也更高。

价格的结构和 OpenAI 不同。读缓存很便宜，大约是正常输入价格的一成，个别模型更低。写缓存则比正常输入贵，5 分钟的贵四分之一，1 小时的贵一倍。所以缓存并不总是划算的，一段内容写进缓存之后至少要被读到一次才能回本。

用量也因此分成了三项：

```json
"usage": {
  "input_tokens": 21,
  "cache_creation_input_tokens": 0,
  "cache_read_input_tokens": 4096,
  "output_tokens": 180
}
```
**代码 5.6.2 带缓存明细的用量**

`cache_creation_input_tokens` 是这次写入缓存的部分，`cache_read_input_tokens` 是从缓存读到的部分，`input_tokens` 是剩下那些按原价计费的部分。这里和 OpenAI 的口径不一样。OpenAI 的 `prompt_tokens` 是输入的总量，命中缓存的部分包含在里面；Anthropic 的 `input_tokens` 不包含缓存的部分，输入的总量要把三项加起来。上面的例子里输入一共是 4117 个 token，只看 `input_tokens` 会以为只有 21 个。把两家的用量换算成统一格式时，这是必须处理的一处。

有两点要补充。前缀太短时缓存不会生效，各模型的门槛从几百到几千 token 不等，达不到门槛时接口不会报错，只是 `cache_creation_input_tokens` 一直是 0。另外，这个接口现在也支持自动缓存，在请求体的顶层写一个 `cache_control`，服务端会自动把断点放在最后一个可缓存的块上，多轮对话用这种写法最省事。

## 5.7 流式事件

在请求里加上 `"stream": true`，响应变成一串 SSE 事件。事件是有名字的，这一点和上一篇的 Responses 相同：

```
event: message_start
data: {"type":"message_start","message":{"id":"msg_01XFDUDYJgAACzvnptvVoYEL","role":"assistant","content":[],"usage":{"input_tokens":28,"output_tokens":1}}}

event: content_block_start
data: {"type":"content_block_start","index":0,"content_block":{"type":"text","text":""}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"法国的首都"}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"是巴黎。"}}

event: content_block_stop
data: {"type":"content_block_stop","index":0}

event: message_delta
data: {"type":"message_delta","delta":{"stop_reason":"end_turn"},"usage":{"output_tokens":9}}

event: message_stop
data: {"type":"message_stop"}
```
**代码 5.7.1 流式响应的事件序列**

事件的结构和内容块是对应的，分成里外两层。外层是消息：`message_start` 表示一条消息开始，`message_delta` 带来结束原因和最终的用量，`message_stop` 表示整条消息结束。里层是内容块：每个块以 `content_block_start` 开始，中间是若干个 `content_block_delta`，最后以 `content_block_stop` 结束。每个内容块事件都带着 `index`，说明它属于第几个块。

增量的类型取决于块的类型。文字块的增量是 `text_delta`。思考块的增量是 `thinking_delta`，结束前还会有一个 `signature_delta` 把签名送过来。工具调用块的增量是 `input_json_delta`，里面是 `input` 这个 JSON 的一个片段，要把同一个块的所有片段拼起来再解析。非流式时 `input` 是现成的对象，流式时它又变回了需要拼接的字符串，和 Chat Completions 的做法一样。

客户端的处理方式和事件结构一一对应：收到 `content_block_start` 就新建一个块，收到增量就按 `index` 追加到对应的块上，收到 `content_block_stop` 就把这个块封好。全部收完之后，手里的东西和非流式响应的 `content` 数组一模一样。

还有三处细节。流的末尾没有 `[DONE]`，以 `message_stop` 事件为准。用量不需要额外打开开关，输入的 token 数在 `message_start` 里，输出的 token 数在 `message_delta` 里。流里还会不时出现 `ping` 事件，它只用来保持连接，直接忽略就行。

## 5.8 出错的时候

错误响应的格式是这样的：

```json
{
  "type": "error",
  "error": {
    "type": "authentication_error",
    "message": "invalid x-api-key"
  },
  "request_id": "req_011CSHoEeqs5C35K2UUqR7Fy"
}
```
**代码 5.8.1 出错时的响应体**

结构和 OpenAI 相近，错误的类别在 `error.type` 里，给人看的说明在 `error.message` 里。状态码的含义大体一致，401 是密钥不对，404 是地址或模型名不对，400 是请求有问题，429 是请求太频繁。Anthropic 多了一个 529，类别是 `overloaded_error`，表示服务暂时过载，这时等一会儿重试即可。`request_id` 是这次请求的编号，向厂商反馈问题时要带上它。

## 5.9 和 Chat Completions 的对照

| | Chat Completions | Messages |
|---|---|---|
| 地址 | `/v1/chat/completions` | `/v1/messages` |
| 鉴权 | `Authorization: Bearer` | `x-api-key`，另需 `anthropic-version` |
| 系统提示 | `messages` 里的 `system` 消息 | 顶层的 `system` 字段 |
| 输出上限 | `max_completion_tokens`，可选 | `max_tokens`，必填 |
| 消息内容 | 字符串，发图片时用数组 | 内容块数组，可简写成字符串 |
| 回答的位置 | `choices[0].message.content` | `content` 里的 `text` 块 |
| 结束原因 | `finish_reason` | `stop_reason` |
| 工具参数格式 | `parameters` | `input_schema` |
| 工具调用 | `tool_calls`，参数是字符串 | `tool_use` 块，参数是对象 |
| 工具结果 | `tool` 角色的消息 | `user` 消息里的 `tool_result` 块 |
| 思考强度 | `reasoning_effort` | `output_config.effort` |
| 思考内容 | 不返回 | `thinking` 块，带签名，要原样传回 |
| 缓存 | 自动 | 显式标记断点，也可自动 |
| 输入用量 | `prompt_tokens`，含缓存部分 | `input_tokens`，不含缓存部分 |
| 流式 | 匿名的 chunk，以 `[DONE]` 结束 | 有名字的事件，以 `message_stop` 结束 |

表里的大多数差别都是名字不同，写一层转换就能抹平。真正需要在设计上照顾的有三处：消息内容要用内容块来表示，才能装得下思考和穿插出现的工具调用；思考块要原样保存、原样传回；缓存断点要有地方可以标记。第 08 篇会看到，成熟的统一层在这三处上各有各的处理办法。

顺带一提，Messages 接口也在成为一种被兼容的格式。Claude Code 这类编程工具流行之后，不少厂商除了提供 OpenAI 兼容的接口，也提供了 Anthropic 兼容的接口，好让这些工具直接接入自己的模型。所以认识这套格式的用处不限于调用 Claude。

Claude 本身也不止官方这一个入口，它还可以通过 AWS、Google Cloud 这些云平台来调用。那时请求体基本相同，地址、鉴权和模型名的写法却不一样，第 07 篇会和各家的兼容接口放在一起讲。

## 小结

- Messages 接口的地址是 `/v1/messages`，密钥放在 `x-api-key`，还要带上 `anthropic-version`；`max_tokens` 必填，baseUrl 不带 `/v1`。
- 系统提示放在顶层的 `system` 字段，消息列表里是交替出现的 `user` 和 `assistant`。
- 消息内容是内容块数组，文字、图片、思考、工具调用、工具结果各是一种块。
- 工具调用是 `tool_use` 块，参数是现成的 JSON 对象；工具结果是 `user` 消息里的 `tool_result` 块。
- 结束原因看 `stop_reason`，被拒绝时状态码仍是 200，要先检查它再读内容。
- 思考用 `thinking` 和 `output_config.effort` 控制，思考块带着签名，必须原样传回。较新的模型还会做前缀检查，改动过前面的系统提示、工具或消息，思考块就会失效，所以历史只能追加。
- 缓存靠 `cache_control` 显式标记断点，写入比正常输入贵，读取便宜得多；`input_tokens` 不包含缓存的部分。
- 流式事件分消息和内容块两层，按 `index` 把增量拼回各自的块。
- 新版接口不再接受 `temperature` 这类抽样参数。

下一篇《06 Google Gemini generateContent》，我们看第三家厂商的接口：它连角色的名字都不一样，消息由 parts 组成，思考和工具调用又是另一套写法。

## 延伸阅读

- Anthropic 文档中的 [Messages API 参考](https://platform.claude.com/docs/en/api/messages/create)，字段的完整列表以它为准。
- Anthropic 文档中的 [Streaming](https://platform.claude.com/docs/en/build-with-claude/streaming) 与 [Tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview) 指南。
- Anthropic 文档中的 [Extended thinking](https://platform.claude.com/docs/en/build-with-claude/extended-thinking) 与 [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) 指南。
- Anthropic 文档中的 [API 版本说明](https://platform.claude.com/docs/en/api/versioning)，讲 `anthropic-version` 的含义和各版本的差异。
