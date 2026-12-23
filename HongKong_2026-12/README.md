# Hong Kong Property Search — HK$5M–16M, ≥900 sq ft (December 2026 refresh)

A refresh of the [September 2026 pull](../HongKong_2026-09/README.md): the same 28Hse search (sale, apartments, HK$5M–16M, saleable area ≥ 900 sq ft), re-run on **23 December 2026**. The September folder is left untouched for comparison.

## What changed from September

| | Sept 2026 | Dec 2026 |
|---|---|---|
| Listings on the portal | 1,812 | **1,902** |
| Listings captured | 1,418 (~78%) | **1,899 (all, after dropping 3 with no price)** |
| Distinct estates | 354 | **415** |
| Listings with building age | 1,296 | **1,775** |
| Hong Kong Island listings | 74 | **156** |
| Average price | HK$12.17M | HK$12.29M |
| Median HK$/sqft | ~11,285 | ~11,509 |

- **The listings have turned over.** Only 127 of the September listings are still live (links in the old CSV are mostly dead). Treat the two datasets as separate snapshots, not as one tracked set.
- **Coverage is now complete.** September's pull was ~78% because browser pagination slowed down. This time the search endpoint (`POST /en/property/dosearch`, with the same form fields the page sends and `page=N`) was called directly, one page at a time, so all 128 pages came back without timeouts.
- Hong Kong Island is now 156 listings (84 Eastern, 47 Wan Chai, 15 Central and Western, 10 Southern). Part of the increase may be real new stock, and part is the more complete capture.

## Files

| File | Contents |
|---|---|
| **`hk-listings-explorer.html`** | Self-contained offline filter page (same as September): district, area, estate, price, size, bedrooms, sorting, links to live listings, building age, Hong Kong Island rent/yield estimate. |
| `hk_listings_structured.csv` / `.json` | 1,899 listings, one row each (same columns as September) |
| `hk_island_enriched.csv` / `.json` | 156 Hong Kong Island listings with estimated rent and yield (yield filled for 153 that have a building age) |
| [`../data/hk_scrape_2026-12.json`](../data/hk_scrape_2026-12.json) | Listing fields exactly as parsed from the search results, including the raw card text (audit trail). Kept in the repo-level `data/` folder. |

## Method notes

- **Building age:** carried over from September for estates already looked up (matched by exact `location` string), plus 130 newly looked-up estates, read from each estate's own 28Hse listing page ("Building age" / "Occupation date"). **364 of 415 estates have an age.** The other 51 (mostly village houses and some small buildings) have no age field and are left blank. Two small points: for a few brand-new estates the page gave an age but no occupation month, so the date shows blank. The September data-quality exclusions (Belfran Mansion's "590 year" value, the inconsistent Lai Chi Building dates) were carried over by matching on location, so they were not re-checked.
- **Hong Kong Island rent/yield:** same district-level rate estimate as September (Central & Western HK$29, Wan Chai 32, Eastern 30, Southern 27 per sq ft per month), so it is an approximation, not a live rent comparable. Gross yield now averages **~3.0%** (range 1.8%–6.1%), almost the same as September (~3.0%, 2.2%–4.9%). The rates were **not** re-researched, so a real change in the rental market won't show.
- **Tags:** free text taken from the end of each card (bedrooms, orientation, developer, view). It is clipped where the card text was long.
- **Dropped:** 3 listings showing no price (one Royal Ascot, two Yuen Long).
- **Not verified:** the explorer page was assembled by swapping in the new data and could not be opened in a browser during this session (no local-file access from the browser tool, no Node to syntax-check). Open it once to confirm it loads.
- Prices and availability move daily; use the link to check the live listing before acting on anything.
