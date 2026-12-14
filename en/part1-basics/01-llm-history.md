# From Transformer to ChatGPT: A Brief History of Large Language Models

> This is the first post in a new tutorial series, AI Lab.

The goal of this series is to write an agent of our own. But before writing the first line of code that calls an API, it is worth spending one post on a basic question: what exactly is the thing we are calling, and how did it become what it is today?

Many things that puzzle engineers have an answer in the history. Why does a model produce its reply one word at a time? Why does it state nonsense with complete confidence? Why does the same question get a different answer the second time? Why does every vendor's API look like "a list of messages"? None of these are arbitrary design choices. They are traces left by the path the technology took.

Let me first explain the **Transformer** in the title. It is a neural network architecture proposed in 2017, which means it is a fixed sequence of computations that turns input text into output, step by step. Almost all of today's large models, including ChatGPT, Claude and Gemini, are built on this architecture, and the T in GPT stands for it (Generative Pre-trained Transformer). How it works is the subject of Part 2. For now, one thing is enough to remember: it is the foundation that every major model shares. That is why this history uses it as the dividing line. We first look at the difficulties before it appeared, then at the Transformer itself, and finally at GPT and ChatGPT, which grew on top of it.

This post covers five things in chronological order: the difficulties before the Transformer, the intuition behind attention, the GPT series and scaling laws, why ChatGPT can hold a conversation, and the landscape that followed.

## 1.1 Before the Transformer: Why It Is Hard for a Machine to Read a Sentence

### 1.1.1 First, turn words into numbers

Computers can only do arithmetic, so the first step is to turn words into numbers. The simplest way is to give every word in the vocabulary an ID, but the IDs carry no meaning. If "cat" is 1023 and "dog" is 4711, nothing tells you that both are animals.

In 2013, Google's word2vec took a different approach. It represents each word as a list of a few hundred floating-point numbers, called a **vector**, and makes words that often appear in similar contexts end up with vectors that are close to each other. After training, people found that these vectors could even do "semantic arithmetic". The most famous example is:

```
vec(king) - vec(man) + vec(woman) ≈ vec(queen)
```

This idea is still in use today. In every large model you call, the first step is to split the text into tokens and then look up each token in a table to get a vector. The splitting and the lookup are covered in detail in the next post.

The most common operation between vectors is the **dot product**: multiply the numbers at matching positions in two vectors of the same length, then add up all the products to get a single number. For example, the dot product of [1, 2] and [3, 4] is 1×3 + 2×4 = 11. You can roughly read the dot product as how similar two vectors are. The more their directions agree, the larger the result, and when their directions are unrelated the result is close to 0. If you remember high school math, this is the scalar product you learned back then: `a·b = |a||b|cosθ`, where θ is the angle between the two vectors. The smaller the angle, the closer cosθ is to 1 and the larger the dot product. When the two vectors are perpendicular, cosθ is 0 and so is the dot product. That is where "the more the directions agree, the larger the result" comes from. Later, when we get to attention, the dot product is exactly what the model uses to judge whether two words are related.

![The angle between two vectors and their dot product](images/dot-product-angle.svg)
**Figure 1. The smaller the angle, the larger the dot product**

Alongside vectors comes another concept: the **matrix**. A vector is a list of numbers, while a matrix is a table of numbers arranged in rows and columns. Almost all the learnable parameters in a neural network are matrices like this, and "training" means adjusting the numbers in these tables again and again.

The most common interaction between a matrix and a vector is **matrix-vector multiplication**: take the dot product of each row of the matrix with the vector to get one number. A matrix with that many rows gives that many numbers, and together they form a new vector. For example, let the vector be [1, 2, 3] and let the matrix have two rows, [1, 0, 0] and [0, 1, 1]. The first row gives 1×1 + 2×0 + 3×0 = 1, the second row gives 1×0 + 2×1 + 3×1 = 5, and the result is the new vector [1, 5]. This small example shows two things. The number of dimensions in the new vector is set by the number of rows in the matrix, so a matrix can make a vector longer or shorter. And each row of the matrix extracts one combined feature from the original vector.

In mathematical terms, matrix-vector multiplication is a **linear transformation**. Each row of the matrix defines a new feature as a weighted combination of the original features, and the resulting vector is a description of the same thing in terms of these new features. Put plainly, it is like **rewriting the same description in a different style**, and not just changing the tone: it picks out the content that matters for the purpose and leaves out the rest. Think of one person preparing different versions of a résumé for different jobs. The version for an engineering role highlights project experience, and the version for a management role highlights experience leading teams. The person is the same, but each version selects and reorganizes only the parts relevant to its purpose. Switching to a different matrix means rewriting the description in a different style. When we get to the Transformer, this operation of multiplying a vector by a matrix will appear over and over.

![Two résumés written by the same person for different jobs](images/resume-styles.svg)
**Figure 2. Rewriting the same description in a different style**

Two matrices can also be multiplied, which is called **matrix-matrix multiplication**. It is really just the matrix-vector multiplication above done several times. Treat the matrix on the right as several column vectors standing side by side, let the matrix on the left multiply each of them, and place the resulting vectors side by side as columns again. That is the result. Put another way, take each row of the left matrix and compute its dot product with each column of the right matrix. The number from row i and column j goes into row i, column j of the result.

Let us continue the example. The left matrix is the same two-row matrix, with rows [1, 0, 0] and [0, 1, 1]. The right matrix has two columns: the first is the vector from before, [1, 2, 3], and the second is another vector, [4, 5, 6]. The first column still gives [1, 5], the same as the matrix-vector result above. The second column gives 4×1 + 5×0 + 6×0 = 4 and 4×0 + 5×1 + 6×1 = 11, which is [4, 11]. Place these two new vectors side by side as columns and the result is a two-by-two matrix whose first column is [1, 5] and whose second column is [4, 11].

![Two ways to look at matrix-matrix multiplication](images/matrix-multiply.svg)
**Figure 3. Matrix-matrix multiplication: two ways to look at the same thing**

So matrix-matrix multiplication introduces no new operation. It puts a batch of vectors through the same transformation and simply writes those computations together. Later, in the Transformer, the vectors of all the tokens in a sentence are stacked into one matrix and multiplied by a parameter matrix as a whole, so all tokens are computed at once. That is this same technique. The convention there is mirrored compared with the one here, though: the vectors are stacked as rows and placed on the left, and the parameter matrix is on the right. Only the layout differs. What is being done is the same.

One more thing. Swapping the rows and columns of a matrix, so that what was horizontal becomes vertical, is called the **transpose**. It is written with a superscript ᵀ, so the transpose of W is Wᵀ. This notation will also come up later.

### 1.1.2 RNN: reading one word at a time

Once words have vectors, the next step is to understand a whole sentence. Around 2014 the mainstream approach was the **recurrent neural network** (RNN) and its improved version, the LSTM. It works much like a person reading word by word: read a word, update the "memory" in your head, then read the next word.

![An RNN reads word by word and updates its memory after each word](images/rnn-reading.svg)
**Figure 4. An RNN reads word by word, updating its memory after each word**

This structure has two serious flaws:

- **Poor memory.** The memory is a vector of fixed size. The longer the sentence, the more the information from the beginning gets washed out. By the 100th word, what the first word said is already blurry.
- **No parallelism.** The computation for the 10th word has to wait until the 9th word is done. GPUs are good at computing many things at the same time, but an RNN can only wait in line, which makes training a large model nearly impossible.

In 2014 a patch appeared in machine translation: at each step of generating the translation, the model is allowed to "look back" at every position in the source sentence and decide where to focus at that moment. This was the early form of the **attention mechanism**. At the time it was only an add-on to the RNN.

## 1.2 Attention Is All You Need

This section borrows the title of a paper, because that paper is simply too famous. In June 2017, eight researchers at Google published "Attention Is All You Need" and proposed the **Transformer** architecture. The title is the conclusion: drop the RNN, attention alone is enough.

The paper was originally written for machine translation, but the architecture it proposed later became the foundation of almost every large model. Understanding its core, **self-attention**, is a key step in understanding large models. What follows is intuition only, with no derivations.

### 1.2.1 Explaining it with an everyday question

Look at this question:

> The capital of France is

A person knows at a glance that the answer is Paris. A machine has to approach the answer step by step. Here are the four steps it goes through. To keep things simple, assume the sentence is split into three tokens: "France", "capital" and "is".

**Step 1: Split the question into words and replace each word with a list of numbers.**
Each of these words is what we usually call a token. At this point a token only knows its own literal meaning, and the tokens do not know each other. "capital" does not know that "France" is nearby, and "is" does not know what it is asking about.

**Step 2: The words ask around among themselves (this is attention).**
Picture a discussion meeting. Each word is a participant holding a small note. Everyone looks around the room to see whose information is useful, and copies some of it onto their own note. The more relevant it is, the more they copy.
After one round, the note for "capital" has gained "of France", and the note for "is" has gained "asking what the capital of France is".
Note that this step only moves information around inside the sentence. It does not look anything up outside.

**Step 3: Each word takes its updated note and thinks it over on its own.**
This is the step that uses the knowledge the model learned in training. That knowledge is not stored as individual entries waiting to be looked up. It is blended into the model's **parameters**, much like a person's common sense: on seeing "the capital of France", the association with "Paris" comes up. The parameters are the huge pile of **adjustable numbers** inside the model. Training is the process of adjusting them again and again. When training ends they are fixed, and all of the model's "knowledge" lies in the values these numbers take.
Steps 2 and 3 together make one layer, and the model repeats this for dozens of layers: ask around, think it over, ask around again, think it over again. The understanding written on each note gets deeper every time.

**Step 4: Look at the note of the last word and guess the next word.**
After dozens of layers, the note of the last word ("is") has gathered the meaning of the whole sentence. The model uses it to score every entry in the **vocabulary**. "Paris" gets the highest score, so the model outputs "Paris".

> The vocabulary is the list of all tokens the model knows. Each token has a fixed ID. The list usually has somewhere between tens of thousands and about two hundred thousand entries. GPT-2's vocabulary, for example, has 50,257 tokens.

Then "Paris" is appended to the sentence, the whole process runs again, and the model guesses the next word. That is how a reply gets written, one word at a time.

The attention in Step 2 is not responsible for "finding the answer". Its only job is to let each word work out its context. The answer comes from the knowledge in the parameters, and it is guessed one word at a time. During training the model read similar sentences countless times, and each time it guessed wrong the relevant numbers were nudged a little. In the end these numbers work together so that, given "The capital of France is", the computed score for "Paris" is the highest.

Translating the description above into the language of mathematics gives a diagram like this:

![The matrix operations behind self-attention](images/attention-matrix.svg)
**Figure 5. The flow of matrix operations in self-attention**

Each token we talk about is, mathematically, a vector. A large model ships with the vectors of all its tokens stored together in an embedding table. The user's question is split into tokens, and each one is then looked up in that table.

In the example above, the three tokens `France`, `capital` and `is` are three vectors. Stack the three vectors as rows and you get a matrix.

![The vectors of three tokens stacked as rows into matrix X](images/tokens-to-matrix.svg)
**Figure 6. The vectors of three tokens stacked as rows into matrix X**

The benefit of turning them into a matrix is that we can use matrix multiplication to compute them as a batch. In Figure 5, L.Wq, L.Wk, L.Wv and the like are all matrices. This way the computation for one word does not have to wait for another, and a single matrix multiplication produces the scores between every pair of words.

## 1.3 The GPT Series and Scaling Laws: Brute Force Works Wonders

### 1.3.1 An extremely simple training objective

GPT's training objective is so simple that it is hard to believe: give the model the first half of a piece of text, have it guess what the next token is, and adjust the parameters when it guesses wrong. Take the enormous amount of text on the internet and do this fill-in-the-blank exercise over and over. This is called **pre-training**.

This objective directly explains what you see today:

- When a model generates a reply, it **predicts one token, appends it to the end, and then predicts the next**, in a loop. This is why output arrives word by word, and why almost every application uses a streaming API.
- What each step predicts is actually a probability distribution: the next word is "the" with 30% probability, "a" with 20%, and so on. Sampling from it introduces randomness. The `temperature` parameter controls how "bold" that sampling is.
- What the model learns is "what kind of text looks plausible", not "what is true". When it does not know the answer, it still generates text that looks plausible. This is where **hallucination** comes from.

### 1.3.2 From GPT-1 to GPT-3

- **GPT-1 (2018), about 117 million parameters.** Showed that "pre-train first, then fine-tune" works across many tasks.
- **GPT-2 (2019), 1.5 billion parameters.** Could write long, coherent text. OpenAI released it in stages, citing concerns about misuse.
- **GPT-3 (2020), 175 billion parameters.** Could complete new tasks without fine-tuning, given only a few examples in the prompt.

The ability GPT-3 brought has its own name: **in-context learning**. Write three Chinese-to-English examples in the prompt, give it a new Chinese sentence, and it translates, without a single parameter changing.

For engineers this matters enormously: **the prompt became a programming interface**. Later, when we write system prompts and define tool descriptions for a model, we are making use of this very ability.

### 1.3.3 Scaling laws

In January 2020, OpenAI published research on **scaling laws**: a model's performance improves in a fairly smooth and predictable way as parameters, data and compute increase. In 2022, DeepMind's Chinchilla study revised the proportions, pointing out that many models had "too many parameters and too little data", and that the amount of data should grow in step with the number of parameters.

Scaling laws turned large models from research into engineering. Since the relationship between investment and results is predictable, buying more GPUs and collecting more data can be fully justified. The arms race that followed in the industry has its roots here.

With scale came what is called **emergence**: some abilities are almost absent in small models and appear suddenly at a certain scale, such as multi-step arithmetic and step-by-step reasoning. The 2022 "chain-of-thought" research found that simply asking the model in the prompt to "think step by step" noticeably raises accuracy on complex problems. It should be said that later studies argued some of this "sudden appearance" is an illusion created by the evaluation metrics, and that the abilities actually grow smoothly. That debate continues, but there is no dispute that large models can do things small models cannot.

## 1.4 The Landscape: A Hundred Flowers Bloom

After ChatGPT, the pace picked up sharply. Below are the threads most relevant to this series.

### 1.4.1 The three closed-source leaders

- **OpenAI**: GPT-4 was released in March 2023 and added image input. In June 2023 came **function calling**, the first time a model could "request a function call" in a structured way. It is the main subject of Part 3. In 2024, GPT-4o put text, speech and images into one model, and o1, released in September of that year, opened the "reasoning model" line.
- **Anthropic**: Founded by former OpenAI members, it released Claude in March 2023. It supported very long contexts early on and earned a strong reputation for coding and long documents. In November 2024 it released the **MCP protocol**, which separates tools from applications into independent services. It is the other main subject of Part 3. Claude Code, released later, made "an agent that works in the terminal" a popular product category.
- **Google**: The birthplace of the Transformer. It released Gemini in December 2023, natively multimodal, and has kept pushing on very long contexts.

The three vendors' APIs take different shapes, which is what Part 2 compares in detail.

### 1.4.2 Open source and open weights

- **Meta Llama**: LLaMA was released in February 2023, followed in July by Llama 2, which allowed commercial use and set the open-source community alight. A large number of fine-tuned models and tools for running models locally grew out of it.
- **Mistral**: A French team that released Mistral 7B in September 2023. Mixtral, at the end of that year, brought the **mixture-of-experts** (MoE) architecture into the mainstream: the model has many parameters in total but activates only part of them each time, which lowers the cost of inference.
- **Qwen** (Alibaba's Tongyi Qianwen): Open-sourced from August 2023, available in a full range of sizes and strong in Chinese, it is one of the most widely built-upon families in the open-source ecosystem.
- **DeepSeek**: V3, in December 2024, reached top-tier performance at a relatively low training cost. R1, open-sourced in January 2025, used reinforcement learning to reach reasoning ability close to o1, with weights released under the MIT license. It made the industry reconsider the belief that reasoning ability requires enormous investment, and it helped reasoning models spread quickly.

Open weights matter to developers in a very practical way: the model can be downloaded and run locally, so data never leaves the internal network. At the same time, almost every local inference framework offers an "OpenAI-compatible" API. Part 2 looks at how compatible these really are.

### 1.4.3 Chinese models

Besides Qwen and DeepSeek, the major players in China include Kimi (Moonshot AI), GLM (Zhipu), MiniMax and Doubao (ByteDance). Most of them offer an OpenAI-compatible API, some also offer an Anthropic-compatible one, and their prices are generally competitive. The examples in this series try to cover one or two Chinese models so that you can see the pitfalls of a real integration.

### 1.4.4 Two new trends

**Reasoning models.** Starting with o1 and R1, models generate a "thinking process" before giving an answer. They are clearly stronger at math, coding and multi-step planning, at the cost of being slower and more expensive. At the API level, the thinking content and the final answer are returned separately, and the field names differ between vendors. This is covered in Part 2.

**Agents.** Once a model can call tools reliably, the natural next step is to let it loop on its own: think one step, call a tool, look at the result, think about the next step, and keep going until the job is done. 2025 is often called "the year of the agent", with coding agents, browser agents and all kinds of automation assistants appearing in large numbers. This is exactly what Parts 4 and 5 of this series build by hand.

### 1.4.5 A timeline

- **2013**: word2vec word vectors
- **2017**: Transformer
- **2018**: GPT-1, BERT
- **2019**: GPT-2
- **2020**: GPT-3, scaling laws
- **2022**: Chain-of-thought, InstructGPT / RLHF, ChatGPT
- **2023**: GPT-4, Claude, Llama 2, function calling, Gemini
- **2024**: GPT-4o, the o1 reasoning model, the MCP protocol, DeepSeek-V3
- **2025**: DeepSeek-R1 open-sourced, the year of the agent

Models are released at a very fast pace. At the time of writing (the second half of 2026), every vendor has gone through several major versions. Specific model names and capability rankings will go out of date, so rely on each vendor's official documentation, but the main technical line above is stable.

## Summary

- Machines can only do arithmetic, so the first step is to turn words into vectors. The dot product measures how similar two vectors are, and a matrix "rewrites a vector in a different style". These two are the basic tools for every computation that follows.
- An RNN reads one word at a time, has poor memory and cannot run in parallel. The Transformer was created to solve these two problems.
- A Transformer answers a question in four steps: split the question into tokens and turn them into vectors; let the words ask around among themselves to work out the context, which is self-attention; let each word think it over using the knowledge in the parameters; and finally use the vector of the last word to guess the next word.
- The GPT line does only one thing, "predict the next word". It grew larger and larger under scaling laws, and in-context learning appeared with GPT-3. In the end, a large model is a function that predicts the next token from the preceding text.
- After that came the three closed-source leaders, the open-source ecosystem and the Chinese models side by side, with reasoning models and agents as the two newest threads.

In the next post, "Core Concepts You Need to Know Before Using Large Models", we start from the token: how text is split, how it is billed, and what the context window actually holds, along with temperature, streaming output, reasoning models, prompt caching and the other terms you run into in every API document.

## Further Reading

- Vaswani et al., [*Attention Is All You Need*](https://arxiv.org/abs/1706.03762), 2017.
- Jay Alammar, [*The Illustrated Transformer*](https://jalammar.github.io/illustrated-transformer/), a classic illustrated introduction.
- Kaplan et al., [*Scaling Laws for Neural Language Models*](https://arxiv.org/abs/2001.08361), 2020.
- Brown et al., [*Language Models are Few-Shot Learners*](https://arxiv.org/abs/2005.14165) (the GPT-3 paper), 2020.
- Wei et al., [*Chain-of-Thought Prompting Elicits Reasoning in Large Language Models*](https://arxiv.org/abs/2201.11903), 2022.
- Ouyang et al., [*Training language models to follow instructions with human feedback*](https://arxiv.org/abs/2203.02155) (the InstructGPT paper), 2022.
- DeepSeek-AI, [*DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning*](https://arxiv.org/abs/2501.12948), 2025.
