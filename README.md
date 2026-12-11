# AI Business Growth OS

An AI-powered business growth governance and operations suite. It works as an autonomous **AI Executive Board**: it coordinates growth engines, analyzes business performance, resolves conflicts between agents, and supports corporate decision-making.

![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini%20API-4285F4?style=flat-square&logo=googlegemini&logoColor=white)

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Running Tests](#running-tests)

---

## Features

### Executive AI Board and Governance

- **Autonomous debates:** coordinates all growth engines into structured debates to reach a consensus.
- **CEO morning briefings:** generates summaries of business health, growth, and risks.
- **Decision simulator:** projects the financial and operational impact of hypothetical business actions.
- **Drill-down KPI tree:** evaluates organizational health hierarchically, such as growth performance and customer success metrics.

### Growth and Evolution Engines

| Engine | What it does |
| --- | --- |
| Strategy | Identifies market positioning, SWOT matrices, competitor threats, and pricing plans |
| Marketing | Computes target audiences, channel rankings, and content campaigns |
| Lead Intelligence | Scores acquisition lists and defines lead scoring parameters |
| Sales | Measures deal health, builds negotiation playbooks, and forecasts pipelines |
| Analytics and Evolution | Captures immutable performance snapshots and manages the historical intelligence timeline |
| Customer Success and Value Realization | Tracks renewal confidence, churn risks, goal outcomes, and ROI delivery |

### Discovery and Knowledge Layers

- **Coverage and missing-information engine:** finds gaps in company information and guides targeted surveys.
- **Vector ingestion (RAG):** integrates a ChromaDB provider to build vector-embedded knowledge stores for semantic querying.

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Frontend | Next.js 16 (Turbopack), Tailwind CSS, Lucide icons, Recharts |
| Backend | Node.js, Express, TypeScript, LangGraph-style StateGraphs |
| Database and ORM | PostgreSQL, Prisma ORM |
| AI core | Gemini API via the Google Vertex SDK and Gemini provider |

---

## Repository Structure

```text
├── app/                  # Next.js App Router (client dashboard and workspaces)
├── components/           # Reusable UI widgets, layout wrappers, and charts
├── backend/              # Node.js + Express backend service
│   ├── src/
│   │   ├── controllers/  # API route request handlers
│   │   ├── database/     # Prisma client provider
│   │   ├── engines/      # Pluggable executive representatives
│   │   ├── middleware/   # Express auth and error handlers
│   │   ├── routes/       # Express route mounts
│   │   └── services/     # StateGraph engines and workflows
│   └── prisma/           # Database schemas and migration files
├── ai/                   # AI provider integrations and response schema parser
└── shared/               # Shared type definitions
```

---

## Getting Started

### Prerequisites

- Node.js 18 or later
- A PostgreSQL database instance

### 1. Backend

```bash
cd backend
cp .env.example .env   # set PORT, DATABASE_URL, and your Gemini API keys
npm install
npm run prisma:generate
npm run prisma:migrate
npm run dev
```

The backend runs on `http://localhost:5000`.

### 2. Frontend

From the project root:

```bash
npm install
npm run dev
```

The client runs on `http://localhost:3000`. Requests to `/api/*` are proxied to the Express backend on port 5000.

---

## Running Tests

The repository includes integration tests for the agent workflows.

Run the full Executive Board suite:

```bash
cd backend
npx ts-node src/services/growth/executive-board.test.ts
```

Run individual engine tests:

```bash
npx ts-node src/services/growth/customer-success.test.ts
npx ts-node src/services/growth/strategy.test.ts
```