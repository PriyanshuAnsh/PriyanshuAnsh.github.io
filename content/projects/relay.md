---
title: "Relay"
summary: "Human data operations for AI agent training data: collection, labeling, review and delivery."
stack: ["TypeScript", "Docker", "OIDC"]
weight: 21
repo: "https://github.com/PriyanshuAnsh/relay"
period: "2026"
group: "AI & developer tools"
---

## What it is

Relay is a working application for running human data projects behind multi-step AI agent tasks: setting up a collection project, assigning work to labeling vendors, labeling each step of an agent trajectory, reviewing the work, and exporting an approved dataset.

## Why I built it

Training data for agents is produced through long chains of human work, and that work is usually tracked across spreadsheets and chat threads. I wanted one system where every item has a clear owner and status from import to delivery, with quality visible along the way.

## How it works

- **Projects** with instructions, task types, targets, deadlines and vendor assignment.
- **Vendor directory** with specialties, region, capacity and quality metrics derived from review outcomes.
- **Labeling workbench.** Validated JSON trajectory imports and step-by-step labeling.
- **Workflow:** claim, submit, review, return, revise, approve and export.
- **Secure by default.** The production configuration refuses to start without an OIDC identity provider and never enables development login. A separate local demo runs on synthetic data, bound to loopback only.
