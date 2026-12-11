---
title: "Repo Archaeologist"
summary: "Investigate a GitHub repository: dependencies, hotspots and how it changed."
stack: ["TypeScript", "React", "TypeScript compiler API", "GitHub API"]
weight: 23
period: "2026"
group: "AI & developer tools"
---

## What it is

A workspace for understanding an unfamiliar TypeScript repository: point it at a public GitHub repo and explore how the code fits together and where it changes most.

## Why I built it

Joining an unfamiliar codebase usually means reading files at random until the structure makes sense. I wanted a tool that shows the structure directly: what depends on what, and which files carry the most risk.

## How it works

- **Real parsing.** Source is parsed with the TypeScript compiler API, not regular expressions, and imports are resolved to show each file's transitive dependents.
- **Hotspots.** Files are ranked by how often they change combined with how complex they are.
- **History.** Compare historical snapshots of the repository.
- **Respectful of limits.** GitHub requests are cached for five minutes, and errors never replace the last successful analysis.
