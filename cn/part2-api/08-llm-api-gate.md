# 08 大模型 API 的车同轨 书同文

> 系列：AI 研究所 · 第二部分 各家模型 API 的异同

前面用好几篇的篇幅讲各家大模型的 API，可能一时都已经眼花缭乱了。各家大模型厂家的混战，像极了中国古代的战国时代，是时候出来一个秦始皇来一统天下了。

其实对于大模型 API 的分裂，社区从一开始就意识到了，也涌现出来了一批库或者服务来对其进行治理。它们给出的治理方案大体上分为两类：一类是提供 SDK，通过内置的适配器，将各家 API 转成统一的编程接口；一类提供服务器网关，可以将不同家的 API 通过统一的后端接口来进行调用。

这一篇先把要统一的东西列清楚，再从两类方案里各挑几个有代表性的看一看，它们分别把各家的接口统一成了什么样子。最后讨论统一要付出的代价，以及两类方案各适合什么场合。这里只讲设计和取舍，不写代码。

## 8.1 要统一的到底是什么

秦始皇统一的是车轨的宽度和文字的写法，统一层要统一的是下面这张表里的每一行。它把第 03 到 06 篇讲过的四种接口放在一起，第 07 篇的兼容厂商大体落在第一列，只是各有各的出入：

| 项目 | Chat Completions | Responses | Anthropic Messages | Gemini generateContent |
|---|---|---|---|---|
| 模型名 | 请求体 `model` | 请求体 `model` | 请求体 `model` | 写在地址里 |
| 鉴权 | `Authorization: Bearer` | `Authorization: Bearer` | `x-api-key` 加 `anthropic-version` | `x-goog-api-key` |
| 系统提示 | `system` 或 `developer` 消息 | `instructions` | 顶层 `system` | `systemInstruction` |
| 模型的角色名 | `assistant` | `assistant` | `assistant` | `model` |
| 消息内容 | 字符串或内容块数组 | 条目列表 | 内容块数组 | parts 数组 |
| 工具声明 | `tools[].function` | `tools` 里扁平的函数 | `tools`，参数叫 `input_schema` | `functionDeclarations` |
| 工具调用的参数 | JSON 字符串 | JSON 字符串 | JSON 对象 | JSON 对象 |
| 工具结果 | `tool` 消息 | `function_call_output` 条目 | `user` 消息里的 `tool_result` 块 | `user` 消息里的 `functionResponse` |
| 思考强度 | `reasoning_effort` | `reasoning.effort` | `thinking` 加 `output_config.effort` | `thinkingConfig.thinkingLevel` |
| 要原样传回的思考数据 | 无 | `encrypted_content` | `signature` | `thoughtSignature` |
| 缓存 | 自动 | 自动 | `cache_control` 标记 | 隐式缓存加 `cachedContents` |
| 流式 | SSE，以 `[DONE]` 结束 | 带名字的事件 | 带名字的事件 | SSE |
| 结束原因 | `finish_reason` | `status` | `stop_reason` | `finishReason` |
| 用量 | `prompt_tokens`、`completion_tokens` | `input_tokens`、`output_tokens` | `input_tokens`（不含缓存）、`output_tokens` | `promptTokenCount`、`candidatesTokenCount` |

第 06 篇末尾把这些差别归成了三类。名字和位置不同的，写一层映射就能解决，比如角色名、系统提示放在哪里。口径不同的，要做换算，比如输入 token 算不算缓存的部分，结束原因怎么分档。结构不同的最麻烦，比如一条消息是一个字符串还是一组内容块，思考数据挂在哪里，这决定了统一之后的消息长什么样。

后面看每一个方案，都可以拿这张表去对照：它把每一行统一成了什么，有没有哪一行它干脆放弃了。

## 8.2 第一类：SDK 内置适配器

SDK 是装在你自己程序里的一个库。你用它提供的统一接口写代码，它在内部按你选的厂商把请求翻译成对应的格式，直接发给厂商，收到响应后再翻译回统一的格式。中间没有多出一个服务，密钥也留在你自己的程序里。

这一类的代表很多，这里挑四个，它们恰好代表了几种不同的设计思路。

### 8.2.1 Vercel AI SDK

Vercel AI SDK 是 TypeScript 生态里用得最多的一个，目前的大版本是 7。它的核心是 `generateText` 和 `streamText` 两个函数，选哪家的模型，就传入哪家的模型对象，其余的调用代码保持不变。

它定义了一套自己的消息结构。消息分为用户、助手和工具三种，内容是一组带类型的部件，用户消息里可以有文字、图片和文件，助手消息里可以有文字、思考和工具调用，工具消息里放工具结果。系统提示不放在消息列表里，单独通过 `instructions` 选项传入，这一点和 Anthropic、Responses 的做法一致。

结束原因被归并成一组统一的取值：`stop`、`length`、`content-filter`、`tool-calls`、`error`、`interrupted`、`other`，同时用 `rawFinishReason` 保留厂商原始的值。用量统一成 `inputTokens` 和 `outputTokens`，下面再细分出缓存读取、缓存写入和思考用掉的 token。

厂商独有的功能怎么办，是每个统一层都要回答的问题。Vercel AI SDK 的答案是 `providerOptions`，一个按厂商名分组的对象，可以挂在整次调用、某条消息或者某个内容部件上。Anthropic 的缓存标记就是这样传的：在要缓存的那条消息上挂一个 `anthropic` 分组，里面写 `cacheControl`。不认识这个分组的厂商会忽略它。响应这边对应的是 `providerMetadata`，同样按厂商名分组，用来带回统一结构装不下的数据。

思考强度既可以用统一的 `reasoning` 参数设置，取值从 `none` 到 `max`，也可以在 `providerOptions` 里按厂商的原生参数设置，两者都给时以后者为准。文档的建议是，需要精确控制思考预算时就用厂商的原生参数。

### 8.2.2 LiteLLM

LiteLLM 是 Python 生态里的代表，号称支持一百多家厂商。它没有另起一套消息结构，直接选了 Chat Completions 作为统一格式：不管调用哪家的模型，请求都按 Chat Completions 来写，响应也都按 Chat Completions 的格式返回。换厂商时只改模型名，模型名前面加上厂商前缀，比如 `anthropic/` 或者 `gemini/`。

用一家的格式去装所有家的功能，总有装不下的时候，LiteLLM 的办法是在 Chat Completions 上加字段。思考的原文统一放在 `reasoning_content` 里，这是借用了第 07 篇里国产厂商的写法。Anthropic 的思考块带着签名，一个字符串装不下，于是助手消息上又多了一个 `thinking_blocks` 数组，每一项包含思考内容和签名。文档特别提醒，在工具调用循环里不把 `thinking_blocks` 原样传回，Anthropic 会返回 400。思考强度用 Chat Completions 的 `reasoning_effort`，LiteLLM 再按模型把它换算成对应厂商的参数，比如换成 Anthropic 的思考预算或者 effort 档位。

缓存也是同样的思路。Anthropic 的 `cache_control` 可以直接写进 Chat Completions 格式的消息里，LiteLLM 会把它转换成 Bedrock 或 Gemini 各自的缓存写法，对不支持的厂商则直接忽略。

还有一个值得一提的开关叫 `drop_params`。默认情况下，传了目标厂商不支持的 Chat Completions 参数，LiteLLM 会直接报错；打开这个开关后，它会把这些参数悄悄丢掉。前者让你及早发现问题，后者让同一份代码在更多厂商上跑得通，两种取舍各有道理。

### 8.2.3 LangChain

LangChain 同时有 Python 和 JavaScript 两个版本，目前是 1.x。它用 `init_chat_model` 这样的工厂函数创建模型，模型名写成"厂商:模型"的形式。消息是 `SystemMessage`、`HumanMessage`、`AIMessage`、`ToolMessage` 这几个类。

它的统一方式比较特别。消息的 `content` 字段里保存的仍然是厂商原始的内容，另外提供一个 `content_blocks` 属性，在读取的时候把原始内容解析成一套标准的内容块，类型有文字、思考、图片、工具调用等等。以 Anthropic 的思考块为例，原始内容里的 `thinking` 块会被解析成类型为 `reasoning` 的标准块，签名放进它的 `extras` 里。原始数据一点不丢，需要统一视图时再去读标准块，这样两头都照顾到了。

结束原因也是同样的做法：`response_metadata` 里既有厂商原始的 `finish_reason`，比如 Anthropic 的 `end_turn`、Gemini 的 `MAX_TOKENS`，也有归并之后的 `normalized_finish_reason`。用量统一放在 `usage_metadata` 里，输入、输出之外，还细分出缓存读取和思考的 token。

### 8.2.4 pi-ai

pi-ai 是一个 TypeScript 库，作者是 Mario Zechner。它是 pi 这个 agent 项目的底层，本系列从第三部分起会直接用它来调用模型。

它的统一结构叫 `Context`，里面有三样东西：系统提示、消息列表和工具列表。消息有用户、助手和工具结果三种角色，助手消息的内容是一组内容块，类型有文字、思考和工具调用。流式事件也做了统一，每种内容块都有开始、增量、结束三个事件，比如 `text_start`、`text_delta`、`text_end`，最后以 `done` 或 `error` 收尾。

它对两个问题的处理很有参考价值。第一个是对话中途换模型。签名和加密的思考数据只有产生它的那个模型认得，所以换到另一个模型时，pi-ai 会把之前的思考块丢掉，只保留文字和工具调用。第二个是 OpenAI 兼容厂商之间的差别。它为每个兼容厂商准备了一份能力配置，记录这家是否支持 `developer` 角色、是否支持 `reasoning_effort`、流式时是否返回用量、输出上限用哪个字段名、思考的格式是 DeepSeek 式还是通义千问式等等，没有配置时就根据地址来推断。这正是第 07 篇第 8 节说的保守兼容策略的一个成熟实现。

### 8.2.5 两种思路

把四个库放在一起看，可以分出两种思路。LiteLLM 选了一家现成的格式当"官方文字"，其他家都往它身上翻译，装不下的东西就加字段。另外三个各自定义了一套中立的结构，不偏向任何一家。

无论哪种思路，消息内容最后都落到了内容块上。思考、工具调用、文字可以在一条消息里交替出现，思考还要带着签名，只有内容块装得下这些。第 05 篇说 Anthropic 的内容块设计值得借鉴，原因就在这里。

## 8.3 第二类：网关

网关是一个独立运行的服务。你的程序不直接连厂商，所有请求都发给网关，由网关转发给真正的厂商。它对外提供一个统一的接口，通常就是 OpenAI 兼容的 Chat Completions，所以任何语言、任何现成的 OpenAI SDK 都能直接用，把 baseUrl 改成网关的地址就行。

既然所有请求都要经过它，网关还能顺便做很多 SDK 做不了的事：密钥集中保管，用户手里只拿网关发的令牌；按令牌限额、限速、统计花费；记录每一次请求的日志；某个厂商出故障时自动切到备用的厂商。所以网关常常是团队、公司一级的选择。

### 8.3.1 OpenRouter

OpenRouter 是一个托管的网关服务，不用自己部署。它的地址是 `https://openrouter.ai/api/v1`，同时提供 Chat Completions 和 Responses 两种格式，把 baseUrl 换成 `https://openrouter.ai/api` 还能用 Anthropic Messages 的格式来调用。模型名写成"厂商/模型"的形式。

它统一思考的方式和 LiteLLM 很像，也是在 Chat Completions 上加字段。请求里用一个 `reasoning` 对象设置思考强度或者思考预算，响应里除了思考的文字，还有一个 `reasoning_details` 数组，按类型区分思考摘要、带签名的思考原文和加密的思考数据。文档要求在工具调用的过程中把这些内容原样传回，顺序和内容都不能改。缓存方面，它会把 Anthropic 的 `cache_control` 原样转发过去。

作为网关，它的特色在路由上。同一个模型往往有好几家服务商在提供，OpenRouter 默认会综合价格、速度和可用性来挑选，也可以在请求里用 `provider` 对象指定先后顺序、是否允许切换。还可以用 `models` 数组列出几个备选模型，前一个失败时自动换下一个。计费上，模型的价格和厂商的标价相同，OpenRouter 在你充值时收取一定比例的平台费，具体比例以官网为准。

### 8.3.2 LiteLLM Proxy

前面讲的 LiteLLM 除了作为 Python 库使用，还可以作为网关部署，这就是 LiteLLM Proxy。它是自己部署的服务，对外提供 OpenAI 兼容的接口，内部用的就是 LiteLLM 那套翻译逻辑。网关该有的功能它都有：为每个用户、团队或者项目发放虚拟密钥，各自设定可用的模型、预算和限速；记录每次请求的花费；在多个部署之间做负载均衡和故障切换；把日志发到 Langfuse、Datadog 这类观测工具里。

它还提供了 Anthropic Messages 格式的接口，而且后面可以接任何一家厂商。也就是说，你可以用 Anthropic 的 SDK 去调用 OpenAI 的模型，翻译由网关来做。

### 8.3.3 Cloudflare AI Gateway

Cloudflare 的网关提供两种用法，正好代表了网关的两种做法。

第一种是按厂商转发。地址里带上厂商名，比如调用 Anthropic 时，地址是 `https://gateway.ai.cloudflare.com/v1/{account_id}/{gateway_id}/anthropic/v1/messages`，请求和响应完全保持 Anthropic 原生的格式，网关不做任何翻译，只在中间加上日志、缓存、限速和故障切换。这种用法统一的是"管理"，接口本身没有统一，第 05 篇讲的思考签名、缓存断点都原样可用。

第二种是统一接口，请求按 OpenAI 的格式写，模型名写成"厂商/模型"，由网关翻译成各家的格式。这条路它也在调整，原来的 `/compat` 统一端点，文档已经标明对普通的单模型调用不再推荐，改为使用 Cloudflare 账号下的另一个 REST 地址。

### 8.3.4 One API 与 New API

国内用得最多的是两个开源、自己部署的网关。One API 用 Go 写成，一个可执行文件就能跑起来，所有模型都通过标准的 OpenAI 格式来访问。它的用法分三步：在"渠道"页面里填入各家厂商的密钥，在"令牌"页面里发放访问令牌，再给每个令牌设定额度、有效期、允许的模型和 IP 范围。多个渠道之间可以做负载均衡，还可以把用户请求的模型名映射成另一个模型名。

New API 是在 One API 的基础上发展出来的，许可证从 MIT 换成了 AGPL-3.0。它最大的变化是不再只有 OpenAI 一种格式，Chat Completions、Responses、Anthropic Messages、Gemini generateContent 四种格式的接口都提供，并且可以在这四种格式之间互相转换。它的说明文档里也老实写着，各家特有的工具和字段不一定能完全对应。

### 8.3.5 网关出来的还是"兼容"接口

网关对外提供的多半是 OpenAI 兼容接口，所以对调用方来说，它就是第 07 篇里的又一家"兼容厂商"。思考的原文放在 `reasoning` 还是 `reasoning_content`，签名有没有地方放，流式时返回不返回用量，这些问题从网关出来以后依然存在，只是变成了"这个网关是怎么处理的"，换一个网关，答案可能又不一样。

## 8.4 统一的代价

把四种接口统一成一种，总会有东西在翻译时丢掉或者走样。前面几个方案的设计细节，很多都是为了应付这些代价。

### 8.4.1 看不懂、但必须原样保存的数据

第 04 到 06 篇反复出现的一类数据，是加密或签了名的思考：Responses 的 `encrypted_content`，Anthropic 思考块的 `signature`，Gemini 的 `thoughtSignature`。调用方看不懂它们，却必须在下一轮原样传回去，丢了轻则模型接不上之前的思路，重则直接报错。

统一的格式里如果没有给它们留位置，翻译一遍就丢了。前面几个方案的做法各不相同：LiteLLM 加了 `thinking_blocks`，LangChain 把签名放进 `extras`，OpenRouter 用 `reasoning_details` 区分几种思考数据，Vercel AI SDK 用按厂商分组的元数据来带。做法不同，道理是一样的，统一结构要有一个地方能装下"我不认识、但要原封不动还回去"的东西。

即使留了位置，这些数据也只有产生它的那个模型认得。对话进行到一半换了厂商，或者网关因为故障把请求切到了另一家，之前的思考数据就用不上了。pi-ai 遇到这种情况会主动把旧的思考块丢掉，这是一种稳妥的做法，代价是新模型看不到之前的思路。

### 8.4.2 某一家独有的功能

缓存断点只有 Anthropic 需要，内置的网页搜索只有 Responses 提供，Gemini 有自己的 `cachedContents` 对象。统一格式要么只保留各家都有的功能，取一个交集，代码简单但用不上各家的长处；要么把各家的功能都收进来，取一个并集，结构会越来越庞杂。

实际的方案大多走中间路线：统一结构只管各家共有的部分，再开一个口子让厂商独有的参数透传过去，Vercel AI SDK 的 `providerOptions` 就是这样一个口子。这种口子的问题是容易悄无声息地失效。LiteLLM 的文档就写着，前缀没达到厂商的最小长度时，缓存会被跳过，而且不报任何错误；把缓存标记传给不支持的厂商，也只是被忽略。代码看起来写了缓存，账单上却一个 token 都没省。

### 8.4.3 口径换算

结束原因和用量这两行，统一时要做换算，换算就可能失真。Anthropic 的 `input_tokens` 不包含缓存的部分，OpenAI 的包含，统一成一个"输入 token"时必须讲清楚是哪种算法。各家结束原因的分档也粗细不一，归并之后，"被安全策略拦截"和"模型主动拒绝"可能落进同一档。

LangChain 和 Vercel AI SDK 的做法值得学：归并后的值和厂商的原始值一起保留。平时用统一的值写逻辑，排查问题时还能看到原始的值。

### 8.4.4 改写历史的风险

第 05 篇讲过 Anthropic 的前缀检查：前面的系统提示、工具或者消息有任何改动，思考块就会失效，较新的模型会直接返回 400。缓存同样依赖前缀一字不差。

统一层在这里是一个隐患。只要它每次把同一段历史翻译成完全相同的请求，前缀就是稳定的。可如果它在某一轮丢掉了一个装不下的块，调整了内容的顺序，或者在一个模型名被映射到另一个模型时重新组装了请求体，前缀就变了。One API 的文档在模型映射这一项上就提醒过，开启后请求体会被重新构造，不再原样转发。这类问题不会在第一次请求时暴露，只会表现为缓存命中率莫名其妙地低，或者对话进行到某一轮突然报错。

## 8.5 怎么选

SDK 和网关并不互相排斥，适合的场合不同。

SDK 的好处是简单直接。请求从你的程序直接发到厂商，没有多一跳的延迟，也不多一个可能出故障的服务。统一层就是你依赖的一个库，出了问题可以直接读它的源码。它的限制是和语言绑定，Vercel AI SDK 和 pi-ai 只能在 TypeScript 里用，LiteLLM 的库只能在 Python 里用。厂商出了新功能，也要等库跟进。

网关的好处是集中管理。不管用什么语言写的程序，都按同一个接口调用；密钥只放在网关上，每个人手里的令牌可以单独限额、单独停用；花费、日志、故障切换都在一个地方。它的代价是多了一跳网络和一个要维护的服务。用托管的网关时，你的请求内容也会经过第三方，这在有些公司是个需要审批的问题。

大致可以这样选：一个人或者一个应用，用 SDK 就够了；多个应用、多个团队共用一批模型，需要统一管密钥和花费时，再加一层网关。两者也可以叠加，用 SDK 写代码，把 SDK 指向网关的地址。pi-ai 内置的厂商列表里，就有 OpenRouter 和 Vercel 的 AI Gateway。


## 小结

- 统一层要统一的是一张表：模型名、鉴权、系统提示、角色、消息内容、工具、思考、缓存、流式、结束原因和用量，差别分为名字、口径和结构三类。
- SDK 在你的程序里做翻译，直连厂商。LiteLLM 以 Chat Completions 为统一格式并加字段扩展，Vercel AI SDK、LangChain、pi-ai 各自定义中立的结构，消息内容最后都落到了内容块上。
- 网关是独立的服务，对外多为 OpenAI 兼容接口，顺带管理密钥、额度、日志和故障切换。OpenRouter 是托管的，LiteLLM Proxy、One API、New API 是自己部署的；Cloudflare 还提供不翻译、只转发的用法。
- 统一的代价有四种：加密和签名的思考数据要有地方保存，而且换模型就失效；独有功能要么放弃，要么透传，透传容易悄悄失效；结束原因和用量的换算可能失真；翻译不稳定会破坏前缀，导致缓存失效或思考块报错。
- 单个应用用 SDK 就够了，多团队共用时再加网关，两者可以叠加。

下一篇《09 大模型中的异类：TypeSafe 的 Jev》，我们看一个不生成文字的模型：它的请求和响应长什么样，以及它为什么不愿意被叫作"决策模型"。

## 延伸阅读

- [Vercel AI SDK 文档](https://ai-sdk.dev/docs)，其中的 Prompts 和 Reasoning 两节。
- [LiteLLM 文档](https://docs.litellm.ai/docs/)，其中的 Reasoning Content 和 Prompt Caching 两节。
- LangChain 文档中的 [Messages](https://docs.langchain.com/oss/python/langchain/messages) 一节，内容块的标准结构在这里。
- [pi-ai 的说明文档](https://github.com/earendil-works/pi/tree/main/packages/ai)。
- OpenRouter 文档中的 [Reasoning Tokens](https://openrouter.ai/docs/use-cases/reasoning-tokens) 与 [Provider Routing](https://openrouter.ai/docs/features/provider-routing)。
- [Cloudflare AI Gateway 文档](https://developers.cloudflare.com/ai-gateway/)。
- [One API](https://github.com/songquanpeng/one-api) 与 [New API](https://github.com/QuantumNous/new-api) 的项目主页。
