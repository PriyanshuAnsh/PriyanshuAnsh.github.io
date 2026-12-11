---
title: "Genesis"
summary: "A civilization simulator where history emerges instead of being scripted."
stack: ["Python", "FastAPI", "YAML"]
weight: 30
period: "2026"
status: "In progress"
group: "Simulations, apps & tools"
---

## What it is

A simulation of a procedurally generated world full of autonomous people, where kingdoms, religions, economies and wars are never scripted: they emerge from the state of the world.

## Why I built it

Most simulations script their big events: "a famine occurs", "a new religion appears". I wanted to see how far you can get by modeling individuals and systems instead, and letting history come out of them.

## How it works

- **World generation:** continents, rivers, mountains, forests, climate, resources and settlements.
- **Citizens** with personalities, memories, relationships, goals and beliefs.
- **Interlocking systems** for the economy, politics, religion, science, military and recorded history, about 10,000 lines of Python in total.
- **Reproducible runs.** Every option can live in a YAML file, and runs can be saved and resumed from snapshots.
- **Watchable.** A FastAPI server streams the world for visualization, and the simulation runs fully without any AI model.
