---
title: "InvestiPet"
summary: "A paper-trading game that teaches healthy financial habits. Team project."
stack: ["Python", "FastAPI", "SQLite", "Next.js", "Tailwind CSS", "Docker"]
weight: 32
period: "2026"
status: "Team of 4"
group: "Simulations, apps & tools"
---

## What it is

A paper-trading game: users trade with virtual money alongside a virtual pet that levels up as they build good financial habits.

## Why we built it

Investing is intimidating to start with real money. A game with no real money at stake and a pet that rewards good habits makes it easier to learn. Built with a team of four.

## How it works

- **Monorepo:** a FastAPI + SQLite API and a Next.js + Tailwind web app, with Docker Compose stacks for development and production.
- **Production hardening:** refresh-token expiry and rotation, configurable CORS and trusted hosts, optional HTTPS redirect, GZip compression, and a request ID on every response.
