---
title: "Inference Optimization in Auto-Regressive Language Models"
date: 2026-11-21
author: Balaram, Shashank
description: "How to serve a 27B model on a single 24 GB GPU: quantization, prefix caching, multi-token prediction, speculative decoding and continuous batching with vLLM."
---
In this blog, we'll try to recreate ChatGPT by hosting an open-source model on our own server. We need a GPU to serve this model.

We've used Qwen3.8-27B on an L4 GPU with 24 GB VRAM.

A model with more parameters is generally more intelligent, so we'd like to serve the largest one possible. But memory is limited, so we apply different optimization techniques to keep the model we serve usable.

## Memory Utilization
The GPU that we use to serve our model needs to host both the model weights and KV cache. While model weights are fixed, KV cache varies as it's the working memory for the model. 

During auto-regressive generation, each new token needs the keys and values of all previous tokens. Instead of re-computing them at every step, the serving engine stores them in the KV cache. With increasing sequence length, the amount of GPU memory required increases. All concurrent requests need to store K, V and hence use the same GPU memory. If you want a brief background on the terminology, <span id="ref-appendix" class="ref">see the <a class="ref-link" href="#appendix">Appendix ↓</a></span>.

<div class="tip" markdown="1">
<p class="tip-title">Why?</p>

**Why do we cache only K and V, and not Q?**

A token's query is used only once, at the step when that token is being processed, to compute its own attention output. Later tokens never need earlier queries. They do need the keys and values of earlier tokens, at every step. So, only K and V are worth caching.
</div>

**How GPU memory gets consumed:**

We can use this rough formula to understand how GPU memory gets utilized: 

```python
memory = model_weights + kv_cache(input_tokens, output_tokens, concurrent_requests) + overhead
```

a: `model_weights` is fixed. A 27B parameter model in full precision (BF16) takes about 54 GB, whether it's used by 1 user or 100 users.

b: `overhead`: It's roughly fixed. It covers serving framework, CUDA buffers and temporary memory used during computation.

c: `kv_cache`: It is a function of input_tokens, output_tokens and concurrent_requests. So, let's understand how KV cache grows.

Assuming each token takes ~256 KB of storage in the cache <span id="ref-kv-size" class="ref">(<a class="ref-link" href="#c-kv-cache-memory-estimation">see Appendix C ↓</a>)</span>, the table below shows how cache grows with these inputs.

| Scenario        | Input tokens | Output tokens | Users | Total tokens | KV cache (total × 256 KB) |
| --------------- | ------------ | ------------- | ----- | ------------ | -------------------------- |
| Short paragraph | 50           | 100           | 1     | 150          | ~38 MB                     |
| Small team      | 50           | 100           | 8     | 1,200        | ~300 MB                    |
| Coding agent    | 20,000       | 2,000         | 1     | 22,000       | ~5.6 GB                    |
| Five agents     | 20,000       | 2,000         | 5     | 110,000      | ~28 GB                     |

Each row in the table reflects a scenario and the total token usage for a task. While writing short paragraphs doesn't require much working memory, running coding agents needs a lot more.

---

Based on the table above, we can see that we can't serve the model of our choice as is. The model alone is 54 GB at full precision. And for a single agent we require ~5.6 GB of VRAM. On a 24 GB GPU, where even the model doesn't fit, working memory is a secondary problem. 

To make our ChatGPT usable, we also require low latency, high throughput and high concurrency.

These problems lead us to the following questions:
1. Can we run the same model using less memory and cheaper hardware without compromising output quality?
2. If multiple users send requests with the same system prompt or shared context, can we avoid processing that repeated content?
3. Can we generate multiple tokens at once instead of generating them one by one?
4. Can we use a smaller, faster model to help a larger model generate responses faster?
5. Can we serve more users concurrently without making each user wait for the entire batch to finish?

## Inference Optimization

In this part, we'll try to answer the above questions. You can follow the same order when hosting a different model. Each question motivates one of the techniques below, in the same order. We'll also talk about how we implemented each of those techniques and how it improved performance in our case.

Our setup was: Qwen3.8-27B on an L4 GPU (24 GB VRAM). vLLM was the inference framework in use.

### 1. Quantization

> Can we run the same model using less memory and cheaper hardware without compromising output quality?
>
> Yes, but with minimal loss in quality.

In modern LLMs, weights are usually stored in 16-bit floating-point precision (FP16 or BF16). This takes a lot of storage. We can reduce the precision of each weight to 8-bit (INT8) or 4-bit (INT4) numbers. This significantly reduces the memory requirement and can help improve inference speed.

Quantization helps us in two ways.

1. When each parameter requires less space, a larger model can fit in a smaller GPU. This applies to both model weights and KV cache.
2. Decode is limited by how fast the GPU can read weights from memory for every token. So, fewer bytes to read per weight means faster generation.

At 8-bit, quality loss is small. At 4-bit, quantization methods like GPTQ or AWQ keep most of the quality, but degradation is expected, especially on harder reasoning tasks.

For example:
A 27B parameter model requires 54 GB in FP16, 27 GB in INT8 and 13.5 GB in INT4 quantization.

We ended up using `RedHatAI/Qwen3.8-27B-INT4` model from [RedHatAI](https://huggingface.co/RedHatAI/Qwen3.8-27B-INT4). Official BF16 was 54 GB and FP8 was 28 GB which didn't fit in our GPU.

With this, we had `24 GB - 13.5 GB = 10.5 GB` available for KV cache. This means we could now fit up to 1 coding agent request, with `10.5 GB - 5.6 GB = 4.9 GB` left over. That is a little short of fitting 2 requests.

> Since there wasn't a good multi-modal LLM fitting our requirements, we stuck with INT4 quantization of the same model. However, such aggressive quantization should only be carried out together with an eval set.

### 2. Prefix Caching

> If multiple users send requests with the same system prompt or shared context, can we avoid processing that repeated content?
>
> Yes.

During the prefill stage, the model computes the keys and values for the input tokens and stores them in KV cache. If two requests start with the same prefix, we can reuse the same values, because each token only attends to tokens before it. So, the longest prefix that has already been computed comes for free for a different request, and only the remaining part of the request has to be prefilled. This reduces redundant computation, improves time-to-first-token (TTFT) and saves compute resources.

Inference frameworks like vLLM expose different tunable configs, such as whether to turn on prefix caching, what block size to use, which algorithm to use for hashing, and which algorithm to use for invalidating the cache.

For example, requests sharing the same system prompt can reuse its cached prefix. Harnesses like Claude Code are engineered around prefix caching.

In our experiment, we were using Qwen with OpenCode. For agents, prefix caching becomes important. The same system prompt and tool definitions are passed again and again. A high cache hit rate reduces both cost and latency.

### 3. Multi-Token Prediction (MTP)

> Can we generate multiple tokens at once instead of generating them one by one?
>
> Partly, yes.

In a standard auto-regressive model, generation is sequential.
MTP allows a model to predict multiple future tokens in a single forward pass. A model has to be specifically trained with additional prediction heads. A prediction head predicts the next 1, 2 or 3 tokens in a single forward pass. The main model verifies them in a single pass. If all are correct, we get 3 tokens at the cost of 1 pass.

For example, given "The sky is", the model might predict "blue", "today" and "outside" as future tokens.
The main model may agree with "blue" and "today" but disagree with "outside". In that case, at the cost of one forward pass, we got 2 tokens.

The model we were using ships with an MTP head. There was a bug in vLLM itself that resulted in each prediction head loading `embed_tokens` and `lm_head`, which stay unused; this was resulting in OOM. We fixed it on a fork of ours. (The contributors are already working on its [fix](https://github.com/vllm-project/vllm/pull/54201) to main.)

MTP competes for GPU space too, so less space is left for context. In our experiments, we saw no significant gain in decode speed, as acceptance of tokens by the draft decreased significantly when using higher MTP. Based on these results, we opted to go with MTP-1, which is 44% faster than without MTP.

| MTP depth | Decode speed | Draft acceptance | Context that fits |
| --------- | ------------ | ---------------- | ----------------- |
| off       | 15.8 tok/s   | —               | 64k               |
| 1         | 22.8 tok/s   | 84%              | 40k               |
| 2         | 25.9 tok/s   | 74%              | 32k               |
| 3         | 26.4 tok/s   | 65%              | 32k               |

### 4. Speculative Decoding

> Can we use a smaller, faster model to help a larger model generate responses faster?
>
> Yes, if both models fit in memory.

Speculative Decoding uses a smaller drafter model to predict a sequence of upcoming tokens. A larger model (the target model) then verifies these predictions in parallel. The output will be exactly the same as what the target model would generate, but slow forward passes are reduced.
MTP above is itself a special case of this idea, but there's no separate drafter model.

We didn't use a separate drafter model as we were already constrained by memory. If you have enough space, you can check [DFlash2](https://github.com/lukaLLM/DFlash2_Qwen3.8_3.6_27B_LlamaCPP).

### 5. Continuous Batching

> Can we serve more users concurrently without making each user wait for the entire batch to finish?
>
> Yes.

In traditional static batching, requests are grouped together and processed as a batch. A new request may have to wait for an existing batch to finish before joining. Continuous batching addresses this by dynamically adding new requests as others finish generating their responses. This keeps the GPU better utilized, improves overall throughput, and allows the inference server to handle concurrent requests more efficiently.

vLLM does continuous batching by default. But at first, our server could handle only 2 requests at a time. The KV cache had only ~2 GB. So, only 2 requests of ~40k tokens could fit at a time.

While continuous batching improves how multiple requests are handled, the actual computation is still limited by KV cache. With more active requests, we knew overall throughput would increase. So to get the maximum benefit of continuous batching, we freed some GPU memory for KV cache by moving the following to CPU memory:

- `embed_tokens`: ~2.4 GB, it's just a lookup table.
- vision encoder (~1 GB), doesn't need to live on GPU.

This freed up space to allow ~108k tokens.

We then ran 5 agents together. The speed per task decreased to 18 tok/s each. But the combined decode throughput increased to ~91 tok/s.
In this test, prefill is done one request at a time, as all 5 requests were sent at exactly the same time. But in practice, there's usually some delay between requests, so the prefix cache gets used.

---

Every technique has its trade-offs. It's important to measure each one against your requirements, rather than relying on numbers on paper.

Similarly, in practice, one technique is not enough. They're usually used in combination. There are also many more techniques than what we've discussed above, such as PagedAttention, FlashAttention, chunked prefill, tensor parallelism, KV cache quantization and prefill-decode disaggregation.




## Appendix

<a class="back-link" href="#ref-appendix">↑ Back to where this is referenced</a>

## A. Fundamentals

**Training**:
It is the process of teaching a model patterns through large datasets by adjusting its parameters. During this process a model learns language patterns, facts, reasoning, etc. It has different stages like Data Preparation, Pre-training, Supervised Fine-Tuning, Post-Training (like RL).

Training is computationally heavy.

**Inference:**
It is the process of running a trained model, with its weights fixed, on live/new inputs. For example, using ChatGPT is performing inference on an OpenAI model. Inference happens on every user request, and traffic can vary. Ensuring low latency for every user is challenging.

---

Now that we understand these two terms, it's important to understand why we need inference optimization in LLMs. First, some preliminaries:

## B. Inference in auto-regressive LLMs consists of the following stages:

> An auto-regressive LLM generates one token at a time, using its own previously generated tokens as context.

![Stages of inference for the input ](/blogs/images/inference-flow.png)

### **1. Tokenization:**

It splits text into tokens. Tokens are equivalent to words in a sentence. Then, the tokenizer maps each token to an integer ID. In later phases, the computation happens on these numbers. In the example below, each word of the sentence is a token, except "inference", which is split into two tokens, "infer" and "ence". Each token is associated with a unique number.

<img src="/blogs/images/stage-1-tokenization.png" alt="Tokenization of the input What is inference?" width="408">

### **2. Prefill and Build KV cache:**

Prefill is the stage after tokenization. Once the scheduler receives a tokenized request, the server allocates a KV cache for it.

> If you've used these LLMs via an API, this step happens between you sending an API request and the LLM creating its first output token.
>
> In such a case, the KV cache stores system prompt + user prompt by the end of the prefill stage.

**What's a KV cache and why do we need it?**

During inference, we need to calculate the attention scores of each token with every other token. Since this is a computationally intensive operation, we can store results of one calculation in a cache and re-use it every time we need it again.

Most of the inference optimization techniques are based on optimizing the KV cache.

<img src="/blogs/images/stage-2-prefill.png" alt="Prefill builds the K and V matrices of the KV cache" width="408">

### 3. Decode:

Decoding is the process of creating the output tokens. Each output token is appended to the sequence built during prefill. Decode ends when the context limit is hit or when an end-of-sequence token (denoted by `<eos>`) is generated.

<img src="/blogs/images/stage-3-decode.png" alt="Decode generates one token per step until the end-of-sequence token" width="408">

### 4. Detokenization

This is the conversion of the generated sequence of numbers into human-readable words.

<img src="/blogs/images/stage-4-detokenization.png" alt="Detokenization looks up each generated token ID in the vocabulary and joins the tokens into text" width="408">


## C. KV Cache Memory Estimation

<a class="back-link" href="#ref-kv-size">↑ Back to where this is referenced</a>

We've used an approximation of ~256 KB based on the following formula.

For standard full-attention Transformers, KV cache memory per token can be estimated as:

$$
\begin{aligned}
\text{KV}_{\text{bytes/token}} &= 2 \times L \times H_{kv} \\
&\quad \times D_h \times B
\end{aligned}
$$

Where:
- $L$: Number of attention layers
- $H_{kv}$: Number of Key/Value heads
- $D_h$: Dimension of each attention head
- $B$: Bytes per cache element

The factor of 2 accounts for both Keys and Values.

This is model-dependent. The 256 KB/token figure used in this article is an illustrative estimate, not a universal constant.

Reference: [PagedAttention (Kwon et al., 2023)](https://arxiv.org/abs/2309.06180).


## References: 
1. [Inference Engineering (Baseten)](https://www.baseten.co/inference-engineering/)
2. [inference-optimisation-skill (sybil-solutions, GitHub)](https://github.com/sybil-solutions/inference-optimisation-skill)
