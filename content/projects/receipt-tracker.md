---
title: "Smart Receipt Tracker"
summary: "Photograph a receipt; OCR and an LLM turn it into categorized spending."
stack: ["Python", "FastAPI", "React", "TypeScript", "PostgreSQL", "AWS Textract", "Amazon Bedrock", "S3", "CloudFront", "EC2", "RDS"]
weight: 11
period: "2026"
group: "Backend & infrastructure"
---

## What it is

A full-stack app: snap a photo of a receipt, AWS Textract extracts the text, Claude on Amazon Bedrock pulls out the merchant, total, date, tax, line items and category, and the app shows a breakdown of your spending.

## Why I built it

I wanted to learn how to deploy a real application on AWS, without paying for cloud services every time I ran it during development. So the codebase is built to run entirely locally on mocks, then switch to the real AWS services with nothing but environment variables.

## How it works

| Layer | Local development | AWS production |
|---|---|---|
| Frontend | Vite + React | S3 + CloudFront |
| Backend | FastAPI | EC2 + Docker behind an ALB |
| Database | Postgres in Docker Compose | RDS Postgres in private subnets |
| Storage | Local filesystem | S3 with presigned URLs |
| OCR | Deterministic mock | AWS Textract |
| Extraction | Regex parser | Bedrock (Claude) |

Authentication uses JWTs, structured so it can move to Cognito later.
