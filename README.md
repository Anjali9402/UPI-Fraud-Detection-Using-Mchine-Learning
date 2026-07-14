# UPI FraudShield — Frontend

A production-structured React + Vite frontend for a **UPI Fraud Detection using Machine Learning** system. Light banking theme, role-based routing, Recharts analytics, and an Axios service layer ready to plug into a real ML backend (Flask / Django / FastAPI / Node).

## Features

- **Auth** — Login & Register (JWT-style session stored client-side), form validation
- **Dashboard** — KPI tiles, 14-day fraud trend chart, recent activity feed
- **Fraud Detection** — form-driven transaction scoring against the ML model, with a risk gauge and human-readable explanation of the score
- **Transaction History** — searchable, filterable, paginated table
- **Analytics** — trend line chart, risk distribution donut, category volume bar chart, feature importance, confusion matrix
- **Admin Panel** (role-gated) — team/access management, flagged-transaction review queue, model insights + threshold tuning
- **Demo mode** — every page works with zero backend via seeded mock data (`VITE_USE_MOCK_DATA=true`)

## Tech stack

React 18 · React Router 6 · Axios · Recharts · Vite 5 — no UI framework dependency, plain CSS design tokens (see `src/index.css`).

## Getting started

```bash
npm install
cp .env.example .env   # adjust VITE_API_BASE_URL / VITE_USE_MOCK_DATA
npm run dev
```

Open the printed local URL. In demo mode, sign in with:

| Role    | Email                  | Password   |
|---------|-------------------------|-----------|
| Admin   | admin@fraudshield.in    | Admin@123 |
| Analyst | demo@fraudshield.in     | Demo@123  |

Or register a new account from the login screen — it's stored in `localStorage` while mocking is on.

## Connecting your real ML backend

1. Set `VITE_API_BASE_URL` to your API's base URL and `VITE_USE_MOCK_DATA=false` in `.env`.
2. Implement these endpoints (shapes are documented next to each mock fallback in `src/services/*.js`):

   | Method | Endpoint | Purpose |
   |---|---|---|
   | POST | `/auth/login` | `{ email, password }` → `{ user, token }` |
   | POST | `/auth/register` | `{ name, email, password }` → `{ user, token }` |
   | GET | `/transactions` | list + filter transactions |
   | GET | `/transactions/:id` | single transaction |
   | POST | `/fraud/predict` | transaction payload → `{ riskScore, riskLevel, decision, reasons, ... }` |
   | GET | `/dashboard/stats` | KPI + trend payload for the Dashboard |
   | GET | `/analytics` | trend / distribution / model metrics for Analytics |
   | GET | `/admin/users` · `PATCH /admin/users/:id` | team management |
   | GET | `/admin/flagged-queue` · `POST /admin/flagged-queue/:id/review` | manual review queue |
   | GET | `/admin/model-metrics` | model performance + feature importance |

3. Every Axios call already attaches `Authorization: Bearer <token>` from the stored session (`src/api/axiosClient.js`), so you only need to issue and verify JWTs server-side.

## Project structure

```
src/
├── api/                 # axios instance + interceptors
├── components/
│   ├── charts/          # Recharts wrappers (trend, distribution, volume, importance)
│   ├── common/          # StatCard, RiskBadge, RiskGauge, Loader, EmptyState
│   └── layout/           # Sidebar, Topbar, DashboardLayout, AuthLayout
├── context/             # AuthContext (session, login/register/logout)
├── pages/
│   ├── auth/             # Login, Register
│   ├── admin/             # AdminPanel + tabs (UserManagement, FlaggedQueue, ModelInsights)
│   ├── Dashboard.jsx
│   ├── FraudDetection.jsx
│   ├── TransactionHistory.jsx
│   └── Analytics.jsx
├── routes/               # ProtectedRoute, AdminRoute guards
├── services/              # authService, transactionService, fraudService, adminService
├── utils/                 # constants, formatters, mockData
├── App.jsx                # route tree
├── main.jsx                # entry point
└── index.css                # design tokens + global styles
```

## Build for production

```bash
npm run build   # outputs to dist/
npm run preview # serve the production build locally
```
