# Architecture Overview

This document explains the project at a high level without exposing implementation code.

## Data Flow

```mermaid
flowchart TD
    A["Card catalogs and retailer listings"] --> B["Data collection jobs"]
    B --> C["Normalization and validation"]
    C --> D["Oracle Database"]
    C --> E["Cloudflare R2 JSON artifacts"]
    D --> F["Next.js server routes and pages"]
    E --> F
    F --> G["Public Card Find website"]
```

## Main Components

| Component | Purpose |
| --- | --- |
| Next.js app | Public user interface, routing, rendering, and API endpoints |
| Oracle Database | Structured card, account, and pricing-related data |
| Cloudflare R2 | Precomputed files for price history, trending, and search workflows |
| Redis / Upstash | Cache layer for faster repeated reads |
| Python data jobs | Collect and transform card/retailer data |
| GitHub Actions | Scheduled automation for refresh workflows |
| Vercel | Production hosting and deployments |
| Cloudflare DNS | Custom domain routing for `card-find.ca` |

## Privacy Boundary

The showcase repo describes the project, but does not include:

- Source code
- API routes
- Scraper code
- Database credentials
- Environment files
- Wallet files
- Admin workflows
- Private deployment configuration

This keeps the public portfolio useful while protecting the production system.
