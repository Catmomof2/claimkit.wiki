# ClaimKit — Automated Business Claims Recovery

Freight brokers and transportation companies lose money when detention, delay, and extra delivery charges go unrecovered — usually because the evidence is scattered across BOLs, PODs, invoices, emails, and photos. ClaimKit collects that evidence, matches it to each charge, assembles a claim packet, and tracks the filing deadline.

**Live demo:** https://claimkit-bice.vercel.app — public, labelled sample data, no sign-in. No real shipments are in the demo.

## What it does

- **Document extraction** — dates, times, amounts, and parties pulled from shipment documents
- **Expense-to-shipment matching** — each charge tied to its shipment and supporting evidence
- **Claim packets** — a reviewable packet assembled per claim
- **Deadline tracking** — overdue and at-risk claims surfaced first
- **Follow-up drafts with human approval** — follow-ups are drafted, never sent, until a person approves them

## Two modes

- **Sample demo** (default, unconfigured): labelled sample shipments, charges, and deadlines. This is what the public demo runs.
- **Real-data mode** (configured): PostgreSQL persistence, verified Supabase sign-in with Admin/Staff/Viewer roles and per-organization data isolation, and evidence files in Cloudflare R2. Real customer data only ever lives behind sign-in. The API fails closed if auth is not configured.

Real-data mode code is merged to `main`; turning it on for a live deployment is a separate configuration step (Supabase project, database migration, R2 bucket, environment variables) documented in the repo README under "Turn on real-data mode."

## Tech stack

Next.js + TypeScript frontend, Python + FastAPI backend, PostgreSQL, Supabase Auth, Cloudflare R2 evidence storage, GitHub Actions CI.

## Links

- Repository: https://github.com/Catmomof2/claimkit
- Live sample demo: https://claimkit-bice.vercel.app
- Architecture and setup: see `docs/architecture.md` and the README in the repository

## Status

Actively built by Amanda Hines. Feedback from freight, dispatch, and brokerage operations is especially welcome — open an issue in the repository.