---
title: "Loan Origination System"
draft: true
summary: "Backend for a consumer-lending platform, from application to funded loan."
stack: ["Python", "FastAPI", "SQLAlchemy 2", "PostgreSQL", "Alembic", "Pydantic v2", "PyJWT", "pytest", "uv"]
weight: 10
period: "2026"
status: "Early stage"
group: "Backend & infrastructure"
---

## What it is

A backend API for the system a bank or lender uses internally to take a personal loan from account and application through to funding, with a configurable workflow in between.

## Why I built it

Lending systems are a good test of backend design: strict rules, money involved, and many steps that must stay consistent. I used it to practice building a service with a clean, strictly layered architecture from the start, instead of letting business logic leak into routes and database code.

## How it works

- **Strict layers.** Router → service interface → repository interface → ORM entity. Each layer depends only on the one below through an interface, so implementations can be swapped or mocked in tests.
- **DTOs at the boundary.** Services return Pydantic schemas, never ORM models, which keeps the API contract separate from the database.
- **First slice done end to end:** staff accounts, with JWT auth, bcrypt hashing, Alembic migrations, pytest and CI.

Early stage: the rest of the lending flow is still being built.
