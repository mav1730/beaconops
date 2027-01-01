# BeaconOps

Lead-audit API: submit a website URL, get PageSpeed performance and SEO scores, and a short outreach pitch.

Small agencies and freelancers often need a quick website audit plus a first-draft cold email before outreach. BeaconOps turns one `POST` into a stored lead record with scores and pitch text, so an automation tool (for example n8n) or a future client can call it once and get JSON back.

## Features (as implemented)

- `POST /api/leads` with `{ "url": "https://example.com" }` — Zod validates and normalizes the URL
- Google PageSpeed Insights API v5 audit for **performance** and **SEO** scores; mock scores if the API fails
- Cold-email pitch via Gemini (`@google/genai`, model `gemini-2.5-flash`); template pitch if Gemini fails or the key is missing
- Persist the lead in PostgreSQL through Prisma (`Lead` model) and return the created record (`201`)
- Duplicate URL → Prisma unique constraint → `409`
- `GET /health` for a simple liveness check (no DB or external API calls)
- CORS and JSON body parsing enabled on the Express app
- Global handlers for malformed JSON (`400`) and unhandled errors (`500`)

Not in this repository: auth, rate limiting, admin UI, frontend, or Prisma migration history (bootstrap uses `db push`).

## Architecture

```mermaid
flowchart LR
  Client["Client / automation"] --> Express["Express + CORS + JSON"]
  Express --> Health["GET /health"]
  Express --> Leads["POST /api/leads"]
  Leads --> Zod["validateLead (Zod)"]
  Zod --> Ctrl["createLead"]
  Ctrl --> PSI["lighthouseService\nPageSpeed Insights or mock"]
  Ctrl --> Gemini["geminiService\nGemini or template"]
  Ctrl --> DB["Prisma → PostgreSQL\nLead create"]
  DB --> Resp["201 lead record"]
```

## Tech stack

| Layer | Choice |
|-------|--------|
| Runtime | Node.js (CommonJS) |
| HTTP | Express 5 |
| Validation | Zod |
| ORM / DB | Prisma 6 → PostgreSQL |
| Audit | Google PageSpeed Insights API v5 |
| Pitch | `@google/genai` (Gemini) |

## Setup

Requirements: Node.js with npm, a PostgreSQL database, and API keys for full behavior (fallbacks work without them).

```bash
git clone https://github.com/mav1730/beaconops.git
cd beaconops
npm install
cp .env.example .env
# fill in env vars listed below
npx prisma generate
npx prisma db push
```

## Run

```bash
npm run dev    # nodemon → src/server.js
# or
npm start      # node src/server.js
```

Default port is `3000` (`PORT` overrides it).

## Test

There is no automated test suite in this repo. Smoke-check without secrets:

```bash
# after npm install && npx prisma generate, with or without a real DATABASE_URL:
npm start
curl -s http://127.0.0.1:3000/health
```

Full `POST /api/leads` needs a reachable Postgres `DATABASE_URL`. PageSpeed and Gemini keys are optional because of the fallbacks:

```bash
curl -s -X POST http://127.0.0.1:3000/api/leads \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com"}'
```

## Environment variables

Names only — copy `.env.example` to `.env` and set values locally. Never commit `.env`.

| Variable | Required | Purpose |
|----------|----------|---------|
| `DATABASE_URL` | Yes (for lead create) | Postgres connection string for Prisma |
| `GEMINI_API_KEY` | No | Pitch generation; template fallback if unset or failing |
| `PAGESPEED_API_KEY` | No | Higher PageSpeed quota; works without a key at lower limits |
| `PORT` | No | HTTP port; defaults to `3000` |

## Project structure

```
beaconops/
  prisma/schema.prisma           Lead model + unused LeadStatus enum
  src/
    server.js                    Express app, /health, 404 + error handlers
    config/db.js                 Prisma client
    routes/leadRoutes.js         POST /
    controllers/leadController.js
    services/
      lighthouseService.js       PageSpeed audit + mock fallbacks
      geminiService.js           Pitch + template fallback
    validations/leadValidation.js
  .env.example
  .gitignore
  package.json
  README.md
```

## Scripts

| Script | What it does |
|--------|----------------|
| `npm run dev` | Nodemon on `src/server.js` |
| `npm start` | `node src/server.js` |

## License

ISC (see `package.json`).
