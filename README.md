# DMARC Warden

Multi-tenant **DMARC and email-security reporting** product: it ingests reports from mailboxes, parses standard XML and related formats, and presents **dashboards, domain management, and subscription billing** for organizations that need continuous visibility into authentication and alignment failures.

Built and maintained as part of real-world infrastructure and production environments.

> Public overview repository. Source code and production infrastructure are private.

## What it does

- **Fetches reports via IMAP** from configured mailboxes and processes them asynchronously.
- Parses **DMARC aggregate (1.0)**, **forensic**, **BIMI**, and **TLS-RPT** report types (as stated in the private product README).
- Enforces **role-based access** (superadmin, admin, end user) with granular permissions.
- Supports **subscription plans** (e.g. free vs premium) with domain limits and retention policies; integrates **Stripe** for payments.
- Offers an **interactive dashboard** with charts (Recharts) for trends and breakdowns.
- Handles **domain verification** via DNS TXT records or manual assignment flows.
- Provides **multi-language** UI strings (English, Spanish, French, German, Portuguese) via i18next.
- Runs **background workers** (separate processes for aggregate vs forensic pipelines) backed by a job queue.
- Ships **Docker Compose** and Nginx-oriented deployment scripts for self-hosted style setups (details remain private).

## Why it exists

DMARC reporting at scale is noisy and easy to mishandle. Teams need a **structured product** that normalizes reports, enforces tenancy and billing, and surfaces actionable analytics instead of raw XML inboxes.

## Key Features

- IMAP ingestion with queue-based processing.
- Multi-format security report parsing and storage.
- JWT authentication with refresh tokens; OAuth 2.0 support described in private stack docs.
- PostgreSQL persistence; Redis with **BullMQ** for queues.
- Stripe-backed subscription lifecycle.
- Containerized deployment story with documented scripts in the private repository (not reproduced here).

## Architecture Overview

- **API / Backend** — NestJS, TypeScript, TypeORM, modular domains (auth, users, domains, reports, subscriptions, IMAP, queue, parsers).
- **Web** — React, TypeScript, Vite; charting with Recharts.
- **Workers** — Node workers for aggregate and forensic processing (invoked via package scripts in the private backend).
- **Data layer** — PostgreSQL; Redis for queues.
- **Edge / reverse proxy** — Nginx in the documented compose topology.
- **Payments** — Stripe server integration and webhooks (implementation private).

## Architecture Diagram

Ingestion to UI and billing (conceptual; no mailbox or host identifiers).

![Architecture Diagram](./assets/architecture.svg)

## Tech Stack

- **Backend:** Node.js 18+, TypeScript, NestJS, TypeORM, BullMQ, JWT, OAuth 2.0.
- **Frontend:** React, TypeScript, Vite, Recharts, i18next.
- **Data:** PostgreSQL 14+; Redis 7+.
- **Payments:** Stripe.
- **Deployment:** Docker Compose, Nginx (per private documentation).

## Current Status

**Stable production usage.**

Used in production to process **thousands of DMARC reports** across **hundreds of domains** (aggregate figures only—no tenant names, customer identities, or real domain lists are published here). The stack remains private; this page does not document hosts, credentials, or runbooks.

## Screenshots / Demo

<!--
Add screenshots or GIFs here:
![Demo](./assets/demo.gif)
-->

## Notes

This repository is a public overview only. The source code, deployment ports, default credentials, example `.env` values, and internal URLs from private READMEs are **not** included. Do not treat this page as an installation guide.

## Contact

LinkedIn:  
https://www.linkedin.com/in/joel-domenech/
