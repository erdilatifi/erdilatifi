# Erdi Latifi

**AI & Systems Software Engineer building intelligent products and reliable software systems.**

I work at the intersection of applied AI, backend engineering, distributed systems, and full-stack product development. My projects range from AI-powered creative and marketing workflows to evidence-grounded language-model systems, cloud infrastructure experiments, and business software. I care about more than getting a feature to work: I focus on system architecture, data correctness, reliability, and turning complex capabilities into useful products.

[Portfolio](https://erdilatifi.vercel.app/) · [GitHub](https://github.com/erdilatifi)

## Featured engineering work

### [Lumen](https://github.com/erdilatifi/lumen) — AI systems and answer verification

A local-first retrieval-augmented generation (RAG) engine and LLM answer-verification toolkit. Lumen combines dense retrieval with BM25, checks claims against retrieved evidence using a local natural language inference (NLI) model, and supports cited answers and abstention when evidence is insufficient.

The project includes a Rust engine, Python SDK, CLI, OpenAI-compatible proxy, REST and SSE interfaces, an MCP server, a GitHub Action, and evaluation and calibration tooling. Benchmark results, limitations, and known failure modes are documented alongside the project.

**Technologies:** Rust, Python, SQLite, hybrid retrieval, NLI, REST, SSE, MCP

### [TourixAI](https://tourixai.com) — AI-powered marketing automation

An AI marketing platform that brings creative production and social media distribution into one workflow. TourixAI generates complex advertising creatives, multi-slide carousels, and marketing videos; supports editing and refinement; and automates the distribution and publishing of content across social media.

The engineering challenge is broader than generating a single asset: it is about connecting creative generation, editing, and campaign distribution into a cohesive product workflow.

**Focus:** Applied AI, creative generation, image and video workflows, editing, social media publishing, marketing automation

### [BlastRadius](https://github.com/erdilatifi/BlastRadius) — infrastructure resilience and tenant isolation

A Kubernetes-based tool for testing isolation in multi-tenant environments. It injects faults into one tenant and measures whether the impact crosses tenant boundaries, making blast-radius behavior observable.

**Technologies:** Rust, Kubernetes, Chaos Mesh, Helm, Argo CD, Prometheus, React

### [SlotLine](https://github.com/erdilatifi/SlotLine) — transactional correctness

An appointment-booking system that uses PostgreSQL exclusion constraints to enforce non-overlapping reservations at the database level. This protects against double-booking races instead of relying solely on application-level validation.

**Technologies:** NestJS, React, TypeScript, PostgreSQL

### [Distributed Background Computation](https://github.com/erdilatifi/Distributed-Background-Computation) — asynchronous processing

A parallel background-computation pipeline built around distributed task execution, with job progress streamed to clients through Server-Sent Events (SSE) and WebSockets.

**Technologies:** FastAPI, Celery, Redis, Next.js

## Other products and projects

- **[FlotaPlus](https://github.com/erdilatifi/flotaplus)** — Commercial, offline-first Windows desktop software for car-rental operations. After one-time activation, operational data remains in local SQLite; contracts, invoices, reports, backups, and restores work without an internet connection. The public repository contains the application update feed; the application source is proprietary.
- **[DriveWise](https://github.com/erdilatifi/DriveWise)** — Driving-theory exam preparation product spanning a web application, mobile app, and administration panel, with subscription and payment integration.
- **[Flowfoundry](https://github.com/erdilatifi/Project-Management-App)** — Collaborative project-management application with workspace isolation, Kanban workflows, and real-time chat.
- **[FinanceTracker](https://github.com/erdilatifi/FinanceTracker)** — Desktop personal-finance application with budgets, recurring transaction rules, and reporting.
- **[SkyRoute](https://github.com/erdilatifi/SkyRoute)** — Interactive visualization of shortest-path algorithms over an airline route network.
- **[NamifyAI](https://github.com/erdilatifi/NamifyAI)** — AI-assisted business-name generation product with subscription billing.

## Engineering focus

- **AI systems:** RAG, hybrid retrieval, evidence attribution, NLI-based verification, abstention, evaluation, and calibration.
- **AI product engineering:** creative-generation workflows, media editing, product orchestration, and automated content distribution.
- **Backend and data engineering:** API design, transactional workflows, database-enforced invariants, and reliable state transitions.
- **Distributed systems and infrastructure:** background workers, queues, concurrency, Kubernetes, fault isolation, and observability.
- **Product development:** web, mobile, and desktop applications, from architecture and implementation through integrations and delivery.

## Technology toolkit

- **Languages:** TypeScript, JavaScript, Rust, Python, C#, PHP, SQL
- **Frontend and mobile:** React, Next.js, Tailwind CSS, shadcn/ui, TanStack Query, React Native, Expo
- **Backend:** Node.js, NestJS, FastAPI, Celery, .NET
- **Data and messaging:** PostgreSQL, Supabase, Prisma, Redis, MySQL, SQLite
- **Infrastructure and delivery:** Docker, Kubernetes, Helm, Argo CD, Terraform, GitHub Actions, Vercel, Railway
- **Payments and authentication:** Stripe, Paddle, Clerk, Supabase Auth

## Licensing

Licensing varies by project:

- [Lumen](https://github.com/erdilatifi/lumen) is licensed under Apache-2.0.
- FlotaPlus is commercial, proprietary software. Its public repository publishes update metadata, not application source code.
- My other source-available repositories use the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/). They can be read, studied, and experimented with; commercial use requires my written permission.
