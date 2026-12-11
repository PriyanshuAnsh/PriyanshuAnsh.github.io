---
title: "mvGPT"
summary: "A minimum viable GPT: a decoder-only transformer you can read end to end."
stack: ["Python", "PyTorch", "uv"]
weight: 25
period: "2026"
status: "In progress"
group: "AI & developer tools"
---

## What it is

A small GPT-style language model, written so the whole thing can be read in one sitting.

## Why I built it

I use large language models every day. I wanted to understand what's actually inside one, line by line, rather than through diagrams.

## How it works

- A decoder-only transformer with hand-written causal self-attention: separate query, key, value and output projections, split across attention heads.
- The default configuration has 6 layers, 6 heads, a 384-dimensional embedding and a 256-token context window.

Still in progress: the model is written, training is next.
