---
title: "NotifyHub"
summary: "A fault-tolerant notification platform built on the transactional outbox pattern."
stack: ["Java", "Spring Boot", "RabbitMQ", "PostgreSQL", "Server-Sent Events", "React", "Docker Compose", "GitHub Actions"]
weight: 6
repo: "https://github.com/PriyanshuAnsh/NotifyHub"
period: "2026"
featured: true
---

## What it is

NotifyHub is a central notification service. Other services hand it a notification intent once, and NotifyHub takes care of delivering it (in-app in real time, or by email), retrying failures, and showing where each notification is in the pipeline.

## Why I built it

When notification logic lives inside business code, a slow email provider or a dropped client connection can stall or break the workflow that triggered it, and failures are hard to see or recover from. I wanted to build the decoupled version properly: reliability over immediacy, with every delivery traceable.

## How it works

- **Transactional outbox.** A notification is written to the database in the same transaction as the request, so it can never be lost between "saved" and "sent".
- **RabbitMQ as transport only.** Delivery tasks flow through RabbitMQ, but the database stays the source of truth; the queue never holds state that matters.
- **Failure handling.** Bounded retries, then a dead-letter queue for anything that keeps failing.
- **Channels.** Server-Sent Events push in-app notifications to connected users when they're online; HTML email templates cover the rest.
- **Visibility.** A React client shows each notification's state as it moves through the pipeline.
- Runs locally with Docker Compose (Postgres, RabbitMQ, backend) and has CI on GitHub Actions.
