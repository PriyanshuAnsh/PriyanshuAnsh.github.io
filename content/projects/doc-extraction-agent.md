---
title: "doc-extraction-agent"
summary: "Structured data from messy receipts, with a schema-validated self-correction loop."
stack: ["Python", "LangGraph", "Pydantic", "FastAPI", "Gemini"]
weight: 20
period: "2026"
status: "In progress"
group: "AI & developer tools"
---

## What it is

An agent that extracts structured fields (merchant, line items, subtotal, tax, total) from messy receipt documents, and an evaluation harness that measures how well it does.

## Why I built it

LLMs make extraction look easy, but their output is often subtly wrong: totals that don't add up, missing line items. I wanted an extractor that checks its own work against rules it can't argue with, and an honest way to measure whether each change actually helps.

## How it works

- **Invariants as code.** Pydantic models encode cross-field rules: line items must sum to the subtotal, and subtotal plus tax must equal the total.
- **Self-correction loop.** Built with LangGraph. When a check fails, the specific failure becomes feedback for the next extraction attempt, instead of a generic "try again".
- **Eval first.** The evaluation harness was built before the agent, so there's a baseline to compare against rather than a demo that only looks good.
- Runs fully offline on a deterministic mock model, and switches to Gemini when given an API key.

The evaluation so far uses the mock model on synthetic data, so I don't quote accuracy numbers yet.
