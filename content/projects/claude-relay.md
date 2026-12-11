---
title: "claude-relay"
summary: "Let your Claude Code session ask questions of a teammate's Claude on another machine."
stack: ["Python (standard library only)", "MCP", "Git"]
weight: 22
period: "2026"
group: "AI & developer tools"
---

## What it is

A tool that lets one developer's Claude Code session ask questions of a teammate's Claude Code, which answers using the teammate's codebase, without anyone copying questions and answers back and forth.

## Why I built it

When your code depends on someone else's codebase, your AI assistant can't see it, so you end up relaying questions by hand: ask a teammate, wait, paste the answer back. I wanted the two assistants to talk to each other directly.

## How it works

- **No direct connection.** The machines never connect to each other. Both read and write a shared mailbox: a private git repo or a synced folder.
- **Remote side answers read-only**, with its own Claude Code login and its real codebase. Nobody needs to be at that machine.
- **MCP tools** for the asking side: `list_agents`, `ask` (waits up to 240 seconds, otherwise returns an id), `get_answer`, and tools to share drafts and context.
- **One file**, `relay.py`, using only the Python standard library, so there's nothing to install.
