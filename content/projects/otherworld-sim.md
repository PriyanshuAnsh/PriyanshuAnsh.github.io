---
title: "Otherworld Sim"
summary: "A playable command-line RPG set in an original world."
stack: ["Python (standard library only)"]
weight: 31
period: "2026"
group: "Simulations, apps & tools"
---

## What it is

A text RPG you play in the terminal: create a character, choose an origin, explore a persistent map of nine regions, learn skills and fight turn-based battles.

## Why I built it

A game is a fun way to practice state management, persistence and rules that have to stay consistent, and it was a chance to see how an AI model could add content to a game without being able to break it.

## How it works

- Commands such as `move`, `explore`, `map`, `rest`, `attack`, `skill` and `guard` drive the game; progress persists between sessions.
- **AI content within limits.** Optional AI-generated skills and events are validated against numeric bounds before they enter the game, and the model can only produce data, never run code.
- No third-party dependencies: Python 3.9+ is all it needs.
