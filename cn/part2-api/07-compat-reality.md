# 07 "OpenAI 兼容"的现实：兼容厂商与云平台的差异点

> 系列：AI 研究所 · 第二部分 各家模型 API 的异同

前面四篇讲的都是厂商自己的官方接口。实际写应用时，我们打交道的接口远不止这三家：DeepSeek、通义千问、Kimi、智谱这些国产模型，Ollama、vLLM 这些本地推理框架，都说自己兼容 OpenAI；同一个 Claude 或 Gemini，又可以经 AWS、Google Cloud 这些云平台来调用。

这一篇讲的就是这些"说是同一套接口"的地方实际差在哪。前半篇看 OpenAI 兼容接口，后半篇看云平台。它们的共同点是请求的主体确实相同，差别都藏在边角上，而出问题的恰恰是这些边角。

各家的接口变化很快，本文的细节以 2026 年 12 月各家的官方文档为准。具体的字段名以后可能会变，值得记住的是差别出在哪几类地方。

## 7.1 "兼容"到底兼容了什么

说一个接口兼容 OpenAI，指的是它实现了第 03 篇讲的 Chat Completions：地址以 `/chat/completions` 结尾，请求体里有 `model` 和 `messages`，响应里有 `choices` 和 `usage`。把 OpenAI SDK 的 baseUrl 和密钥换掉，最基本的一问一答就能跑通。

问题出在基本用法之外。OpenAI 的接口这几年加了很多东西，推理参数、`developer` 角色、严格模式、流式用量等等，兼容厂商跟进的程度各不相同。同时每家又有 OpenAI 没有的能力，比如把思考的原文返回给你，只能自己另加字段。

遇到一个它不认识的参数时，服务端的反应有三种。有的直接返回 400，这种最好处理，一试就知道。有的悄悄忽略，请求成功了，参数却没有生效，你以为关掉了思考，其实它还在想。还有的接受了参数，行为却和 OpenAI 不一样。后两种不报错，所以更难发现。

## 7.2 接入信息

先看最基本的地址和模型名：

| 厂商 | OpenAI 兼容的 baseUrl | 文档示例里的模型名 |
|---|---|---|
| DeepSeek | `https://api.deepseek.com` | `deepseek-v4-pro`、`deepseek-flash` |
| 通义千问 | `https://{工作空间}.cn-beijing.maas.aliyuncs.com/compatible-mode/v1` | `qwen4-max` |
| Kimi | `https://api.moonshot.cn/v1` | `kimi-k3.1-pro` |
| 智谱 GLM | `https://open.bigmodel.cn/api/paas/v4/` | `glm-5.4` |
| Ollama | `http://localhost:11434/v1/` | `qwen3:8b` 这样的本地标签 |
| vLLM | `http://localhost:8000/v1` | 启动服务时加载的模型名 |
| Gemini | `https://generativelanguage.googleapis.com/v1beta/openai/` | `gemini-3.8-flash` |

光是地址就有几处要留意。智谱的路径是 `/api/paas/v4/`，没有 `/v1`，照着别家的习惯在后面补一个 `/v1` 就错了。通义千问的地址现在带着工作空间的编号，而且分地域，北京和新加坡是两个地址，密钥也和地域绑定，拿错地域的密钥会得到 401。旧的 `dashscope.aliyuncs.com` 域名目前仍然能用。

本地框架不校验密钥，但 OpenAI 的 SDK 要求必须填一个，随便写一个占位的字符串就行。

## 7.3 思考：差异最大的一块

第 03 篇说过，OpenAI 的 Chat Completions 不返回思考内容。兼容厂商大多愿意把思考的原文给你，这是它们比 OpenAI 多出来的能力，也因此成了差异最集中的地方。

### 7.3.1 返回的字段

四家国产厂商在这一点上是一致的，思考的内容放在消息的 `reasoning_content` 字段里，和 `content` 并列：

```json
{
  "choices": [
    {
      "message": {
        "role": "assistant",
        "reasoning_content": "比较两个小数：整数部分相同，再比较小数部分 0.11 和 0.8……",
        "content": "9.8 更大。"
      },
      "finish_reason": "stop"
    }
  ]
}
```
**代码 7.3.1.1 带 reasoning_content 的响应**

流式时它出现在 `delta.reasoning_content` 里，先于 `delta.content` 到达，客户端要把两种增量分别拼接。

本地框架这边名字不统一。vLLM 原来也叫 `reasoning_content`，后来改名为 `reasoning`，文档里专门写了迁移说明。所以读取的代码最好两个名字都认，先找 `reasoning_content`，没有再找 `reasoning`。

还有一种更老的做法，思考的内容直接混在 `content` 里，用 `<think>` 和 `</think>` 标签包起来。模型本身输出的就是这个样子，服务端如果没有做拆分，你拿到的就是带标签的原文。vLLM 要在启动时指定 `--reasoning-parser` 才会把思考拆出来放进单独的字段，智谱的个别视觉模型也是这样返回的。碰到 `content` 以 `<think>` 开头的情况，就要自己切一刀。

### 7.3.2 开关和强度

怎么打开、关闭思考，怎么调节强度，各家的参数没有两家是完全相同的：

| 厂商 | 参数 | 说明 |
|---|---|---|
| DeepSeek | `thinking: {"type": "enabled"}` 加 `reasoning_effort` | 默认开启；强度可取 `none`、`low`、`high`、`max` |
| 通义千问 | `enable_thinking: true` | 另有 `thinking_budget` 限制思考的 token 数 |
| Kimi | `reasoning_effort` | K3 系列始终思考，可取 `low`、`high`、`max` |
| 智谱 GLM | `thinking: {"type": "enabled"}` 加 `reasoning_effort` | 较新的模型不能关闭，传 `disabled` 会报错 |
| Ollama | `reasoning_effort` | 传 `none` 表示关闭 |
| vLLM | `chat_template_kwargs: {"enable_thinking": false}` | 也接受 `reasoning_effort`，`none` 会被换算成关闭 |

以 DeepSeek 为例，请求是这样的：

```json
{
  "model": "deepseek-v4-pro",
  "messages": [
    { "role": "user", "content": "9.11 和 9.8 哪个大？" }
  ],
  "thinking": { "type": "enabled" },
  "reasoning_effort": "high"
}
```
**代码 7.3.2.1 DeepSeek 开启思考的请求**

这里有一个容易让人糊涂的地方。各家的文档常说这类参数要"通过 `extra_body` 传入"。`extra_body` 是 OpenAI 的 Python SDK 里的一个参数，用来往请求体里塞 SDK 不认识的字段。在实际发出去的 JSON 里并没有 `extra_body` 这一层，那些字段就在请求体的顶层，和 `model` 并列，上面的例子就是最终发出去的样子。自己用 HTTP 发请求时，直接写在顶层就行。

表里还能看出一个趋势，`reasoning_effort` 这个名字正在被越来越多的厂商采用，但可选的档位各不相同。DeepSeek 和 Kimi 都没有 `medium`，把 OpenAI 那边的 `medium` 原样传过来未必可行。

### 7.3.3 多轮对话里要不要传回去

思考的内容拿到了，下一轮请求要不要把它放回消息列表，各家的规定也不一样，而且同一家在不同情况下还不一样。

DeepSeek 的规则分两种情况。没有工具调用时不用传回去，传了也会被忽略。有工具调用时必须完整地传回去，文档写明否则返回 400。Kimi 的文档要求把响应里的整条 `assistant` 消息原样追加到消息列表，包括 `reasoning_content` 和 `tool_calls`。智谱在保留历史思考的模式下，要求把历史的 `reasoning_content` 完整、不加修改、按原来的顺序传回。

所以在工具调用的循环里，第二次请求的 `assistant` 消息要多带一个字段：

```json
{
  "model": "deepseek-v4-pro",
  "messages": [
    { "role": "user", "content": "巴黎今天天气怎么样？" },
    {
      "role": "assistant",
      "reasoning_content": "用户想知道巴黎的天气，需要调用 get_weather……",
      "content": "",
      "tool_calls": [
        {
          "id": "call_abc123",
          "type": "function",
          "function": { "name": "get_weather", "arguments": "{\"city\": \"巴黎\"}" }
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
          "properties": { "city": { "type": "string" } },
          "required": ["city"]
        }
      }
    }
  ]
}
```
**代码 7.3.3.1 工具调用循环里带着 reasoning_content 的第二次请求**

和前几篇对照，这又是同一件事的另一种写法。OpenAI 用加密的 `encrypted_content`，Anthropic 用带签名的 `thinking` 块，Gemini 用 `thoughtSignature`，这些兼容厂商用的是明文的 `reasoning_content`。形式不同，要求相同：模型这一轮的思考，要在工具调用的循环里原样带回去。这里最稳妥的做法也和前几篇一样，把模型返回的整条消息原样存下来、原样放回，不要只挑出 `content` 和 `tool_calls`。

## 7.4 参数上的出入

### 7.4.1 输出上限的名字

第 03 篇讲过 `max_tokens` 改名为 `max_completion_tokens` 的那段历史，兼容厂商在这里分成了两派。DeepSeek、通义千问、智谱和 Ollama 的文档里列的都是旧名字 `max_tokens`。Kimi 则跟着 OpenAI 换了，把 `max_tokens` 标成了已弃用，要用 `max_completion_tokens`。统一层里只能按厂商来决定发哪一个名字。

### 7.4.2 抽样参数

抽样参数在这些厂商那里大多还能用，但取值范围各有各的规定。OpenAI 的 `temperature` 是 0 到 2。智谱的范围是 0 到 1。通义千问的文档写的是大于等于 0、小于 2，并且不建议取 0。带着 OpenAI 那边的习惯传一个 1.5 给智谱，就超出了范围。

思考模式下它们往往不起作用。DeepSeek 的文档写明 `temperature` 在思考模式下没有效果，请求不会报错，只是不生效。`frequency_penalty` 和 `presence_penalty` 在 DeepSeek 上已经不再支持，传了同样不生效。这就是 7.1 节说的悄悄忽略。

### 7.4.3 角色

第 03 篇提到的 `developer` 角色，这几家的文档列出的角色都只有 `system`、`user`、`assistant`、`tool` 四种，没有一家提到 `developer`。给兼容厂商发请求时，系统提示用 `system` 是唯一稳妥的写法。

消息的排列也可能有额外的限制。通义千问的兼容文档里写着只有第一条消息可以是 `system`，Kimi 要求 `content` 不能为空。OpenAI 允许的写法，换一家不一定被接受。

### 7.4.4 结构化输出

`response_format` 的支持程度参差不齐。Kimi 支持 `json_schema`，可以用 JSON Schema 约束输出的结构。DeepSeek 和智谱的文档里只列了 `text` 和 `json_object` 两种，也就是只能保证输出是合法的 JSON，结构对不对还要自己校验。

## 7.5 工具调用

基本的工具调用各家都支持，格式也都和第 03 篇一致。差别在几个控制参数上。

`tool_choice` 用来指定模型必须调用工具或者调用哪一个工具，它的支持情况最乱。智谱的文档写明只支持 `auto`。Ollama 的兼容接口不支持这个字段。DeepSeek 支持 `required` 和指定函数名的写法，但在思考模式下用这两种会返回 400。Kimi 的 `required` 只有部分模型支持。所以写多厂商代码时，不要依赖 `tool_choice` 来强制调用工具，默认的 `auto` 是唯一到处都能用的值。想让模型一定调用某个工具，只能在提示词里说清楚。

`parallel_tool_calls` 控制模型能不能在一次回复里提出多次工具调用。通义千问默认开启，vLLM 支持这个字段，其余几家的文档没有提到。不管对方支不支持这个参数，你的代码都应该能处理一次回复里有多个 `tool_calls` 的情况。

严格模式的 `strict` 也只有少数支持。DeepSeek 把它放在测试功能里，要把 baseUrl 换成 `https://api.deepseek.com/beta` 才能用。vLLM 支持。

本地框架还有一层特殊的限制。vLLM 的工具调用要在启动服务时打开，要加上 `--enable-auto-tool-choice`，并用 `--tool-call-parser` 指定一个和模型匹配的解析器。模型输出的工具调用本来只是一段有特定格式的文字，要靠这个解析器把它转成结构化的 `tool_calls`，这其实就是第二篇讲的那套提示词约定，只是由推理框架替你做了。没有打开就发来带工具的请求，或者解析器和模型对不上，轻则得到 400，重则模型把工具调用当成普通文字写在 `content` 里。后一种情况没有任何报错，只能靠检查输出来发现。

## 7.6 流式与用量

### 7.6.1 流式用量

第 03 篇讲过，流式响应默认不带用量，要加 `"stream_options": {"include_usage": true}`，之后会多出一个 `choices` 为空数组的 chunk 来携带用量。

通义千问和 Kimi 的行为与此一致。DeepSeek 也支持这个选项，但文档写明不会单独发一个只有用量的 chunk，用量跟在最后一个正常的 chunk 上。智谱用的是自己的参数名 `chunk_include_usage`，默认情况下用量出现在最后一个 chunk 里。

这对解析的代码有两点要求。读用量时不能假设它一定在某个特定的 chunk 里，每个 chunk 都看一眼 `usage` 字段，有值就记下来。读 `choices[0]` 之前要先确认数组不为空。

Kimi 的文档还提醒了一点，如果流中途断了，可能收不到带用量的那个 chunk。流式场景下的用量统计都有这个问题，要有拿不到用量的准备。

### 7.6.2 用量字段和结束原因

缓存命中的 token 数，多数厂商沿用 OpenAI 的 `prompt_tokens_details.cached_tokens`。DeepSeek 另外提供了自己的 `prompt_cache_hit_tokens` 和 `prompt_cache_miss_tokens`。

`finish_reason` 也可能多出 OpenAI 没有的取值。智谱的文档里就有 `sensitive`、`network_error`、`model_context_window_exceeded` 这几个。处理的原则和第 06 篇一样，把不认识的值都当作没有正常完成，并记进日志。

### 7.6.3 不支持流式的接口

有些简陋的兼容服务，常见于公司内部自己搭的转发层，根本不支持流式。你发了 `"stream": true`，它照样等模型生成完，返回一整段 JSON。

SDK 遇到这种情况往往表现得很奇怪。它按 SSE 的格式去解析，找不到任何 `data:` 行，于是得到一个空的流，不报错，也没有任何输出。从外面看就像是模型什么都没说。

识别的办法是看响应头里的 `Content-Type`。流式响应的类型是 `text/event-stream`，如果请求了流式，拿到的却是 `application/json`，就可以断定对方没有按流式返回。这时有两种处理方式：把响应体当作非流式的响应来解析，照常返回结果；或者直接报一个说得清楚的错误，告诉使用者这个服务不支持流式。无论选哪种，都比默默地返回空内容要好。

反过来的情况也有。通义千问的部分思考模型只支持流式调用，用非流式请求会报错。所以"流式"和"非流式"都不能假设对方一定支持。

## 7.7 本地推理框架的两个坑

Ollama 和 vLLM 除了前面提到的差别，还有两个和接口字段无关的坑。

第一个是上下文长度。Ollama 给模型设的默认上下文长度由显存大小决定，显存不到 24GB 的机器上只有 4K 个 token，远小于模型本身支持的长度。Ollama 的文档写明，OpenAI 兼容接口没有办法设置这个值，只能通过环境变量 `OLLAMA_CONTEXT_LENGTH` 或者在 Modelfile 里改。第二篇说过，agent 的上下文里光是工具定义就可能有几千个 token。用默认设置跑 agent，对话稍微长一点，前面的内容就装不下了，模型表现出来的是忘了系统提示或者不会调用工具，看上去像是模型能力不行，实际原因是上下文被截短了。

第二个是模型名。本地框架的 `model` 字段必须和服务端加载的名字完全一致。Ollama 用的是 `qwen3:8b` 这样带标签的名字，vLLM 用的是启动时指定的名字，写错了会得到 404。最可靠的办法是先请求一次 `/v1/models`，看看服务端到底有哪些模型。

## 7.8 保守的兼容策略

差别这么多，写统一层时该怎么办？给每家厂商都做一套完整的适配当然最好，但总会遇到没见过的服务，比如用户自己填了一个 baseUrl。对这类不了解的服务，稳妥的办法是只用所有兼容接口都认的那个最小子集：

| 项目 | 保守的做法 |
|---|---|
| 系统提示 | 用 `system` 角色，不用 `developer` |
| 输出上限 | 发 `max_tokens` |
| 抽样参数 | 不传，用服务端的默认值 |
| `tool_choice` | 不传，等于 `auto` |
| `strict`、`store`、`parallel_tool_calls`、`n` | 不传 |
| 流式用量 | 可以请求，但每个 chunk 都检查 `usage`，并做好拿不到的准备 |
| 读取思考 | `reasoning_content` 和 `reasoning` 都认 |
| 传回思考 | 模型返回的 `assistant` 消息整条原样放回 |
| 结束原因 | 不认识的值按没有正常完成处理 |
| 是否流式 | 检查 `Content-Type`，不是 `text/event-stream` 就按非流式处理 |

表里的各项背后是同一个原则：发请求的时候尽量少说，只发确定对方认识的字段；读响应的时候尽量宽容，字段换了名字、多了取值都不至于出错。

对已知的厂商，再在这个基础上逐项打开它支持的能力。做法是给每个厂商准备一份能力配置，记录它用哪个字段名、支持哪些参数、思考怎么开关，请求发出之前按这份配置来调整请求体。第 08 篇介绍的 pi-ai 就是这样做的，它为每个兼容厂商都准备了这样一份配置。

## 7.9 同一个模型，不同的渠道

到这里讲的都是不同的模型用同一套接口。还有一种反过来的情况，同一个模型经不同的渠道调用。企业用户常常通过自己已经在用的云平台来调用模型，并不直接找模型厂商。Claude 可以走 AWS 和 Google Cloud，Gemini 可以走 Google Cloud，OpenAI 的模型可以走微软的 Azure。

这时请求的主体和厂商的官方接口基本相同，变的是外面那一圈。

### 7.9.1 AWS 上的 Claude

AWS 上调用 Claude 的方式现在有好几种，差别大小不一：

| 方式 | 运营方 | 和官方 Messages 接口的差别 |
|---|---|---|
| Bedrock 的 InvokeModel | AWS | 模型名在地址里，版本号在请求体里，流式用 AWS 自己的格式 |
| Bedrock 的 Converse | AWS | 完全是另一套字段 |
| Bedrock 的新端点 | AWS | 请求体相同，模型名带前缀，鉴权用 AWS 的签名 |
| Claude Platform on AWS | Anthropic | 请求体和模型名都相同，只有地址和鉴权不同 |

后两种方式要简单得多。Bedrock 后来新增了一个直接采用 Messages 格式的端点，地址以 `/anthropic/v1/messages` 结尾，模型名回到了请求体里，版本号回到了请求头里，流式也是标准的 SSE，只有模型名的 `anthropic.` 前缀和 SigV4 签名还留着。Claude Platform on AWS 则由 Anthropic 自己运营，接口和官方保持同步，模型名也不带前缀。

走云平台还有一个接口格式之外的差别，功能不全。Anthropic 的文档列出了 Bedrock 上不能用的功能，包括由服务端执行的工具、文件上传接口、批量接口等等，第五篇讲的自动缓存在 InvokeModel 上也不支持，要用显式的缓存断点。较老的模型在 Bedrock 上还不接受新的接口版本号。

前两种方式和官方接口的差别大一些，下面分开来看。

#### 7.9.1.1 InvokeModel

InvokeModel 是用得最久的一种。它的地址是这样的：

```
https://bedrock-runtime.us-east-1.amazonaws.com/model/global.anthropic.claude-opus-5-5/invoke
```
**代码 7.9.1.1.1 Bedrock InvokeModel 的地址**

请求体是：

```json
{
  "anthropic_version": "bedrock-2023-05-31",
  "max_tokens": 1024,
  "system": "你是一个地理老师，回答要简短。",
  "messages": [
    { "role": "user", "content": "法国的首都是哪里？" }
  ]
}
```
**代码 7.9.1.1.2 Bedrock InvokeModel 的请求体**

和第 05 篇的请求对照，`system`、`messages`、`max_tokens` 都没有变，变的有四处。模型名从请求体里拿了出去，写在地址里，而且带着前缀，`anthropic.` 表示厂商，再前面的 `global.` 或 `us.` 表示在哪个范围的地域里调度。版本号从请求头搬到了请求体，字段叫 `anthropic_version`，取值也是 Bedrock 专用的。鉴权换成了 AWS 的 SigV4 签名，要用 AWS 的访问密钥对整个请求做签名，没有 `x-api-key`。流式要换成另一个地址，路径以 `/invoke-with-response-stream` 结尾，返回的也不再是 SSE，是 AWS 自己的二进制事件流，每个事件里包着一段数据，要用 AWS 的 SDK 或者自己按格式解码。

这种二进制事件流的格式值得多说几句，自己用 HTTP 直接调用 Bedrock 时绕不开它。响应头里的类型是 `application/vnd.amazon.eventstream`，响应体是一条接一条的二进制消息，每条消息的结构如下，其中的整数都是大端序：

```
总长度(4 字节) | 头部长度(4 字节) | 前导校验(4 字节) | 头部(变长) | 载荷(变长) | 消息校验(4 字节)
```
**代码 7.9.1.1.3 AWS 事件流里一条消息的结构**

总长度是整条消息的字节数，把它自己和末尾的校验都算在内。两个校验用的都是 CRC32，前导校验覆盖开头的 8 个字节，消息校验覆盖它之前的全部内容。载荷的长度没有单独的字段，要用总长度减去头部长度再减 16 算出来。SSE 靠空行来分隔事件，这里靠的是开头的长度：先读 4 个字节得到总长度，再按这个长度切出一条完整的消息。

头部是若干个键值对，一个接一个排在一起。每个头部是这样排列的：

```
名字长度(1 字节) | 名字(UTF-8) | 值类型(1 字节) | 值长度(2 字节) | 值
```
**代码 7.9.1.1.4 一个头部的结构**

值类型是一个数字，说明后面的值是什么类型：0 和 1 表示布尔值的真和假，2 到 5 是不同长度的整数，6 是字节数组，7 是字符串，8 是时间戳，9 是 UUID。值长度这一段只有字节数组和字符串才有，其余类型的长度是固定的，值类型后面直接跟着值。Bedrock 用到的头部基本都是字符串，所以实际解析时遇到的几乎都是类型 7。

常见的头部有这几个：

| 头部名 | 典型的值 | 含义 |
|---|---|---|
| `:message-type` | `event` 或 `exception` | 这条消息是正常的事件还是错误 |
| `:event-type` | `chunk` | 事件的种类，Bedrock 的正常事件都是 `chunk` |
| `:content-type` | `application/json` | 载荷的格式 |
| `:exception-type` | `throttlingException` 等 | 错误的种类，只在出错时出现 |

出错时 `:message-type` 的值是 `exception`，具体是哪种错误看 `:exception-type`，比如 `throttlingException` 表示被限流，`modelStreamErrorException` 表示模型在生成过程中出了错。这时 HTTP 状态码已经是 200 了，错误只出现在流里面，所以解析时每条消息都要先看 `:message-type`，不能默认它一定是正常的事件。

`chunk` 事件的载荷是一小段 JSON，里面只有一个 `bytes` 字段，值是一段 base64：

```json
{ "bytes": "eyJ0eXBlIjoiY29udGVudF9ibG9ja19kZWx0YSIsImluZGV4IjowLCJkZWx0YSI6eyJ0eXBlIjoidGV4dF9kZWx0YSIsInRleHQiOiLms5Xlm70ifX0=" }
```
**代码 7.9.1.1.5 chunk 事件的载荷**

把它做 base64 解码，得到的才是 Claude 的流式事件，也就是第五篇里 SSE 的 `data:` 后面那段 JSON，带着 `type` 字段，取值是 `content_block_delta`、`message_delta` 这些。

所以完整的解码过程是下面几步：

1. 读 4 个字节得到总长度，按长度取出一条消息，校验两个 CRC32。
2. 解析头部，根据 `:message-type` 判断是事件还是错误。
3. 把载荷按 JSON 解析，取出 `bytes`，做 base64 解码。
4. 把解码的结果再按 JSON 解析，得到 Claude 的流式事件，之后的处理和第五篇完全一样。

换句话说，它是在 Claude 原本的流式事件外面套了两层壳，外层是带长度和校验的二进制消息，内层是 base64。AWS 的 SDK 会替你把前三步做掉，只有不用 SDK 的时候才需要自己写这段解析。

#### 7.9.1.2 Converse

Converse 是 AWS 给平台上所有模型做的统一接口，目的是让同一份代码能调用不同厂商的模型。它的字段完全是另一套：

```json
{
  "system": [{ "text": "你是一个地理老师，回答要简短。" }],
  "messages": [
    { "role": "user", "content": [{ "text": "法国的首都是哪里？" }] }
  ],
  "inferenceConfig": { "maxTokens": 1024 }
}
```
**代码 7.9.1.2.1 Bedrock Converse 的请求体**

响应里回答在 `output.message.content` 里，结束原因叫 `stopReason`，用量字段是驼峰写法的 `inputTokens` 和 `outputTokens`。它做的事情和我们下一篇要写的统一层是同一件，只是由云平台来做。

### 7.9.2 Google Cloud 上的 Claude

Google Cloud 上的做法和 Bedrock 的 InvokeModel 很像：

```bash
curl https://aiplatform.googleapis.com/v1/projects/MY_PROJECT_ID/locations/global/publishers/anthropic/models/claude-opus-5-5:rawPredict \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  -H "Content-Type: application/json" \
  -d '{
    "anthropic_version": "vertex-2023-10-16",
    "max_tokens": 1024,
    "messages": [
      { "role": "user", "content": "法国的首都是哪里？" }
    ]
  }'
```
**代码 7.9.2.1 在 Google Cloud 上调用 Claude**

模型名同样在地址里，地址里还多了项目编号和地域。版本号同样在请求体里，取值是这个平台专用的 `vertex-2023-10-16`，也可以写新的接口版本号。操作的名字是 `:rawPredict`，流式换成 `:streamRawPredict`，这种冒号加操作名的写法在第 06 篇见过，是 Google 接口的习惯。鉴权用的是 Google Cloud 的访问令牌，放在 `Authorization: Bearer` 里，它有有效期，过期要重新获取，和一个长期有效的 API 密钥是两回事。

模型名的写法也有出入。较新的模型直接用官方的名字，较老的模型要把日期前面的连字符换成 `@`，比如 `claude-haiku-4-5@20251001`。

### 7.9.3 Google Cloud 上的 Gemini

Gemini 自己也有两个入口。第 06 篇讲的是面向开发者的那个，地址在 `generativelanguage.googleapis.com`。企业用的是 Google Cloud 上的另一个入口：

```
https://aiplatform.googleapis.com/v1/projects/MY_PROJECT_ID/locations/global/publishers/google/models/gemini-3.8-flash:generateContent
```
**代码 7.9.3.1 Google Cloud 上 Gemini 的地址**

请求体的结构和第 06 篇相同，还是 `contents`、`parts`、`systemInstruction` 和 `generationConfig`。变化在外面：地址里多了项目和地域，版本从 `v1beta` 变成了 `v1`，鉴权默认用 Google Cloud 的身份凭证，不用 API 密钥。引用服务端资源时名字也变长了，比如缓存对象的名字要带上项目和地域，写成 `projects/.../locations/.../cachedContents/...`。两个入口支持的地域和功能也不完全一样。

### 7.9.4 Azure 上的 OpenAI 模型

Azure 现在提供了一个和 OpenAI 官方很接近的地址：

```bash
curl https://YOUR-RESOURCE-NAME.openai.azure.com/openai/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "api-key: $AZURE_OPENAI_API_KEY" \
  -d '{
    "model": "my-deployment",
    "messages": [
      { "role": "user", "content": "法国的首都是哪里？" }
    ]
  }'
```
**代码 7.9.4.1 在 Azure 上调用 OpenAI 的模型**

差别有三处。域名是你自己创建的资源的名字。密钥放在 `api-key` 请求头里，没有 `Bearer` 前缀。`model` 字段填的是部署名，这是 Azure 特有的概念：在 Azure 上要先把某个模型部署一次，并给这次部署起个名字，调用时填的是这个名字，它可以和模型名完全不同。把 OpenAI 那边的模型名直接填过来，多半会得到 404。

网上还能看到大量旧的写法，地址是 `/openai/deployments/{部署名}/chat/completions?api-version=...`，部署名在路径里，后面还要带一个版本参数。新的地址已经不需要这个参数了。

响应里也会多出东西。Azure 默认带着内容过滤，输入被拦截时返回 400，错误码是 `content_filter`。流式过程中出了错，HTTP 状态码可能仍然是 200，错误信息在流里的事件中，这一点要在解析流的代码里处理。

第 04 篇讲的加密思考内容在 Azure 的 Responses 接口上同样存在，用法也一样。有一点要注意，这段密文是服务端用自己的密钥加密的。Azure 和 OpenAI 官方是两套独立运行的服务，从一边拿到的密文不能指望另一边解得开。文档没有明确写这一点，这是从机制上做的判断，稳妥的做法是把加密的思考内容只传回给产生它的那个端点，中途切换了端点或者账号，就把历史里的这些条目去掉再发。

### 7.9.5 规律

四种情况看下来，规律是一致的。请求体的主体基本不变，变的是四样东西：地址怎么拼，鉴权用什么，模型名怎么写，流式用什么格式传输。此外还要留意功能上的滞后，新功能和新模型在云平台上往往晚一些，有的一直不支持。

这对统一层的设计是个好消息。只要把构造请求体和发送请求分成两步，同一个模型的不同渠道就可以共用构造请求体的代码，只在发送这一步各自处理地址、鉴权和传输格式。

## 7.10 Anthropic 兼容接口

第五篇末尾提到，Messages 接口也成了一种被兼容的格式。DeepSeek 的地址是 `https://api.deepseek.com/anthropic`，Kimi 的是 `https://api.moonshot.cn/anthropic`，Ollama 和 vLLM 也都实现了 `/v1/messages`。

它同样存在兼容到什么程度的问题。DeepSeek 的文档列出了它的兼容接口不支持或者会忽略的字段，缓存标记 `cache_control` 会被忽略，旧写法里的 `budget_tokens` 会被忽略，思考模式下 `temperature` 固定为 1.0。Ollama 的文档写明不支持提示词缓存，也不支持 `tool_choice`。这些接口主要是为了让 Claude Code 这类工具能接上自己的模型，基本的对话和工具调用没有问题，第五篇讲的那些细节，比如缓存断点和思考签名，就不能想当然地认为都有。

顺带提醒一句，这些地址都不带 `/v1`，和 Anthropic 官方的 baseUrl 写法一致，第五篇讲过的那个坑在这里同样适用。

## 小结

- "OpenAI 兼容"保证的是基本的一问一答能跑通，差别都在边角上；服务端遇到不认识的参数，可能报错，也可能悄悄忽略。
- 思考是差异最大的一块：返回字段多数叫 `reasoning_content`，也有叫 `reasoning` 的；开关参数各家不同；工具调用的循环里通常要把它原样传回。
- 输出上限的字段名、抽样参数的取值范围、`developer` 角色、`tool_choice`、`strict`、流式用量的位置，各家都可能不一样。
- 本地框架要注意默认的上下文长度和启动参数，问题常常出在配置上，看起来却像是模型能力不行。
- 对不了解的服务用保守策略：发请求时只用最小的子集，读响应时尽量宽容；对已知的厂商再逐项打开能力。
- 同一个模型经云平台调用时，请求体基本不变，变的是地址、鉴权、模型名和流式的传输格式，功能也可能不全。
- 加密或签名过的思考数据只传回给产生它的那个端点。

下一篇《08 大模型 API 的车同轨 书同文》，我们看社区已经给出的统一方案：一类是内置适配器的 SDK，一类是网关。再看把各家接口统一起来要付出什么代价，哪些数据在统一的格式里难以完整保留。

## 延伸阅读

- [DeepSeek API 文档](https://api-docs.deepseek.com/)，其中的思考模式、工具调用和 Anthropic 兼容接口几节。
- 阿里云百炼文档中的 [OpenAI 兼容接口说明](https://help.aliyun.com/zh/model-studio/compatibility-of-openai-with-dashscope) 与 [深度思考](https://help.aliyun.com/zh/model-studio/deep-thinking)。
- [Kimi API 文档](https://platform.kimi.com/docs/api/chat) 与 [智谱 BigModel 文档](https://docs.bigmodel.cn/cn/guide/develop/openai/introduction)。
- Ollama 文档中的 [OpenAI compatibility](https://docs.ollama.com/api/openai-compatibility)，以及 vLLM 文档中的 [Reasoning Outputs](https://docs.vllm.ai/en/latest/features/reasoning_outputs.html) 与 [Tool Calling](https://docs.vllm.ai/en/latest/features/tool_calling.html)。
- Anthropic 文档中的 [Claude in Amazon Bedrock](https://platform.claude.com/docs/en/build-with-claude/claude-in-amazon-bedrock) 与 [Claude on Vertex AI](https://platform.claude.com/docs/en/build-with-claude/claude-on-vertex-ai)。
- 微软文档中的 [Azure OpenAI 接口参考](https://learn.microsoft.com/en-us/azure/ai-foundry/openai/reference)。
