# Tubagus Dafa Izza Fariz

Computer Engineering undergraduate at **Universitas Indonesia (DTE FTUI)** building **Python LLM/RAG chatbots**, **TypeScript/FastAPI backend systems**, and **AI-in-the-loop web applications** taken end-to-end into production.

[Portfolio (`tebe.dev`)](https://tebe.dev) · [LinkedIn](https://www.linkedin.com/in/tubagusdafa) · [Email](mailto:tubagus.dafa@ui.ac.id) · [Live Production App (`sigap.help`)](https://sigap.help)

---

## Featured Engineering Work

### 1. SIGAP — AI-in-the-Loop Civic Complaint Platform
**Role:** Backend & Integration Lead (Team of 3 · 70/77 merged PRs · 223/241 commits) · **Live:** [sigap.help](https://sigap.help) *(private team repository; architecture walkthrough available on request)*

Production web platform for Jakarta civic complaints where hybrid AI agents draft structured triage tickets enriched with live environmental context so human administrators validate, edit, and route them to field officers (*"AI recommends; people decide"*).

- **AI-in-the-Loop Triage Worker:** Durable PostgreSQL job queue running under a restricted DB role (`sigap_agent`) combining **Kimi LLM/vision** and a calibrated decision model (**Jev**), with pre-LLM PII scrubbing, PostGIS duplicate clustering, and `< 0.65` confidence routing to human review.
- **REST/WebSocket API & System Integration:** **42 Fastify endpoints** across **20 PostgreSQL + PostGIS tables**, 4-role RBAC (`resident`, `admin`, `officer`, `developer`), OpenAPI specification + **13 ADRs**, emergency bypass alerts, live **BMKG weather** & **TomTom traffic** feeds, and EXIF-stripped uploads with HMAC-SHA256 signed URLs (`19 ms` median / `43 ms` p95 submission).
- **Testing, CI/CD & Troubleshooting:** **476 automated tests** (Vitest unit + PostgreSQL integration + Playwright E2E) gating every merge; **68/69 green deploys** on a Linux VPS (Docker Compose, Caddy TLS, GitHub Actions); cut database-restart recovery from `120 s+` to `1.6 s`.

---

### 2. TARS & Local AI Assistant Suite
**Role:** Solo Developer · **Repos:** [`tars`](https://github.com/tubagusdafa/tars) · [`razorbill`](https://github.com/tubagusdafa/razorbill) · [`srat`](https://github.com/tubagusdafa/srat) · [`BMO`](https://github.com/tubagusdafa/BMO)

Personal Python conversational AI suite iteratively refactored across four prototypes into modular chat, offline voice, search, and tool-calling components.

- **[`tars`](https://github.com/tubagusdafa/tars):** Streaming OpenAI-SDK CLI chatbot (Kimi K3) with strict turn-completion validation, interactive `Ctrl+G` mid-stream cancellation + `/retry`, atomic JSON history with corrupt-file `.bak` recovery, troubleshooting runbooks, and opt-in offline Apple Silicon **`mlx-whisper`** STT (`0.96 s` repeat transcription on a 5 s clip with networking blocked), verified by **26 unit tests** across chat, terminal PTY, and voice paths.
- **[`razorbill`](https://github.com/tubagusdafa/razorbill):** FastAPI REST API + SQLAlchemy/SQLite + WebSocket state server (`openwakeword` ONNX, `faster-whisper`) connected to a React 19 / TypeScript dashboard.
- **[`srat`](https://github.com/tubagusdafa/srat) & [`BMO`](https://github.com/tubagusdafa/BMO):** Refactored `core/{brain,memory,persona,tools}` architecture with async **SQLite FTS5** full-text transcript search (`aiosqlite`) and local **Ollama / Qwen3.5** desktop tool calling.

---

### 3. Rimula Agents (FormulaPilot) — Top 10 / 78 Teams, UI Hackathon Incubate 2026
**Role:** Frontend Core, Pitch & QA (Team of 4) · **Repo:** [`davidalexander24/rimula-agents`](https://github.com/davidalexander24/rimula-agents)

24-hour skincare formulation R&D AI co-pilot pairing Gaussian-process Bayesian optimization, regulatory/halal guardrails, **citation-backed semantic RAG (`bge-m3` over Europe PMC)**, and an on-prem **`Qwen3-30B-A3B`** orchestrator with deterministic numeric validation and expert sign-off.

- Aligned client and FastAPI server via an API-to-UI contract and built the React/TypeScript (TanStack Query) workspace with an acknowledgement-gated decision flow to prevent duplicate lab submissions.
- Led release QA to **179 passing `pytest` cases**, **8/8 smoke steps**, and **16/16 acceptance criteria** on live GPU runs, finishing **Top 10 of 78 teams**.

---

### 4. Prime Capital Ledger
**Role:** Backend & Auth Contributor (Team of 4) · **Repo:** [`davidalexander24/Prime-Capital-Ledger`](https://github.com/davidalexander24/Prime-Capital-Ledger) ([My PRs](https://github.com/davidalexander24/Prime-Capital-Ledger/pulls?q=author:tubagusdafa)) · **Live:** [primecapitaledger.site](https://primecapitaledger.site)

Full-stack Next.js/TypeScript equity portfolio tracker backed by Neon PostgreSQL (Prisma), Upstash Redis caching, and live multi-currency market quotes (`yahoo-finance2`).

- Built the server-side **PDF brokerage statement parser** (`unpdf`), Google OAuth + credentials auth, and initial Prisma/Redis valuation prototype across 3 merged PRs on an 8-model schema; wired live PostgreSQL dashboard queries and fixed pricing/parsing bugs.

---

## Selected Additional Systems

| Project | Role | Stack | Link |
|---|---|---|---|
| **AegisFlight** | Batch Analytics, MLlib & Benchmark Lead | Python, Apache Kafka, Spark SQL/MLlib, HDFS, HBase, Streamlit, PyDeck | [`mrshlaf/aegisflight`](https://github.com/mrshlaf/aegisflight) |
| **PT. Idzhar Dwi Karya** | Frontend Web Developer (Team of 2) | Next.js, React, TypeScript, Tailwind CSS (production B2B site) | [idkintegrator.co.id](https://www.idkintegrator.co.id) |
| **CoolMesh RTOS** | Network Integration & Acceptance | Dual ESP32 FreeRTOS, `painlessMesh`, BLE, HTTPS Flask Dashboard | [`Ferdyano01/IOT15-CoolMesh`](https://github.com/Ferdyano01/IOT15-CoolMesh) |
| **Personal Portfolio (`tebe.dev`)** | Solo Developer | Next.js 16, Prisma 7, Neon PostgreSQL, NextAuth, Vercel Blob | [`tubagusdafa/portfolio`](https://github.com/tubagusdafa/portfolio) · [tebe.dev](https://tebe.dev) |

---

## Core Technical Stack

- **Languages:** Python, TypeScript, JavaScript, SQL, Java, C, HTML/CSS
- **AI, Chatbots & RAG:** OpenAI Python SDK, Kimi, Ollama / Qwen3, `bge-m3` Semantic RAG, Human-in-the-Loop Workflows, Output Validation, `mlx-whisper` / `faster-whisper` STT
- **Backend & Integration:** FastAPI, Fastify, Express, Flask, REST APIs, WebSockets, OpenAPI, Next.js, React, TanStack Query, Zod, OAuth / RBAC
- **Databases & Data Pipelines:** PostgreSQL (Prisma, PostGIS, `pgvector`), Redis, SQLite (FTS5), Apache Kafka, Spark, Hadoop, Hive
- **Testing, Docs & DevOps:** Vitest, Playwright E2E, `pytest`, `unittest`, Docker / Compose, Git / GitHub Actions CI/CD, Linux (RH104), Postman, ADRs / OpenAPI
