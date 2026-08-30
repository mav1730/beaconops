# BeaconOps

Lead-audit API: submit a website URL, get Google PageSpeed (performance + SEO) scores, and a short outreach pitch (Gemini, with a local fallback).

Express + Prisma (PostgreSQL) + Zod. Built for automation hooks (e.g. n8n) or a future frontend.

---

## What it does

1. `POST /api/leads` with `{ "url": "https://example.com" }`
2. Run PageSpeed Insights (performance + SEO); fall back to mock scores if the API fails
3. Generate a cold-email pitch via Gemini; fall back to a template if Gemini fails
4. Persist the lead in Postgres (`Lead` model) and return the record

Also exposes `GET /health` for uptime checks.

---

## Stack

| Layer | Choice |
|-------|--------|
| Runtime | Node.js (CommonJS) |
| HTTP | Express 5 |
| Validation | Zod |
| ORM / DB | Prisma 6 → PostgreSQL (e.g. Neon) |
| Audit | Google PageSpeed Insights API v5 |
| Pitch | `@google/genai` (Gemini) |

---

## Setup

Need Node 20+, a Postgres database, and API keys (optional but recommended).

```bash
git clone https://github.com/mav1730/beaconops.git
cd beaconops
npm install
cp .env.example .env
# edit .env — see below
npx prisma generate
npx prisma db push   # or migrate deploy once you add migrations
npm run dev          # nodemon → src/server.js
# or: npm start
```

Default port: `3000` (override with `PORT`).

### Environment

Copy `.env.example` → `.env`:

| Variable | Required | Purpose |
|----------|----------|---------|
| `DATABASE_URL` | Yes | Postgres connection string for Prisma |
| `GEMINI_API_KEY` | Recommended | Pitch generation; template fallback if missing/failing |
| `PAGESPEED_API_KEY` | Optional | Higher PageSpeed quota; works without key at lower limits |
| `PORT` | No | Defaults to `3000` |

Never commit `.env`. Keys belong only in your local or host secret store.

---

## API

| Method | Path | Body | Notes |
|--------|------|------|-------|
| GET | `/health` | — | `{ status, message }` |
| POST | `/api/leads` | `{ "url": "https://..." }` | Zod-validated URL; `201` on create, `409` if URL already stored, `400` on validation error |

Example:

```bash
curl -s http://127.0.0.1:3000/health
curl -s -X POST http://127.0.0.1:3000/api/leads \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com"}'
```

---

## Layout

```
beaconops/
  prisma/schema.prisma      Lead model + LeadStatus
  src/
    server.js               Express app, /health, error handlers
    config/db.js            Prisma client
    routes/leadRoutes.js
    controllers/leadController.js
    services/
      lighthouseService.js  PageSpeed audit + fallbacks
      geminiService.js      Pitch + fallbacks
    validations/leadValidation.js
  .env.example
  README.md
  CONTRIBUTING.md
  docs/ARCHITECTURE.md
```

---

## Scripts

| Script | What it does |
|--------|----------------|
| `npm run dev` | Nodemon on `src/server.js` |
| `npm start` | `node src/server.js` |

---

## License

ISC (see `package.json`).
