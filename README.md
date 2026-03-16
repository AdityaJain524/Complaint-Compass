# Complaint Compass

Complaint Compass is an AI-powered complaint intelligence platform that helps organizations move from raw complaint text to actionable operations decisions.

It provides two connected experiences:

- A public-facing flow for citizens/customers to ask for instant help, raise complaints, and track status.
- A protected admin console for triage, analytics, cluster discovery, anomaly detection, knowledge graph exploration, and incident response planning.

## The Solution

Traditional complaint handling is often slow, manual, and reactive. Complaint Compass solves this by combining structured complaint intake with AI-powered analysis and operational dashboards.

When a complaint is submitted, the system can automatically enrich it with AI-generated fields such as:

- Category
- Sentiment
- Frustration score
- Priority score
- Escalation risk
- Draft response
- Root-cause hint

This creates a single source of truth for both case-level handling and portfolio-level intelligence.

## How It Works

### 1. Public support and complaint capture

- Users can first interact with the AI Issue Assistant for quick answers.
- If the issue is unresolved, they can raise a formal complaint from the public form.
- The complaint is analyzed (with a short timeout for fast UX) and then stored in Supabase.
- A unique complaint ID is returned so the user can track progress.

### 2. Secure admin workflow

- Admin authentication is handled through Supabase Auth.
- Protected routes expose the operations workspace (dashboard, complaint list, detail view, new complaint form).

### 3. Intelligence and decision support

- Dashboard aggregates volume, priority, escalation risk, sentiment, and trends.
- Clustering and root-cause analysis group similar complaints to reveal systemic issues.
- Knowledge graph and anomaly modules help identify relationships and unusual spikes.
- Incident Commander generates crisis forecasts, incident summaries, confidence scores, recommendations, and fraud signals.

### 4. AI services layer

AI capabilities are exposed via Supabase Edge Functions, including:

- `ai-assistant`
- `analyze-complaint`
- `analyze-cluster`
- `generate-intelligence`
- `incident-commander`
- `chat-complaint`
- `create-admin`

## Impact

Complaint Compass is designed to improve both customer outcomes and internal operations:

- Faster first response through AI assistant and automated analysis.
- Better prioritization using frustration, priority, and escalation signals.
- Earlier risk detection via anomaly and incident forecasting.
- Improved root-cause resolution through clustering and knowledge mapping.
- Data-driven leadership reporting with consolidated intelligence views.

## Tech Stack

### Frontend

- React 18 + TypeScript
- Vite 5
- React Router
- TanStack Query
- Tailwind CSS
- shadcn/ui + Radix UI
- Framer Motion
- Recharts
- React Hook Form + Zod

### Backend and Data

- Supabase (PostgreSQL, Auth, Edge Functions)
- `@supabase/supabase-js`

### Tooling and Quality

- ESLint
- Vitest + Testing Library
- PostCSS + Autoprefixer

## Local Development

### Prerequisites

- Node.js 18+
- npm

### Setup

```sh
# 1) Install dependencies
npm install

# 2) Create an environment file
# .env.local
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_PUBLISHABLE_KEY=your_supabase_anon_key

# 3) Start development server
npm run dev
```

### Useful scripts

- `npm run dev` - start local development server
- `npm run build` - create production build
- `npm run preview` - preview production build locally
- `npm run lint` - run lint checks
- `npm run test` - run unit tests once
- `npm run test:watch` - run tests in watch mode

## Project Scope Summary

Complaint Compass is an end-to-end complaint operations platform: it captures issues, applies AI enrichment, secures admin workflows, and turns complaint data into actionable intelligence for faster and better decision-making.
