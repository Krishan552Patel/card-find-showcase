# Project Summary

Card Find is a public trading-card price comparison platform built for collectors who want one place to search cards, compare retailer listings, and watch market activity.

## Problem

Trading-card pricing data is spread across different retailers, games, catalogs, and formats. Collectors often need to check several websites manually before they know whether a card is available, what it costs, and whether it is trending.

## Solution

Card Find brings multiple card games into one searchable interface. It combines card catalog data, retailer price data, precomputed search files, and trending views into a fast public website.

## Current Public Features

- Multi-game homepage
- Global card search
- Game-specific browsing
- Trending card views
- Retailer price comparison
- Desktop and mobile layouts
- Public production deployment at `www.card-find.ca`

## Engineering Work

- Built a Next.js and TypeScript frontend
- Created server-side data access for catalog and pricing views
- Added Python-based data collection jobs
- Designed scheduled refresh workflows with GitHub Actions
- Used Oracle Database for structured application data
- Used Cloudflare R2 for precomputed price/search artifacts
- Deployed the app on Vercel with a custom Cloudflare-managed domain

## Source Code

The production source code is private. This showcase intentionally includes no source files, no environment variables, no API credentials, and no scraper implementation details.
