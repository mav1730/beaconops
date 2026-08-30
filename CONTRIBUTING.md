# Contributing (BeaconOps)

Docs and hygiene PRs welcome. Keep app behavior changes on a separate feature branch.

## Branching

- Default branch: `main`
- Prefer `docs/…` or `chore/…` for README, ADRs, `.gitignore`, and junk cleanup
- Prefer `feat/…` / `fix/…` for code
- Open a PR; do not push straight to `main` unless you own the merge decision

## Local checks before a PR

```bash
cp .env.example .env   # if you don't have one
npm install
npx prisma generate
npm run dev
# smoke: GET /health and POST /api/leads with a real URL
```

## Secrets

- Never commit `.env`, API keys, or database URLs
- Use `.env.example` for names only (empty values)
- If you find a secret in history or the tree, rotate it and open a hygiene PR — do not paste the value in issues or chat

## Commit style

Short imperative subject (`docs: add README`, `chore: tighten .gitignore`). Body optional.
