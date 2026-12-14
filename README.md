# GARDA-LOKAL / PAI

**Platform Pelaporan & Intelijen Kejadian Nasional** — A full-stack monorepo combining a web application, Supabase backend, and dedicated VPS worker nodes for incident reporting and AI-assisted intelligence workflows.

## Architecture

- `apps/` - Frontend and web application workspace (`apps/web`)
- `vps-worker/` - Dedicated bare-metal / VPS background worker service
- `supabase/` - Database schema, security rules, and SQL triggers
- `scripts/` - Deployment and webhook testing utilities (`deploy_vps_worker.py`, `test_queue_webhook.py`, `test_rate_limit.py`)

## Scripts

```bash
# Development
npm run dev:web

# Production build & start
npm run build:web
npm run start:web

# VPS worker deployment & tests
npm run vps:deploy
npm run vps:test-webhook
npm run vps:test-rate-limit
```

## Documentation

Additional architecture, PRD, database audit, and VPS runbook specifications are included in the root Markdown files.