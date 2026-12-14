# 03 OpenAI Chat Completions：事实上的行业标准

> 系列：AI 研究所 · 第二部分 各家模型 API 的异同

第一部分讲的是概念：模型是什么，token、上下文窗口、temperature、流式输出各自指什么。从这一篇开始进入第二部分，我们把这些概念落到真实的接口上，看看一次调用到底发出去了什么、收回来了什么。

第一站选 OpenAI 的 Chat Completions。选它的理由是用得最广，论设计它未必是最好的。弄懂了它，你就看得懂绝大多数国产模型和开源推理框架的接口；后面几篇讲其他厂商时，也都会拿它当参照。

## 3.1 它为什么成了标准

2023 年 3 月，OpenAI 随 gpt-3.5-turbo 一起发布了 Chat Completions 接口。在它之前，OpenAI 的接口叫 Completions，输入是一整段文字，模型接着往下写，要做对话得自己把"用户说""助手说"拼进这段文字里。Chat Completions 把这件事规范了下来：输入改成了一个消息列表，每条消息标明是谁说的。第二篇讲角色时用的那个消息列表，就出自这里。

ChatGPT 带火了整个行业，最早的一大批应用、SDK 和教程都是照着这个接口写的。后来的厂商想让开发者低成本地迁移过来，最省事的办法就是把自己的接口做成同一个样子，这就是到处都能看到的"OpenAI 兼容"。于是一家公司的私有接口，成了事实上的行业标准。

需要知道的是，OpenAI 自己已经推出了更新的 Responses 接口，并且建议新项目优先使用它，这是下一篇的内容。Chat Completions 仍在维护，只是新功能会先出现在 Responses 上，个别最新的模型在这个接口里已经用不了工具调用，3.5 节会说到。不过其他厂商兼容的都是它，所以它依然是最值得先学的一个。

## 3.2 发出第一个请求

Chat Completions 就是一个普通的 HTTP 接口。向一个固定的地址发一个 POST 请求，请求体是 JSON，响应也是 JSON。不依赖任何 SDK，用 curl 就能调通：

```bash
curl https://api.openai.com/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -d '{
    "model": "gpt-6-luna",
    "messages": [
      { "role": "system", "content": "你是一个地理老师，回答要简短。" },
      { "role": "user", "content": "法国的首都是哪里？" }
    ]
  }'
```
**代码 3.2.1 用 curl 发出第一个请求**

这个请求由三样东西组成。地址是 `https://api.openai.com/v1` 加上 `/chat/completions`，前半段通常叫 baseUrl，换一家兼容厂商时要改的就是它。密钥放在 `Authorization` 请求头里，前面带上 `Bearer` 和一个空格。请求体里只有两个字段是必填的：`model` 指定用哪个模型，`messages` 是消息列表。示例里的模型名只是举例，换成你账号下可用的任意一个都行。

第二篇说过模型本身没有状态，在这里能看得很清楚：请求里没有会话 ID 之类的东西，服务端不记得你上一次问了什么。想让模型接着上一轮往下聊，就得把之前的消息原样放回 `messages` 里再发一遍。

## 3.3 请求体里有什么

### 3.3.1 消息与角色

`messages` 是一个数组，每个元素是一条消息，至少有 `role` 和 `content` 两个字段。Chat Completions 里一共有五种角色。

`user` 是用户说的话，`assistant` 是模型之前的回答，这两种最好理解。`system` 是开发者写给模型的指令，用来设定身份、规则和输出格式，一般放在列表的最前面。`developer` 是后来新增的角色，作用和 `system` 相同。OpenAI 在推出推理模型时引入了它，意思是这段话来自开发者；对较新的模型，两种写法效果一样。但很多兼容厂商并不认识 `developer`，传过去会直接报错，所以除非确定对方支持，写 `system` 更稳妥。最后一种是 `tool`，用来把工具的执行结果交还给模型，3.5 节会看到它。

`content` 最简单的形态是一个字符串。要发图片时，它变成一个数组，里面是若干个内容块，每块用 `type` 说明自己是文字还是图片，这就是第二篇讲多模态时见过的那种结构。

### 3.3.2 生成参数

除了 `model` 和 `messages`，其余字段都是可选的。最常用的有下面这些，它们的含义第二篇都讲过，这里只列出在这个接口里叫什么：

| 字段 | 作用 |
|---|---|
| `temperature` | 抽样的随机程度，取值 0 到 2，默认 1 |
| `top_p` | 只在累计概率达到 p 的候选里抽样 |
| `max_completion_tokens` | 本次输出的 token 上限 |
| `reasoning_effort` | 推理模型的思考强度，见 3.3.3 节 |
| `stop` | 遇到指定的字符串就停止生成 |
| `stream` | 设为 `true` 时改用流式返回 |
| `tools` | 声明模型可以调用哪些工具 |

输出上限这个字段有一段历史。它原来叫 `max_tokens`，后来 OpenAI 把它改名为 `max_completion_tokens`，原因是推理模型的思考过程也要占用输出额度，新名字强调它限制的是全部生成内容，包含看不见的思考。OpenAI 的推理模型只接受新名字，而大多数兼容厂商仍然只认旧名字。同一个意思、两个字段名，这是写多厂商代码时最先会踩到的坑之一。

### 3.3.3 思考相关的参数

第二篇讲过，推理模型在回答之前会先思考，思考的深度可以调节。在 Chat Completions 里，调节它的字段叫 `reasoning_effort`，取值是一组档位，目前文档列出的有 `none`、`minimal`、`low`、`medium`、`high`、`xhigh`、`max` 七档，默认是 `medium`。档位越高，模型想得越久，答案通常更可靠，花的时间和输出 token 也更多。每个模型只支持其中的一部分，比如有的旗舰模型不允许设成 `none`，也就是不能关掉思考，传了不支持的档位会得到 400 错误。

用推理模型时，另外几个参数的行为也会跟着变。输出上限必须用上一节说的 `max_completion_tokens`，而且要留得足够宽裕。思考和回答共用这个额度，设得太小，额度可能在思考阶段就用完了，这时回答一个字都没有，`finish_reason` 是 `length`。抽样参数也可能受限，例如 OpenAI 的更新日志里写明 GPT-6 Astra 不支持自定义的 `temperature` 和 `top_p`。哪个模型支持哪些参数没有统一的规律，用之前要查这个模型自己的说明。

思考的内容本身在这个接口里是看不到的。OpenAI 的推理模型通过 Chat Completions 只返回最终回答，思考用了多少 token 要到响应的 `usage` 里去看，下一节会讲到。想拿到思考的摘要，需要改用下一篇要讲的 Responses 接口。那个接口还能把思考内容以加密的形式返回，你读不懂它，但可以在下一轮请求里原样传回去，让模型接着上一轮的思路往下想。Chat Completions 没有这个机制，每一轮的思考在回答结束后就丢掉了。

兼容厂商在这件事上各有各的做法。有的会把思考的原文放在消息的 `reasoning_content` 字段里一并返回，有的把这个字段叫作 `reasoning`，打开和关闭思考的参数名也互不相同。这是"OpenAI 兼容"里差异最大的一块，第 07 篇会集中整理。

## 3.4 响应长什么样

上面那个请求的响应大致如下：

```json
{
  "id": "chatcmpl-B9MHDbslfkBeAs8l4bebGdFOJ6PeG",
  "object": "chat.completion",
  "created": 1741570283,
  "model": "gpt-6-luna",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "法国的首都是巴黎。"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 31,
    "completion_tokens": 8,
    "total_tokens": 39
  }
}
```
**代码 3.4.1 非流式请求的响应**

模型的回答在 `choices[0].message.content` 里。`choices` 之所以是一个数组，是因为这个接口允许用参数 `n` 让模型对同一个问题一次生成多个候选答案。实际上很少有人这么用，较新的模型甚至会拒绝显式传入的 `n`。绝大多数时候数组里只有一个元素，取第一个就行。`message` 本身就是一条角色为 `assistant` 的消息，格式和请求里的消息一样，做多轮对话时可以把它原样追加到 `messages` 末尾。

`finish_reason` 说明模型为什么停下来。`stop` 表示正常说完，`length` 表示达到了输出上限、话被截断了，`tool_calls` 表示模型要调用工具，`content_filter` 表示内容被安全策略拦截。第二篇强调过，只看文本不看结束原因是很多 bug 的根源，这个字段就是要检查的那一个。

`usage` 是这次调用的实际用量。`prompt_tokens` 是输入，`completion_tokens` 是输出，计费就按这两个数来算。它下面还可能带着两个明细：`prompt_tokens_details.cached_tokens` 是输入里命中缓存的部分，`completion_tokens_details.reasoning_tokens` 是输出里用于思考的部分。在这个接口里，OpenAI 的推理模型不会把思考的原文返回给你，只在这里告诉你它用了多少 token。

响应里的 `model` 是实际为你服务的那个版本。请求里写的名字如果是一个别名，这里往往会更具体，比如多出一个日期后缀。

## 3.5 工具调用在协议里的样子

第二篇讲过工具调用是什么、为什么要有它，怎么设计和使用工具则是第三部分的主题。这里只看它在这个接口里以什么形式出现，认个脸熟。

要让模型能调用工具，先得在请求的 `tools` 字段里声明有哪些工具可用。下面这个请求声明了一个查天气的工具，然后问了一个需要用到它的问题：

```json
{
  "model": "gpt-6-luna",
  "messages": [
    { "role": "user", "content": "巴黎今天天气怎么样？" }
  ],
  "tools": [
    {
      "type": "function",
      "function": {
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
    }
  ]
}
```
**代码 3.5.1 带工具声明的请求**

`tools` 是一个数组，可以同时声明多个工具。每个工具的 `type` 目前都是 `function`，具体内容写在里面的 `function` 对象里：`name` 是工具的名字，`description` 用一句话说明它能做什么，`parameters` 用 JSON Schema 描述它需要哪些参数。模型看不到工具的代码，它判断要不要调用、该传什么参数，依据的只有这里的名字和描述，所以描述要写得让一个不了解背景的人也能看懂。

模型读了这些声明之后，如果判断需要调用，响应就会变成这样：

```json
{
  "choices": [
    {
      "message": {
        "role": "assistant",
        "content": null,
        "tool_calls": [
          {
            "id": "call_abc123",
            "type": "function",
            "function": {
              "name": "get_weather",
              "arguments": "{\"city\": \"巴黎\"}"
            }
          }
        ]
      },
      "finish_reason": "tool_calls"
    }
  ]
}
```
**代码 3.5.2 模型要求调用工具时的响应**

这段响应有三处值得注意。`content` 是空的，模型这一轮没有说话，只提出了调用请求。`finish_reason` 是 `tool_calls`，提醒你事情还没有结束。`arguments` 的值是一个装着 JSON 的字符串，接口没有直接给出 JSON 对象，拿到后要自己再解析一次，而且它有可能不是合法的 JSON。

模型并不会真的去执行工具，执行是调用方的事。你的代码按名字和参数把工具跑完，再把结果作为一条 `tool` 消息追加到消息列表里，重新请求一次。第二次的请求体是这样的：

```json
{
  "model": "gpt-6-luna",
  "messages": [
    { "role": "user", "content": "巴黎今天天气怎么样？" },
    {
      "role": "assistant",
      "content": null,
      "tool_calls": [
        {
          "id": "call_abc123",
          "type": "function",
          "function": {
            "name": "get_weather",
            "arguments": "{\"city\": \"巴黎\"}"
          }
        }
      ]
    },
    { "role": "tool", "tool_call_id": "call_abc123", "content": "晴，18 摄氏度" }
  ],
  "tools": [
    {
      "type": "function",
      "function": {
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
    }
  ]
}
```
**代码 3.5.3 带着工具结果的第二次请求**

和第一次请求相比，`messages` 里多了两条消息。前一条是模型刚才返回的那条 `assistant` 消息，连同里面的 `tool_calls` 原样放回去，少了它，模型就不知道自己提出过这次调用。后一条是角色为 `tool` 的消息，`content` 里是工具的执行结果，`tool_call_id` 要和模型给出的那个 `id` 对应，这样模型才知道这是哪一次调用的结果。`tools` 也要照样带上，因为接口不保存状态，每次请求都得重新声明。

模型看到工具结果后，这一次的响应就回到了 3.4 节的样子：`content` 里是给用户的回答，比如"巴黎今天晴，气温 18 摄氏度"，`finish_reason` 是 `stop`。如果它认为还需要别的信息，也可能再提出一次工具调用，那就把上面的过程再走一轮。

有一个限制要提前知道。OpenAI 的文档写明，GPT-6 Astra 和 GPT-6.1 Sol 这两个模型的工具调用只能走 Responses 接口，在 Chat Completions 里不支持。官方给出的 Chat Completions 工具调用示例，用的也是关闭了思考的模型。上面这套格式本身没有变，兼容厂商用的也都是它，但在 OpenAI 自己的平台上，想让最新的旗舰模型调用工具，就得换到下一篇的接口。

## 3.6 流式响应

在请求里加上 `"stream": true`，响应就从一个完整的 JSON 变成一串 SSE 事件。第二篇已经讲过 SSE 的格式，这里看每个事件里装的是什么：

```
data: {"object":"chat.completion.chunk","choices":[{"index":0,"delta":{"role":"assistant","content":""},"finish_reason":null}]}

data: {"object":"chat.completion.chunk","choices":[{"index":0,"delta":{"content":"法国的首都"},"finish_reason":null}]}

data: {"object":"chat.completion.chunk","choices":[{"index":0,"delta":{"content":"是巴黎。"},"finish_reason":null}]}

data: {"object":"chat.completion.chunk","choices":[{"index":0,"delta":{},"finish_reason":"stop"}]}

data: [DONE]
```
**代码 3.6.1 流式响应的事件序列**

每个事件叫一个 chunk，结构和非流式的响应很像，只是 `message` 换成了 `delta`，里面只有这一小段新增的内容。第一个 chunk 通常只带角色，中间的每个 chunk 带一小段文字，最后一个带内容的 chunk 里 `delta` 是空的，`finish_reason` 在这时才出现。整个流以一行 `data: [DONE]` 结束，它不是 JSON，解析时要单独处理。

客户端要做的事情是合并：把每个 chunk 里的 `delta.content` 按顺序接起来，就得到了完整的回答。这也是 SDK 替你做的主要工作。

流式响应里有两个细节容易出错。第一个是用量。默认情况下流式响应不返回 `usage`，需要在请求里加上 `"stream_options": {"include_usage": true}`。加了以后，`[DONE]` 之前会多出一个 chunk，它的 `choices` 是空数组，`usage` 里是整次请求的用量。如果代码想当然地去读 `choices[0]`，就会在这个 chunk 上出错。

第二个是工具调用。流式时工具调用的参数也是一段一段到达的，`arguments` 这个字符串会被切成很多片，分散在多个 chunk 里。每一片都带着一个 `index`，表示它属于第几个工具调用，客户端要按 `index` 分别拼接，等全部收完才能解析。在只收到一半的时候去解析，得到的一定是不完整的 JSON。

## 3.7 出错的时候

调用失败时，HTTP 状态码不再是 200，响应体里是一个 `error` 对象：

```json
{
  "error": {
    "message": "Incorrect API key provided: sk-xxxx.",
    "type": "invalid_request_error",
    "code": "invalid_api_key"
  }
}
```
**代码 3.7.1 出错时的响应体**

状态码大致能说明问题出在哪。401 是密钥不对，404 多半是模型名写错或者地址拼错，400 是请求体里有它不认识或不接受的内容，429 是请求太频繁或者余额不足，500 以上是服务端自己的问题。`message` 里的文字通常已经把原因说得很具体，所以排查时应该把它完整地显示出来，不要只打印一句"请求失败"。

## 小结

- Chat Completions 是一个普通的 HTTP 接口：地址是 baseUrl 加 `/chat/completions`，密钥放在 `Authorization` 头里，请求体必填 `model` 和 `messages`。
- 接口不保存状态，多轮对话靠每次重发完整的消息列表。角色有 `system`、`developer`、`user`、`assistant`、`tool` 五种，其中 `developer` 很多兼容厂商不支持。
- 回答在 `choices[0].message` 里，`finish_reason` 说明为什么停下，`usage` 给出实际用量。
- 推理模型用 `reasoning_effort` 调节思考强度，思考和回答共用输出上限。这个接口不返回思考的原文，只在 `usage` 里给出思考用掉的 token。
- 模型要调用工具时返回 `tool_calls`，参数是一个需要再解析的字符串；工具由调用方执行，结果用 `tool` 消息发回。OpenAI 个别最新的模型只在 Responses 接口里支持工具调用。
- 流式响应是一串 chunk，要把 `delta` 合并起来；用量要显式打开，工具调用的参数要按 `index` 拼接。

下一篇《04 OpenAI Responses API》，我们看 OpenAI 自己推出的新一代接口：它为什么不满足于消息列表，以及什么时候才需要从 Chat Completions 迁移过去。

## 延伸阅读

- OpenAI API Reference 中的 [Chat Completions](https://developers.openai.com/api/reference/resources/chat) 一节，字段的完整列表以它为准。
- OpenAI 文档中的 [Streaming](https://developers.openai.com/api/docs/guides/streaming-responses) 与 [Function calling](https://developers.openai.com/api/docs/guides/function-calling) 指南。
