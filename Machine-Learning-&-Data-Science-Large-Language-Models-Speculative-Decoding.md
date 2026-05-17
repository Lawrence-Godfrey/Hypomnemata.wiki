Speculative decoding is an inference-time optimisation for autoregressive language models. Instead of asking the large target model to generate exactly one token per forward pass, a smaller draft model proposes several future tokens, then the large model verifies those tokens in parallel.

The goal is to reduce latency without changing the distribution of outputs produced by the target model. It is especially useful when generation is **memory-bandwidth bound**, as is common with large [[KV caches|Machine-Learning-&-Data-Science-Architecture-Transformer-KV-Caching]] during autoregressive decoding (the target model has to load weights and KV cache for every generation step).

![](images/Pasted%20image%2020260517082333.png)

## Motivation
In standard autoregressive decoding, the model repeatedly performs:
1. Run the large model on the current prefix.
2. Sample or choose the next token.
3. Append that token to the prefix.
4. Repeat.

Even with [[Machine-Learning-&-Data-Science-Architecture-Transformer-KV-Caching]], each new token still requires a large model forward pass and a fresh read of the model weights and cache. This makes generation difficult to parallelise across the time dimension, because token $t + 1$ depends on the token chosen at time $t$.

Speculative decoding works around this sequential bottleneck by using a cheap approximation to guess multiple tokens ahead. The large model then checks those guesses in a single batched verification pass.
## Basic Algorithm
Let $p$ be the target model distribution and $q$ be the draft model distribution. The draft model proposes several candidate tokens, then the target model verifies them in one batched pass. Accepted tokens are appended to the output. If a token is rejected, the algorithm samples a replacement from a corrected distribution and discards the remaining drafted tokens.
## Why the Distribution Can Stay Exact
Speculative decoding does not simply trust the draft model. It uses rejection sampling to preserve the target model's distribution. For a drafted token $\hat{x}$ , the acceptance probability is typically:
$$
\alpha = \min\left(1, \frac{p(\hat{x})}{q(\hat{x})}\right)
$$
If the draft model overestimates a token, it is only accepted some of the time. This correction lets speculative sampling match the same distribution as sampling directly from the target model.
## When It Works Well
Speculative decoding works best when the draft model is much cheaper than the target model, close enough to have a high acceptance rate, and the target model can verify several drafted tokens efficiently in parallel. The main trade-off is draft quality versus draft cost: weak draft models cause too many rejections, while large draft models may be too expensive to improve latency.
## Real-World Use
Public details are limited. Google has explicitly said it uses speculative decoding in some products in its [retrospective on speculative decoding](https://research.google/blog/looking-back-at-speculative-decoding/), and Gemma 4 [ships assistant/drafter models](https://ai.google.dev/gemma/docs/mtp/overview) for this. For GPT, Claude, Grok, and other closed frontier models, use of speculative decoding is plausible but not publicly confirmed. In open-source, draft/speculator models are increasingly available through serving stacks and third parties, such as [vLLM draft-model support for Qwen](https://docs.vllm.ai/en/latest/features/speculative_decoding/draft_model/), [EAGLE-style Llama speculators](https://docs.vllm.ai/en/latest/features/speculative_decoding/eagle/), and [OpenVINO FastDraft models](https://huggingface.co/collections/OpenVINO/speculative-decoding-draft-models).

The original formulation was described in [Fast Inference from Transformers via Speculative Decoding](https://arxiv.org/abs/2211.17192), with a closely related formulation in [Accelerating Large Language Model Decoding with Speculative Sampling](https://arxiv.org/abs/2302.01318).
