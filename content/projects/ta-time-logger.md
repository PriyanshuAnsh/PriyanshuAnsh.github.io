---
title: "TA Time Logger"
summary: "A browser extension that keeps my TA hours log in sync automatically."
stack: ["TypeScript", "Manifest V3 extension", "Google Sheets API"]
weight: 34
period: "2026"
status: "In progress"
group: "Simulations, apps & tools"
---

## What it is

A local-first browser extension that watches for **confirmed** clock-in and clock-out punches in the university's time system and keeps a private Google Sheets log of my teaching assistant hours.

## Why I built it

As a TA I log my hours in two places: the official time clock, and a spreadsheet. Copying punches across by hand is tedious and easy to get wrong. I wanted the spreadsheet to update itself, without the extension ever submitting punches or touching my university login.

## How it works

- **Read-only observer.** It only reacts to punches the time system has already confirmed; it never submits anything or handles credentials.
- **Safe sync.** Each sync finds rows by metadata instead of trusting cached row numbers, verifies previously written cells, and commits data and metadata in one atomic Sheets `batchUpdate`.
- **Honest about gaps.** An unmatched clock-out or a conflicting clock-in is kept for manual reconciliation instead of inventing a missing time.
- Developed against a mock portal with failure cases such as failed and duplicate punches.

In progress: the adapter for the real time system and Google sign-in haven't been verified end to end yet.
