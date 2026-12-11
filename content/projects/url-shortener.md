---
title: "URL Shortener"
summary: "A Spring Boot URL shortener with Redis caching and load tests."
stack: ["Java", "Spring Boot", "Spring Data JPA", "PostgreSQL", "Redis", "JaCoCo", "k6", "Docker Compose"]
weight: 12
period: "2026"
group: "Backend & infrastructure"
---

## What it is

A URL shortening service: create a short code for a long URL, and resolve the code back to the original.

## Why I built it

A URL shortener is small enough to finish but read-heavy enough to make caching matter. I used it to practice the basics of a production-style Spring service: persistence, a cache in front of the database, test coverage, and load testing.

## How it works

- **Persistence** in PostgreSQL through Spring Data JPA.
- **Caching.** Lookups are cached in Redis with Spring's `@Cacheable`, so popular codes are served without touching the database.
- **Tests.** Controller, service and caching tests, with JaCoCo coverage reports.
- **Load testing** with a k6 script; Postgres and Redis run locally through Docker Compose.
