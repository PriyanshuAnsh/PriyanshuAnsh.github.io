---
title: "Projects"
date: 2026-11-29
layout: about
---

# Featured

## latscope

**Go · eBPF (cilium/ebpf, CO-RE) · Prometheus · Grafana · Docker** · Nov 2026 · [GitHub](https://github.com/PriyanshuAnsh/latscope)

Zero-instrumentation latency observability for Linux. latscope attributes syscall and TCP latency to individual processes with eBPF, answering whether a slow service is blocked in the kernel or on the network without touching its code.

- In-kernel log2 latency histograms in per-CPU BPF maps on `raw_syscalls` tracepoints, so there are no atomics on the hot path.
- TCP events that fire in softirq are attributed correctly: socket ownership is recorded only in process context (`connect`, `inet_csk_accept`) and RTT, retransmit and handshake events are keyed by socket.
- Measured overhead: +41 ns per syscall when filtered, and agent CPU under 0.3% of one core while tracing Redis (benchmarked in a LinuxKit VM; methodology in the repo).
- Cardinality-capped Prometheus exporter, a live `top`-style TUI, and integration tests that assert latency magnitudes under `tc netem` packet loss.

## agentrr

**Java 21 · Virtual Threads · Jackson · Maven** · Nov 2026 · [GitHub](https://github.com/PriyanshuAnsh/agentrr)

A record/replay debugger for AI coding agents, like `rr` for Claude Code. Long, costly, non-deterministic agent runs become artifacts you can replay offline, diff and bisect like a failing test.

- Streaming HTTP proxy on JDK HttpServer and virtual threads that tees SSE chunks with per-chunk timing, while snapshotting the workspace into a SHA-256 content-addressed store at every model turn.
- Replay matcher (exact, fuzzy, live) over normalized request bodies, so a replay in a temp directory still matches a recording made elsewhere.
- `bisect` over workspace states finds the exact turn that broke a test suite. Validated on real Claude Code runs.

## MyKafka

**Java · Apache ZooKeeper · Concurrency · Networking** · Jul – Aug 2026 · [GitHub](https://github.com/PriyanshuAnsh/MyKafka)

A distributed message broker built from scratch to learn Kafka's internals instead of treating it as a black box.

- Topic partitioning with producer and consumer APIs.
- Leader/follower partition replication, with broker membership and partition metadata coordinated through ZooKeeper ephemeral nodes.
- Append-only partition log with a fixed-width offset index and `ByteBuffer`-based wire serialization.

## NotifyHub

**Spring Boot · RabbitMQ · React · Server-Sent Events** · 2026 · [GitHub](https://github.com/PriyanshuAnsh/NotifyHub)

A fault-tolerant notification platform built on the transactional outbox pattern.

- At-least-once delivery through RabbitMQ with bounded retries and dead-letter queues.
- Multi-channel delivery: Server-Sent Events for live in-app alerts and HTML email.
- React console that visualizes each notification's path through the pipeline in real time.

# More projects

Projects marked *code private* are in private repositories.

## Backend & infrastructure

### Loan Origination System
**Python · FastAPI · SQLAlchemy 2 · PostgreSQL · Alembic** · *code private*

Backend for a consumer-lending platform, taking a loan from application to funding. Strict layered architecture (router, service interface, repository interface, entity) so every layer can be swapped or mocked. Early stage: the staff-accounts slice is implemented end to end with JWT auth, migrations, pytest and CI.

### Smart Receipt Tracker
**FastAPI · React · AWS Textract · Amazon Bedrock · PostgreSQL** · *code private*

Snap a receipt and AWS Textract plus Claude on Bedrock extract the merchant, total, tax, line items and category. Runs fully locally on mocks, then switches to real AWS (S3 and CloudFront, EC2 behind an ALB, RDS) through environment variables.

### URL Shortener
**Spring Boot · PostgreSQL · Redis · JaCoCo** · *code private*

URL shortening service with Redis-backed caching of lookups (Spring `@Cacheable`), JPA persistence on Postgres, unit and caching tests, and a load-test script.

### Custom Shell
**C** · [GitHub](https://github.com/PriyanshuAnsh/Shell)

A Unix shell written from scratch, launching programs with `fork`/`execvp` and implementing built-ins such as `cd` and `exit`.

## AI & developer tools

### doc-extraction-agent
**Python · LangGraph · Pydantic · FastAPI · React** · *code private*

Extracts structured fields from messy receipts with a self-correcting loop: Pydantic models encode cross-field invariants (line items sum to subtotal, subtotal plus tax equals total), and a failed check becomes concrete feedback for the next attempt. The eval harness was built before the agent so the baseline is honest. It runs offline on a deterministic mock and switches to Gemini with an API key.

### Relay
**TypeScript · Docker · OIDC** · [GitHub](https://github.com/PriyanshuAnsh/relay)

A human data operations platform for AI agent training data: collection projects, vendor assignment, a step-by-step labeling workbench, review and approval workflows, and approved dataset export. Production mode refuses to start without OIDC identity configuration.

### claude-relay
**Python (standard library only) · MCP** · *code private*

Lets your Claude Code session ask questions of a teammate's Claude on another machine without you relaying them. The machines never connect directly: both read and write a shared git mailbox, and the remote side answers read-only against its own codebase.

### Repo Archaeologist
**TypeScript · React · TypeScript compiler API · GitHub API** · *code private*

Investigates a public GitHub repository: parses source with the TypeScript compiler API, resolves imports to show each file's transitive dependents, ranks hotspots by change frequency and complexity, and compares historical snapshots.

### ScopeGuard
**TypeScript · React 19 · Cloudflare Workers · Ollama** · *code private*

A scope-creep workspace for agencies: compares client requests against agreed deliverables and turns extra work into an editable change proposal. AI analysis runs locally through Ollama, and proposals stay drafts until a human approves them.

### mvGPT
**Python · PyTorch** · *code private* · in progress

A minimum viable GPT: a decoder-only transformer written to be read end to end, with hand-built causal self-attention.

### World Cup Match Predictor
**Python · scikit-learn · Jupyter** · [GitHub](https://github.com/PriyanshuAnsh/fifa-worldcup-predictor)

Predicts international match results (win, draw, loss) from each side's actual starting XI. Player strength comes from EA FC26 ratings, turned into team features (average rating, star power, and goalkeeper, defense, midfield and attack strength), with an evaluation script that compares accuracy and log-loss against baselines.

## Simulations, apps & tools

### Genesis
**Python** · *code private*

A civilization simulator where history emerges instead of being scripted: a procedurally generated world with autonomous citizens who have memories and relationships, plus economy, politics, religion, science, military and history systems (about 10,000 lines of Python).

### Otherworld Sim
**Python (standard library only)** · *code private*

A playable command-line RPG set in an original world, with a persistent map, skill learning and turn-based combat.

### InvestiPet
**FastAPI · SQLite · Next.js · Tailwind · Docker** · *code private* · team of 4

A paper-trading game that teaches healthy financial habits: users trade with a virtual pet that levels up as they learn.

### Job Application Tracker
**React 19 · TypeScript · Vite · Node/Express** · [GitHub](https://github.com/PriyanshuAnsh/job-application-management)

A J.A.R.V.I.S.-themed tracker for job applications, with pipeline status visualization and outcome management.

### TA Time Logger
**TypeScript · Chrome/Brave extension (Manifest V3)** · *code private* · in progress

A local-first browser extension that watches confirmed time-clock punches and keeps a private Google Sheets log of TA hours. It never submits punches or handles university credentials.

### Flighty Inbox Importer
**Python · Gmail API** · *code private*

Searches a full Gmail history for airline tickets, writes a metadata-only review report, and forwards only the messages you approve to the flight-tracking app Flighty.
