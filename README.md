# SmartRupee — AI Personal Finance, Receipt OCR & Expense Intelligence Platform

SmartRupee is a full-stack personal finance and expense management platform built with React, Node.js, Express, MongoDB, multimodal Vision AI, LLM function calling, and OpenTelemetry observability. Designed around Indian Rupees (`₹` INR) and UPI workflows, it unifies personal budgeting, receipt scanning, multi-period cash-flow analytics, savings goal forecasting, subscription tracking, and group bill splitting in one application.

---

## Key Features

### 1. Core Finance & Budgeting
- **Secure Authentication:** JWT-based stateless authentication with `bcrypt` password hashing and per-user data isolation (`server/middleware/authMiddleware.js`).
- **Dashboard & Transactions:** Full CRUD management for income and expense entries (`Transactions`), real-time balance/income/expense summaries, and recent 7-day bar chart visualization (`Recharts`).
- **Monthly Budget Tracking:** Configurable monthly spending limits with live utilization tracking and overspending indicators.
- **Multi-Format Exports:** One-click client-side export of filtered financial records to **CSV**, **Excel (`.xls`)**, and formatted printable **PDF financial statements** (`client/src/utils/exporter.js`).

### 2. AI Automation & Intelligence
- **FinAI Assistant (LLM Function Calling):** Conversational finance assistant (`POST /api/ai-chat`) powered by OpenAI (`gpt-4o-mini` by default) with **5 tool-calling actions**:
  - `get_financial_summary` — computes income, expenses, net balance, and category breakdown (`this_month`, `last_month`, `all_time`).
  - `get_budget_status` — evaluates monthly budget limit, spent amount, and remaining headroom.
  - `create_transaction` — logs income or expenses directly to MongoDB from conversational prompts.
  - `get_recent_transactions` — retrieves recent ledger entries.
  - `get_split_groups_summary` — summarizes shared groups and total group expenses.
- **Multimodal Receipt & Invoice OCR:** Drag-and-drop or upload receipt images/PDFs (up to 10 MB client-side) via `ReceiptScannerModal` (`POST /api/receipts/scan`). Uses **Gemini 1.5 Flash Vision** as the primary engine with automatic **OpenAI GPT-4o-mini Vision** fallback, extracting 9 structured fields (`merchant`, `amount`, `date`, `category`, `paymentMethod`, `taxAmount`, `lineItems`, `notes`, `confidence`) across 8 categories (`Food & Dining`, `Groceries`, `Travel & Fuel`, `Shopping`, `Utilities & Bills`, `Entertainment`, `Healthcare`, `Other`).
- **AI Spending Insights & Goal Forecasting:**
  - `GET /api/ai-insights` analyzes transaction history to highlight overspending patterns and savings tips (with a deterministic rule-based fallback if the AI key is unavailable).
  - `GET /api/goals/:id/forecast` evaluates 60-day average monthly net savings against the required monthly contribution to project goal completion.

### 3. Analytics Studio, Split Expenses, Goals & Subscriptions
- **Analytics Studio (`GET /api/analytics/studio`):** Multi-range (`30D`, `3M`, `6M`, `1Y`, `All`) cash-flow & cumulative net balance timelines, day-of-week spending patterns, category share breakdowns, savings rate, daily burn rate, and income-to-expense ratio.
- **Split Expenses & UPI Settlement (`/api/groups`):** Supports `equal`, `exact`, and `percentage` splits across group members, runs a greedy debt-simplification algorithm to minimize settlement transfers, generates `upi://pay` deep links for quick repayment, and lets users sync their personal share directly into their main transaction ledger.
- **Savings Goals (`/api/goals`):** Track target amounts, deadlines, deposits/withdrawals, completion status, and AI-backed progress forecasts.
- **Subscriptions & Recurring Detection (`/api/subscriptions`):** Manage `monthly`, `quarterly`, and `yearly` bills, view 7-day/30-day upcoming dues (`/upcoming`), and auto-detect recurring expense candidates from transaction history (`/detect`).

### 4. Production Observability & Deployment
- **OpenTelemetry Instrumentation (`server/telemetry.js`):** Exports **traces**, **metrics**, and **trace-correlated JSON logs** over OTLP HTTP to **Grafana Cloud** (Tempo, Prometheus, Loki).
- **Cardinality-Safe Metrics (`server/metrics.js`):** Tracks `app.http.requests`, `app.http.request.duration`, `app.db.ping.duration`, `app.db.ping.failures`, and `app.errors`, normalizing dynamic MongoDB ObjectIds/UUIDs to `:id`.
- **Serverless-Ready Flushing (`api/index.js`):** Uses `flushTelemetry()` to flush buffered spans, metrics, and logs before Vercel freezes serverless invocations, alongside `/api/health` for MongoDB connectivity checks.
- **Grafana Dashboard & Alerts (`monitoring/grafana/`):** Includes an importable Grafana overview dashboard (`mern-overview.json`) and PromQL/synthetic alerting specifications (`alerts.md`).

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 19, Vite 8, React Router v7, Axios, Recharts 3, Lucide React, Vercel Analytics & Speed Insights |
| **Backend** | Node.js, Express 5, Mongoose 9, MongoDB, JWT (`jsonwebtoken`), `bcrypt`, Morgan |
| **AI / Vision** | OpenAI SDK (`gpt-4o-mini` tool calling & Vision fallback), Google Gemini REST API (`gemini-1.5-flash` Vision) |
| **Observability** | OpenTelemetry Node SDK (`@opentelemetry/sdk-node`, OTLP HTTP exporters), Grafana Cloud (Prometheus, Loki, Tempo) |
| **Deployment** | Vercel Serverless (`vercel.json`, `api/index.js`), Docker & Docker Compose, GitHub Actions SSH deploy workflow |

---

## Project Structure

```text
AI-Finance-Tracker/
├── api/
│   └── index.js                  # Vercel serverless entry point with bounded telemetry flush
├── client/                       # React + Vite frontend
│   └── src/
│       ├── components/           # AIChatAssistant, ReceiptScannerModal, ExportModal, Navbar, Sidebar
│       ├── context/              # AuthContext
│       ├── pages/                # Dashboard, Transactions, AnalyticsStudio, SplitExpenses, Goals, Subscriptions, Reports, Login, Register
│       └── utils/                # Axios API client, currency/date formatters, CSV/Excel/PDF exporter
├── monitoring/
│   └── grafana/                  # Grafana dashboard JSON & PromQL alert rules
├── server/                       # Express + Mongoose backend
│   ├── config/                   # MongoDB connection (db.js) & OpenAI client (openai.js)
│   ├── controllers/              # Route handlers for auth, transactions, budget, goals, subscriptions, groups, analytics, receipts, AI chat & insights
│   ├── middleware/               # JWT auth (authMiddleware.js) & OTel request monitoring (monitoringMiddleware.js)
│   ├── models/                   # Mongoose schemas: User, Transaction, Budget, Goal, Subscription, Group
│   ├── routes/                   # 11 Express route modules mounted under /api/*
│   ├── logger.js                 # Structured JSON + OTLP logger with trace_id/span_id correlation
│   ├── metrics.js                # OpenTelemetry counters, histograms, and route normalizer
│   ├── telemetry.js              # OpenTelemetry NodeSDK setup & flushTelemetry utility
│   └── server.js                 # Express app initialization & middleware pipeline
├── Dockerfile
├── docker-compose.yml
├── vercel.json
└── package.json
```

---

## API Endpoints Overview

All routes except `/api/health` and `/api/auth/*` require `Authorization: Bearer <token>`.

| Module | Base Path | Key Endpoints |
|---|---|---|
| **Health** | `/api/health` | `GET /` (MongoDB admin ping & latency check) |
| **Auth** | `/api/auth` | `POST /register`, `POST /login` |
| **Transactions** | `/api/transactions` | `GET /`, `POST /`, `PUT /:id`, `DELETE /:id` |
| **Budget** | `/api/budget` | `GET /`, `POST /` |
| **Goals** | `/api/goals` | `GET /`, `POST /`, `PUT /:id`, `DELETE /:id`, `POST /:id/contribute`, `GET /:id/forecast` |
| **Subscriptions** | `/api/subscriptions` | `GET /`, `POST /`, `PUT /:id`, `DELETE /:id`, `GET /upcoming`, `GET /detect` |
| **Split Groups** | `/api/groups` | `GET /`, `POST /`, `GET /:id`, `PUT /:id`, `DELETE /:id`, `POST /:id/expenses`, `DELETE /:id/expenses/:expenseId`, `POST /:id/settle`, `POST /:id/expenses/:expenseId/sync-personal` |
| **Analytics** | `/api/analytics` | `GET /studio?range=1m\|3m\|6m\|1y\|all` |
| **AI Chat** | `/api/ai-chat` | `POST /` |
| **AI Insights** | `/api/ai-insights` | `GET /` |
| **Receipt OCR** | `/api/receipts` | `POST /scan` |

---

## Prerequisites

- **Node.js** (v18+ or v22 recommended; `Dockerfile` uses `node:22-alpine`)
- **MongoDB** (local instance or MongoDB Atlas cluster)
- **OpenAI API Key** (for FinAI chat, insights, and receipt Vision fallback)
- **Gemini API Key** *(optional, recommended)* for primary receipt OCR via `gemini-1.5-flash`
- **Grafana Cloud OTLP Credentials** *(optional)* for OpenTelemetry export

---

## Environment Configuration

Create `server/.env` (see `server/.env.example` for reference):

```env
MONGO_URI=mongodb://127.0.0.1:27017/ai-finance
JWT_SECRET=your_jwt_secret_here
PORT=5000

# AI Services
OPENAI_API_KEY=your_openai_api_key_here
OPENAI_BASE_URL=https://api.openai.com/v1
OPENAI_MODEL=gpt-4o-mini
GEMINI_API_KEY=your_gemini_api_key_here

# OpenTelemetry / Grafana Cloud (set OTEL_ENABLED=false to disable locally)
OTEL_ENABLED=false
OTEL_SERVICE_NAME=mern-backend
OTEL_RESOURCE_ATTRIBUTES=deployment.environment=development
OTEL_EXPORTER_OTLP_ENDPOINT=
OTEL_EXPORTER_OTLP_HEADERS=
OTEL_METRICS_EXPORT_INTERVAL_MS=60000
OTEL_EXPORT_TIMEOUT_MS=5000
```

> **Note:** For the client in local development or custom deployments, configure `VITE_API_URL` if your backend runs on a separate origin (otherwise Vite/Vercel routes `/api/*` relative requests).

---

## Local Setup & Running

### 1. Install Dependencies
Install root, server, and client dependencies:
```bash
npm install
npm --prefix server install
npm --prefix client install
```

### 2. Start the Backend Server
From the project root (or inside `server/`):
```bash
npm run server
# or: cd server && npm run dev
```
*(Runs on `http://localhost:5000`)*

### 3. Start the Frontend Client
In a separate terminal from the project root:
```bash
npm run client
# or: cd client && npm run dev
```
*(Runs on `http://localhost:5173`)*

### 4. Production Build (Frontend)
```bash
npm run build
```
This installs client dependencies and builds the static bundle into `client/dist`.

---

## Deployment

- **Vercel:** Configured in `vercel.json` to build `client/dist` via Vite and route `/api/(.*)` requests to the serverless handler at `api/index.js`.
- **Docker & CI/CD:** `Dockerfile`, `docker-compose.yml`, and `.github/workflows/deploy.yml` are included for containerized deployments.
