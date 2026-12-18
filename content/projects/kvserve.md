---
title: "kvserve"
summary: "An LLM inference server built from scratch in PyTorch: paged KV cache, continuous batching, OpenAI-compatible API."
stack: ["Python", "PyTorch", "FastAPI", "CUDA", "safetensors", "vLLM (benchmark)", "GitHub Actions"]
weight: 1
repo: "https://github.com/PriyanshuAnsh/kvserve"
period: "Dec 2026"
featured: true
---

## What it is

kvserve serves [Qwen2.5-0.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct) over an OpenAI-compatible streaming API. Every serving component is written in the repo: the model's forward pass, attention over a paged cache, the block allocator, the scheduler, the sampler, the detokenizer and the HTTP layer. The only model-side dependencies are `torch`, `safetensors` and `tokenizers`.

It ships with a benchmark that compares three engines **at the same KV-cache memory budget**: continuous batching with a paged KV cache, static batching, and one request at a time. vLLM serves as the reference point.

## Why I built it

Engines like vLLM are how LLMs get served to many users from one GPU, but they're easy to use as a black box. I wanted to build the core ideas myself (paged attention memory, continuous batching, preemption) and then measure honestly how far a from-scratch version gets and where the remaining gap comes from.

## How it works

- **Paged KV cache.** The cache is one flat tensor per layer. A block manager hands out refcounted 16-token blocks, so a sequence holds only the memory it uses instead of reserving the full context length.
- **Continuous batching with preemption.** Each step, the scheduler extends running sequences, preempts the newest one when blocks run out (it's recomputed later), and admits waiting requests into the running batch. A new request doesn't wait for the current batch to finish.
- **Packed forward pass.** Every prefill and decode token in a step is packed into one batch with a slot mapping that says where each new K/V vector goes. Grouped-query attention folds query heads into rows, so K/V are never duplicated.
- **Correctness tests.** 76 tests in CI, including exact logit parity with Hugging Face `transformers`, token-for-token greedy parity with `generate()`, and identical outputs across all three engines under heavy forced preemption.

## Results

On a rented RTX 3090 with 0.25 GiB of KV cache for every engine:

| all 128 requests at once | output tok/s | p99 time to first token |
|---|---|---|
| vLLM 0.35.0 | 6,516 | 1.2 s |
| kvserve, continuous + paged | 849 | 6.1 s |
| kvserve, static batching | 234 | 50.5 s |

- **Continuous batching pays off:** 3.6x the throughput of static batching, and the same memory holds 3x as many concurrent sequences.
- **vLLM is 7.7x faster under full load.** A profile of one decode step shows why: the step takes 29 ms but the GPU is busy for only about 5.5 ms. The rest is Python launching about 1,000 small CUDA kernels one at a time. vLLM replays the step as a CUDA graph with fused kernels, which is the next thing on the roadmap.
