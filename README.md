# Card Find

Live website: [https://www.card-find.ca](https://www.card-find.ca)

Card Find is a trading-card price comparison platform for collectors who want to search cards, compare retailer prices, and follow market activity across multiple games from one place.

The production source code is private. This public showcase repository contains project screenshots, feature notes, architecture context, and the live demo link without exposing application code, API routes, database logic, scraper logic, or secrets.

## Highlights

- Search across Flesh and Blood, Magic: The Gathering, Pokemon TCG, and Riftbound cards
- Browse game-specific card catalogs and set data
- Compare card availability and prices from Canadian retailers
- View trending cards and recent pricing activity
- Use a responsive interface across desktop and mobile
- Run scheduled data refreshes so pricing files stay current
- Deploy the production web app on Vercel behind a custom domain

## Tech Stack

| Area | Tools |
| --- | --- |
| Frontend | Next.js, React, TypeScript, Tailwind CSS |
| Backend | Next.js API routes, server-side rendering, cached data fetches |
| Data | Oracle Database, Cloudflare R2 object storage |
| Caching | Redis / Upstash |
| Automation | Python scrapers, GitHub Actions scheduled workflows |
| Email | Resend |
| Deployment | Vercel, Cloudflare DNS |

## Screenshots

### Homepage

![Card Find homepage](./screenshots/homepage.png)

### Mobile View

![Card Find mobile homepage](./screenshots/mobile-homepage.png)

### Games

![Games view](./screenshots/games.png)

### Trending

![Trending cards view](./screenshots/trending.png)

## How It Works

```mermaid
flowchart LR
    A["Retailer and catalog data"] --> B["Python data jobs"]
    B --> C["Oracle database"]
    B --> D["Cloudflare R2 price/search files"]
    C --> E["Next.js app"]
    D --> E
    E --> F["Collectors browsing Card Find"]
    G["GitHub Actions"] --> B
    H["Vercel"] --> E
```

1. Scheduled jobs collect and normalize trading-card catalog and retailer pricing data.
2. Structured card data is stored in Oracle Database.
3. Precomputed price, trending, and search artifacts are published to Cloudflare R2.
4. The Next.js app reads optimized data sources and serves searchable, responsive pages.
5. Vercel hosts the production website at [www.card-find.ca](https://www.card-find.ca).

## What I Built

I designed and built the full-stack platform, including the responsive web interface, protected backend routes, database-backed data access, scraper automation, R2-backed price files, scheduled refresh workflows, and production deployment setup.

The project focuses on making card data easier to explore by combining catalog browsing, price comparison, search, and trending views in one web app.

## Repository Note

This is a showcase repository only. The private production repository contains the real application source code, database logic, scraper logic, API routes, and deployment configuration.

Keeping the source private protects credentials, backend workflows, data processing logic, and production operations while still making the project easy to evaluate from a portfolio or resume.

## Live Demo

Visit the live project here:

[https://www.card-find.ca](https://www.card-find.ca)
