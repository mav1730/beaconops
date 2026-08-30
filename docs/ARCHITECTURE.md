# Architecture — BeaconOps

Shipped shape of the API as of the Sunday librarian pass (2026-08-30). Not a wishlist.

## Intent

Turn a website URL into a **lead record**: Lighthouse-style performance + SEO scores plus a short outreach pitch. Designed so an automation tool (n8n, Zapier, custom client) can `POST` once and get a JSON package back.

## Request path

```
Client
  → Express (cors, json)
  → POST /api/leads
       → validateLead (Zod URL + normalize)
       → createLead
            → lighthouseService.auditWebsite  (PageSpeed API or mock)
            → geminiService.generatePitch     (Gemini or template)
            → prisma.lead.create
       → 201 { status, data }
```

`GET /health` is independent of Prisma and external APIs.

## Data

Prisma model `Lead` (`prisma/schema.prisma`):

| Field | Notes |
|-------|--------|
| `id` | UUID |
| `url` | Unique |
| `score` | Performance 0–100 (nullable) |
| `seo` | SEO 0–100 (nullable) |
| `pitch` | Generated email body (nullable) |
| `createdAt` | Timestamp |

`LeadStatus` enum exists with `PENDING_AUDIT` only; status is not yet written on create.

## Resilience

- PageSpeed failures → random-but-plausible mock scores (logged as fallback)
- Gemini failures / missing key → deterministic template pitch
- Duplicate URL → Prisma `P2002` → HTTP 409
- Malformed JSON body → 400 from the global error handler

## Out of scope (current tree)

- No auth, rate limiting, or admin UI in-repo
- No Prisma migrations folder yet (`db push` is the documented bootstrap)
- No frontend in this repository

## Related docs

- [README.md](../README.md) — setup and API table
- [CONTRIBUTING.md](../CONTRIBUTING.md) — PR / secrets hygiene
