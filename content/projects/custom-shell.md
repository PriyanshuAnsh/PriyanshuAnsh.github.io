---
title: "Custom Shell"
summary: "A Unix shell written from scratch in C."
stack: ["C", "POSIX (fork / execvp)", "Clang"]
weight: 13
repo: "https://github.com/PriyanshuAnsh/Shell"
period: "2026"
group: "Backend & infrastructure"
---

## What it is

A small interactive Unix shell: it reads a command, runs it, and waits for it to finish.

## Why I built it

Every developer uses a shell all day, but few know what happens between pressing Enter and a program starting. Writing one in C is the most direct way to learn processes, `fork`, `exec` and how built-in commands differ from programs.

## How it works

- Reads and parses each command line into a program and arguments.
- Starts programs by forking a child process and replacing it with `execvp`, then waits for it in the parent.
- Built-in commands such as `cd` and `exit` run inside the shell process itself, since a child process can't change the shell's directory or end it.
