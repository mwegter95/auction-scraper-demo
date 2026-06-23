# Auction Scraper Console

A live multi-source ETL pipeline demo for collectibles auction data.

## Overview

Scrapes auction lot data from three auction house sources, normalizes it to a consistent JSON schema, and streams results to a real-time dashboard via SSE.

## Sources and Approach

| Source | Tool | Notes |
|---|---|---|
| **Leland Little** | `requests` + `BeautifulSoup` | Static HTML — lightweight HTTP scraper |
| **Heritage Auctions** | `requests` + JSON-LD extraction | Tries JSON-LD schema.org data; flags site for API arrangement if blocked (403) |
| **Bonhams** | `Playwright` | JS-rendered via `/_next/data` intercept |

## Normalized Schema

Every lot is normalized to:

```json
{
  "source": "leland_little | heritage_auctions | bonhams",
  "lot_number": "101",
  "title": "Thomas Day Side Chair, circa 1850",
  "description": "...",
  "estimate_low": 2000,
  "estimate_high": 3000,
  "currency": "USD",
  "sale_date": "2024-08-17",
  "bidding_deadline": null,
  "images": ["https://..."],
  "catalog_url": "https://...",
  "scraper_tool": "requests+bs4",
  "scraper_notes": "live | seeded",
  "scraped_at": "2024-08-01T12:00:00Z"
}
```

## Stack

- **Python** — core scraping logic
- **Flask** — SSE streaming API (`/scrape`, `/stream/<job_id>`, `/results/<job_id>`)
- **Playwright** — JS-rendered page handling (Bonhams)
- **requests + BeautifulSoup** — static HTML parsing (Leland Little)
- **JSON-LD extraction** — structured data from Heritage Auctions
- Vanilla JS frontend — SSE client, real-time card rendering, filters, JSON inspector, lightbox

## Rate Limiting

All scrapers include:
- Configurable delay between requests (default 1.5s Leland Little, 2s Bonhams)
- Exponential backoff on retries (max 3 attempts)
- Honest User-Agent string
- Public pages only — no login, no circumvention of access controls
- Sites with strong anti-scraping protection are flagged for API arrangement, not bypassed

## Demo Features

- **Run Scraper** button starts a job, sources run sequentially, lots stream via SSE
- Per-source status indicators (Idle / Running / Done / Flagged / Error)
- Real-time telemetry log showing rate-limit pauses, retries, and flagged-for-API events
- Lot cards with images (thumbnail click opens lightbox)
- Filters: source, has-image, max estimate (range slider), sort
- JSON inspector with raw vs. normalized view (Heritage shows JSON-LD transformation)
- Export filtered results as JSON
