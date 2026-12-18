---
title: "paperscope"
summary: "Semantic search over 50,000 arXiv ML papers, with a fine-tuned embedding model and a measured comparison of every search method."
stack: ["Python", "PyTorch", "sentence-transformers", "vLLM", "Java", "Spring Boot", "Apache Lucene", "ONNX Runtime", "React", "TypeScript", "GitHub Actions"]
weight: 2
repo: "https://github.com/PriyanshuAnsh/paperscope"
period: "Dec 2026"
featured: true
---

## What it is

Describe the paper you're looking for in plain language ("why CLIP mixes up which color belongs to which object") and paperscope finds papers that match the idea, even when they share few of your words. It covers the whole path from raw data to a running service:

- a **Python pipeline** that collects papers and citations, generates training questions with an LLM, fine-tunes an embedding model, evaluates every search method and exports the models to ONNX;
- a **Java service** (Spring Boot, Lucene, ONNX Runtime) that serves hybrid keyword and vector search;
- a **React page** that shows the base and fine-tuned models side by side.

## Why I built it

Retrieval is the part of most LLM applications that decides whether the answer is any good, and modern stacks pile on stages: keyword search, embeddings, fusion, rerankers. I wanted to build each stage myself and measure what it actually adds, instead of assuming every extra stage helps.

## How it works

- **Training data from an LLM.** Qwen2.5-7B, served with vLLM on a rented GPU, wrote 59.5k search questions for 20k papers. Citation links from OpenAlex added a second kind of training pair.
- **Fine-tuning.** `bge-small-en-v1.5` (33M parameters) was fine-tuned with a contrastive in-batch-negatives loss on questions, citations and both.
- **Serving.** Models are exported to ONNX with pooling and normalization folded into the graph (checked against PyTorch to cosine 0.9999). The Java service runs BM25 and HNSW vector search in Lucene, fuses them with reciprocal rank fusion, and can rerank with a cross-encoder. Queries take 25 to 60 ms on a laptop CPU.
- **Evaluation without leaks.** The split is by paper, and a strict citation test keeps only citing papers never seen in training.

## Results

nDCG@10 on 195 held-out test queries and on 500 strict citation queries:

| method | test queries | strict citations |
|---|---|---|
| BM25 (keywords only) | 0.862 | 0.072 |
| embeddings, base model | 0.889 | 0.086 |
| **fine-tuned on questions + citations** | 0.931 | **0.099** |
| hybrid: BM25 + fine-tuned | 0.921 | 0.093 |
| hybrid + cross-encoder reranker | **0.940** | not run |

- **Fine-tuning helps on every test.** The two kinds of training data add up: the model trained on both is the best dense model everywhere.
- **Hybrid search and reranking aren't free wins.** Plain hybrid scores below the fine-tuned model alone, and the reranker only helps on the question test set. The demo still uses hybrid search because keyword matching rescues exact names and acronyms, and the reranker is opt-in since it costs about 3 s per query on CPU.
