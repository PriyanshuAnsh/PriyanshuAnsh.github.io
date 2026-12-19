---
title: "AI Crowd Simulation (The ARNAV Lab)"
summary: "A village of LLM-driven agents with distinct personalities that talk, decide and move through a disaster, built in Unreal Engine 5 for an NC State research lab."
stack: ["Unreal Engine 5", "C#", "Python", "Ollama", "WebSocket", "SQLite", "Docker"]
weight: 3
period: "Aug – Dec 2026"
demo: "https://youtu.be/SdGP3VslNJU"
featured: true
---

{{< youtube SdGP3VslNJU >}}

## What it is

A crowd simulation where every agent is a villager with its own personality, schedule and memory. About 100 agents run in parallel and talk to each other. Some follow scripted behavior, and others make decisions at runtime using a local language model. When a researcher broadcasts an event such as a hurricane warning, every villager hears it at once, discusses it with the others, and decides what to do and where to go. Researchers watch all of this live and can question any villager about what it believes and why.

I built it with a five-person team as a software engineer for The ARNAV Lab at NC State.

## Why we built it

Dr. Arnav Jhala wanted to study how a colony of AI agents, each with a unique personality, behaves when it meets a disaster: what decisions they make, how they move, and what they say to each other. Real evacuation drills are expensive and can't be rerun. We met with him weekly to pin down the research question, and the goal became a platform where researchers can replay the same storm and see every agent's choices visually.

## How it works

- **Unreal Engine 5 runs the world.** A simulation clock drives the day, and behavior trees handle each villager's schedule and movement. The game owns positions, jobs and resources, and keeps running even if the AI side stops.
- **Python agent harness.** One WebSocket connects the game to the harness, which receives the village state about once a second and routes dialogue and decisions to the model.
- **Tiered behavior.** Agents that are talking, being questioned or making important decisions use the model; the rest follow scripted behavior, which keeps 100 agents affordable.
- **Personality engine.** Each villager gets a profile (name, role, MBTI type, traits, values, background) that shapes both what it says and how it acts.
- **Memory.** After each conversation, villagers store up to three memories and update trust and affinity toward each other, kept in SQLite between sessions.
- **Local model.** Ollama serves a 27B model. Responses are checked against a fixed JSON format and retried once if invalid, and spoken lines always go to the front of the queue.

In a 20-villager benchmark the model served 95% of lines within 2.1 seconds, with 0 of 624 calls failing.
