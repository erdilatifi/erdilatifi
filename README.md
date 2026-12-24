# Erdi Latifi

**Full-stack and systems software engineer building reliable products end to end.**

I work across application architecture, backend services, data layers, infrastructure, and user interfaces. My strongest interest is in the parts of software where correctness matters: transactional workflows, tenant isolation, distributed job execution, offline-first systems, and trustworthy AI pipelines. I care about measurable behavior, clear failure modes, and systems that remain understandable under load.

 [GitHub](https://github.com/erdilatifi)

## Selected work

| Project | Engineering focus | Technologies |
| --- | --- | --- |
| [Lumen](https://github.com/erdilatifi/lumen) | Local-first RAG engine and LLM answer-verification toolkit. Combines dense and BM25 retrieval, sentence-level evidence checking with a local NLI model, cited answers, and abstention paths. Includes a Rust engine, Python SDK, CLI, OpenAI-compatible proxy, REST/SSE and MCP interfaces, GitHub Action, and evaluation/calibration tooling. Its benchmark results and known failure modes are documented in a claims ledger. | Rust, Python, SQLite, hybrid retrieval, NLI, REST, SSE, MCP |
| [BlastRadius](https://github.com/erdilatifi/BlastRadius) | Tests tenant isolation in multi-tenant Kubernetes by injecting faults into one tenant and measuring the impact on other tenants. Focuses on blast-radius boundaries and observable failure behavior. | Rust, Kubernetes, Chaos Mesh, Helm, Argo CD, Prometheus, React |
| [SlotLine](https://github.com/erdilatifi/SlotLine) | Appointment booking system where PostgreSQL exclusion constraints enforce non-overlapping reservations at the database layer, preventing double-booking races rather than relying on application-level checks alone. | NestJS, React, TypeScript, PostgreSQL |
| [Distributed Background Computation](https://github.com/erdilatifi/Distributed-Background-Computation) | Parallel background-computation pipeline with distributed task execution and live job progress streamed to clients over SSE and WebSockets. | FastAPI, Celery, Redis, Next.js |
| [FlotaPlus](https://github.com/erdilatifi/flotaplus) | Commercial, offline-first Windows desktop software for car-rental operations. After one-time activation, operational data stays in local SQLite; contracts, invoices, reports, backups, and restores work without an internet connection. The public repository contains the application update feed; the application source is proprietary. | Windows desktop, SQLite |
| [TourixAI](https://tourixai.com) | AI-powered, end-to-end marketing automation platform. Turns campaign ideas into social advertising content by generating complex ad creatives, multi-slide carousels, and marketing videos; supports creative editing and automates distribution and publishing across social media. It brings content production and campaign distribution together in one workflow. | AI content generation, image and video workflows, creative editing, social media publishing and automation |
| [DriveWise](https://github.com/erdilatifi/DriveWise) | Driving-theory exam preparation product spanning a web application, mobile app, and administration panel, with subscription/payment integration. | Next.js, Expo, Supabase, Paddle |
| [Flowfoundry](https://github.com/erdilatifi/Project-Management-App) | Collaborative project-management app with workspace isolation, Kanban workflows, and real-time chat. | Next.js, Supabase, TypeScript |
| [FinanceTracker](https://github.com/erdilatifi/FinanceTracker) | Desktop personal-finance application with budgets, recurring transaction rules, and reporting. | C#, WPF, .NET 8, EF Core, SQLite |
| [SkyRoute](https://github.com/erdilatifi/SkyRoute) | Interactive visualization tool for shortest-path algorithms over an airline route network. | Next.js, TypeScript, D3 |
| [NamifyAI](https://github.com/erdilatifi/NamifyAI) | AI-assisted business-name generation product with subscription billing. | Next.js, Prisma, OpenAI, Stripe |

## Engineering focus

- **Data correctness:** transactional workflows, database-enforced invariants, tenant boundaries, and reliable state transitions.
- **Distributed systems:** background workers, queues, concurrency, progress streaming, retries, and operational visibility.
- **AI systems:** retrieval-augmented generation, hybrid search, evidence attribution, NLI-based verification, evaluation, and calibration.
- **Product delivery:** web, mobile, and desktop applications; API design; authentication; payments; deployment and observability.

## Tools

- **Languages:** TypeScript, JavaScript, Rust, Python, C#, PHP, SQL
- **Frontend:** React, Next.js, Tailwind CSS, shadcn/ui, TanStack Query, React Native, Expo
- **Backend:** Node.js, NestJS, FastAPI, Celery, .NET
- **Data:** PostgreSQL, Supabase, Prisma, Redis, MySQL, SQLite
- **Infrastructure:** Docker, Kubernetes, Helm, Argo CD, Terraform, GitHub Actions, Vercel, Railway
- **Payments and auth:** Stripe, Paddle, Clerk, Supabase Auth

## Licensing

Licensing is project-specific:

- [Lumen](https://github.com/erdilatifi/lumen) is licensed under Apache-2.0.
- FlotaPlus is commercial, proprietary software; its public repository publishes update metadata, not application source code.
- My other source-available repositories use the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/). They can be read, studied, and experimented with; commercial use requires my written permission.
