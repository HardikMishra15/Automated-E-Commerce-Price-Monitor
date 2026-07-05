# Automated E-Commerce Price Monitor

Scrapes product pricing data, cleans it into structured format, loads
it into a SQL database, and automatically flags price drops —
replacing manual competitor price-checking.

## What it does

1. **`mock_store_generator.py`** — generates 5 days of local HTML
   snapshots simulating a competitor product listing page (so the
   project runs fully offline, with no ToS concerns and no dependency
   on a live external site).

2. **`scraper.py`** —
   - **Scrapes** product name, price, and stock status using
     BeautifulSoup (`.select()` / CSS selectors) — the same parsing
     approach used on real competitor pages
   - **Cleans** raw text (e.g. `"Rs. 1,299"` → `1299`) into proper
     numeric/boolean fields
   - **Loads** the cleaned dataset into a SQLite database
     (`price_history.db`) via a proper SQL table
   - **Monitors** day-over-day price changes per product and flags any
     drop of 5%+ as a price-drop alert

## How to run

```bash
pip install beautifulsoup4 pandas
python mock_store_generator.py
python scraper.py
```

## Outputs

- `scraped_prices.csv` — full cleaned dataset (30 records: 6 products × 5 days)
- `price_history.db` — SQLite database with the same data as a proper SQL table
- `price_drop_alerts.csv` — automatically flagged price drops (this run
  found 8 drops of 5%+, biggest being a 29% drop)

## Note on the "competitor site"

This project scrapes local mock HTML files instead of a live
e-commerce site. This is intentional: it keeps the project
self-contained and runnable by anyone without hitting a real
company's servers or raising ToS/legal concerns, while still
demonstrating the full scrape → clean → store → alert pipeline. In
production, `MOCK_STORE_DIR` in `scraper.py` would be swapped for
`requests.get()` calls against real target URLs.
