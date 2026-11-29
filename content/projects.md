---
title: "Projects"
date: 2026-11-29
layout: about
---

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
