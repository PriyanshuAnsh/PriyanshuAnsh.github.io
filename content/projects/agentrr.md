---
title: "agentrr"
summary: "A record/replay debugger for AI coding agents: rr for Claude Code."
stack: ["Java 21", "Virtual threads", "JDK HttpServer", "Jackson", "Maven"]
weight: 5
repo: "https://github.com/PriyanshuAnsh/agentrr"
period: "Nov 2026"
featured: true
---

## What it is

agentrr records an AI coding agent's run (every model request, every streamed response, and a snapshot of the workspace at each turn) so the run can be **replayed offline, diffed and bisected** like a failing test.

## Why I built it

Agent runs are long, they cost money, and they never repeat the same way twice. When an agent breaks something on turn 37 of 60, it's hard to answer basic questions: which turn did the damage and what did the model see then? Is it reproducible, or did the model just sample differently? After a model upgrade or a prompt change, where exactly did behavior change? I wanted to turn a run into an artifact you can actually debug.

## How it works

- **Recording proxy.** A streaming HTTP proxy built on JDK HttpServer and virtual threads sits between the agent and the model API. It tees server-sent-event chunks to the agent while recording each chunk with its timing.
- **Workspace snapshots.** At every model turn the workspace is snapshotted into a SHA-256 content-addressed store, so identical files are stored once.
- **Replay matcher.** Replays match requests in exact, fuzzy or live mode over normalized request bodies, so a replay running in a different directory still matches its recording.
- **Bisect.** `bisect` walks the recorded workspace states to find the exact turn that broke a test suite.
- **Cost view.** Per-run token and cost reporting; models without a known price show a dash instead of a guess.

Validated on real Claude Code runs, with a fully offline end-to-end demo against a scripted mock API.
