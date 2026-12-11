---
title: "ScopeGuard"
summary: "A scope-creep workspace for agencies: turn extra client requests into change proposals."
stack: ["TypeScript", "React 19", "Cloudflare Workers", "Ollama"]
weight: 24
period: "2026"
group: "AI & developer tools"
---

## What it is

A project-scope workspace for agencies and independent studios. Compare what a client is asking for against what was agreed, and turn the extra work into an editable change proposal.

## Why I built it

Scope creep is one of the most common ways small studios lose money: small requests pile up and nobody prices them. I wanted a tool that puts the evidence (the original request next to the agreed deliverables) in front of you before you decide.

## How it works

- **Dashboard** with project budgets and running scope-change totals.
- **Evidence review** that shows each request next to a snapshot of the agreed baseline.
- **Humans decide.** Estimates and include/reopen decisions are always made by a person; proposals stay drafts until approved.
- **Local AI.** Conversation analysis can run on a local model through Ollama.
- Local persistence with JSON export and validated backup import, plus keyboard accessibility and reduced-motion support.
