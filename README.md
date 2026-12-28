# Automated E-Commerce Price Monitor

A scrape, clean, store, alert pipeline, run end to end on five days of mock storefront HTML.

## What is in this repo

| File | What it is |
| --- | --- |
| `day_1.html` ... `day_5.html` | Five days of a simulated competitor listing page, generated locally so the pipeline runs without hitting a real site |
| `scraped_prices.csv` | Cleaned dataset from the run: 6 products x 5 days = 30 rows, prices parsed from strings like `"Rs. 1,299"` into numbers |
| `price_history.db` | SQLite database holding the same data as a proper SQL table |
| `price_drop_alerts.csv` | Day-over-day price drops of 5% or more flagged by the monitor. This run found 8 drops, the largest 29% |

## Pipeline

1. Generate five days of local HTML snapshots that look like a competitor product listing.
2. Parse product name, price and stock status with BeautifulSoup using CSS selectors, the same approach used on real competitor pages.
3. Clean raw text into numeric and boolean fields.
4. Load the cleaned rows into SQLite.
5. Compare each product day over day and flag any drop of 5% or more.

## Note on the run

The two scripts (`mock_store_generator.py`, `scraper.py`) are not part of this upload, so the committed CSVs and database are the output of that run rather than something you can regenerate from this repo as it stands. Scraping local HTML instead of a live site is deliberate: it keeps the project self-contained and avoids hitting a real company's servers or raising terms-of-service concerns, while still exercising the full scrape, clean, store and alert path. In production the mock directory would be swapped for `requests.get()` against real target URLs.
