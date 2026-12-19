---
title: "latscope"
summary: "Zero-instrumentation per-process syscall and TCP latency for Linux, powered by eBPF."
stack: ["Go", "eBPF", "cilium/ebpf (CO-RE)", "C", "Prometheus", "Grafana", "Docker", "GitHub Actions"]
weight: 4
repo: "https://github.com/PriyanshuAnsh/latscope"
period: "Nov 2026"
featured: true
---

## What it is

latscope answers one question about a slow service: **is it waiting on the kernel (syscalls) or on the network (TCP)?** It does that for any process on a Linux host without touching the target's code. A single static Go binary loads its own eBPF programs, aggregates latency histograms inside the kernel, and serves them as Prometheus metrics or a live `top`-style terminal view.

## Why I built it

When something is slow, the first job is figuring out where the time goes, and that usually means adding instrumentation to the app or reaching for a heavyweight profiler. I wanted a tool that works on any process as-is, and I wanted to learn eBPF and the Linux kernel by building something real with them end to end, including measuring what it costs to run.

## How it works

- **In-kernel histograms.** Syscall latency is recorded on `raw_syscalls` tracepoints into log2 histograms in per-CPU BPF maps, so the hot path needs no atomics. Userspace only reads the aggregates.
- **Correct TCP attribution.** Most TCP events fire in softirq context, where the "current" process is whoever got interrupted. latscope records socket ownership only in process context (`connect`, `inet_csk_accept`) and keys RTT, retransmit and handshake events by socket, so they land on the right process.
- **Portable across kernels.** The programs are compiled once with CO-RE and relocated at load time. When GitHub's newer CI kernel changed the layout of the `tcp_retransmit_skb` tracepoint, latscope learned to detect both layouts at load time, so one binary runs on both.
- **Bounded output.** Prometheus series are capped (default 5,000) and overflow folds into an `[other]` bucket, so a busy host can't blow up the metrics backend.
- **Tested against reality.** Integration tests load the real programs and assert latency magnitudes under `tc netem` packet loss.

## Results

- **+41 ns per syscall** with process filtering enabled.
- **Under 0.3% of one CPU core** for the agent while tracing Redis.

Both were measured in Docker's LinuxKit VM on Apple Silicon, not bare metal; the methodology is in the repo.
