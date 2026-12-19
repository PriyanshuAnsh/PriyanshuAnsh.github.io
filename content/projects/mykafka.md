---
title: "MyKafka"
summary: "A distributed message broker built from scratch to learn how Kafka works inside."
stack: ["Java", "Apache ZooKeeper", "TCP sockets", "ByteBuffer serialization", "Maven"]
weight: 6
repo: "https://github.com/PriyanshuAnsh/MyKafka"
period: "Jul \u2013 Aug 2026"
featured: true
---

## What it is

MyKafka is a small distributed message broker in Java that reimplements Kafka's core mechanics: topics split into partitions, producers and consumers, replication between brokers, and cluster coordination through ZooKeeper.

## Why I built it

I'd used Kafka as a black box. I wanted to understand what it actually does underneath: how a partition is stored, how brokers agree on who leads, and what replication costs. The fastest way to learn that was to build one.

## How it works

- **Brokers, producers and consumers** (`SimpleKafkaBroker`, `SimpleKafkaProducer`, `SimpleKafkaConsumer`) talk over a custom binary protocol serialized with `ByteBuffer`.
- **Partitioned topics.** Each partition is an append-only log with a fixed-width offset index, so a consumer can seek to an offset without scanning the log.
- **Replication.** Each partition has a leader and followers; followers replicate from the leader.
- **Coordination.** Broker membership and partition metadata live in ZooKeeper. Brokers register through ephemeral nodes, so a crashed broker disappears from the cluster automatically.
