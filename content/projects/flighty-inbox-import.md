---
title: "Flighty Inbox Importer"
summary: "Finds old flight tickets in Gmail and forwards the approved ones to Flighty."
stack: ["Python", "Gmail API", "Google OAuth"]
weight: 35
period: "2026"
group: "Simulations, apps & tools"
---

## What it is

A script that searches an entire Gmail history for airline tickets, writes a review report, and forwards only the messages you approve to the flight-tracking app Flighty, so years of past flights appear in your history.

## Why I built it

Flighty has no import API: it accepts forwarded emails and a few flight-log services, and it doesn't support custom CSV files. Finding and forwarding years of ticket emails by hand wasn't realistic.

## How it works

- **Dry run by default.** A normal run only writes a report (message ID, date, sender, subject, score and why it matched) and sends nothing.
- **Deliberate sending.** Forwarding requires three explicit flags, including your Flighty import address, and each run is capped at 20 messages.
- **No duplicates.** Sent message IDs are recorded so nothing is forwarded twice.
