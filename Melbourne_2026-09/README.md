# Melbourne Older-Stock Comparison — September 2026

A desk-based screening comparison of **older-build units and Victorian terraces for sale across twenty-two Melbourne suburbs** — interwar/Art Deco walk-ups, postwar "six-pack" blocks, and period terraces — pulled from realestate.com.au listings live 18–21 September 2026, refreshed and expanded 29 September 2026.

Unlike the UK auction reviews in this repo, this isn't an auction catalogue: these are ordinary private-treaty and auction listings on the open market, gathered by browsing realestate.com.au suburb by suburb rather than working through a single seller's catalogue.

**Last updated:** 7 October 2026 (sale-status rescan in progress — see below).

## The comparison page

**[melbourne-period-stock.html](melbourne-period-stock.html)** — a self-contained, offline-capable HTML page (no external fonts, scripts, or map tiles) with:

- **104 listings across 22 suburbs**: the original 13 — St Kilda, Elwood, Balaclava, Caulfield, Hawthorn, Carlton, Fitzroy, Northcote, Essendon, Preston, Coburg, Ivanhoe, Albert Park — plus 9 more added 29 September 2026 — Elsternwick, Windsor, Prahran, Malvern East, Camberwell, Moonee Ponds, Collingwood, North Melbourne, Richmond (58 from the original September 2026 pull, 21 more added to the original 13 in a 29 September refresh, 25 more across the 9 new suburbs — see "New listings added" and "Suburb expansion" below)
- A sortable/filterable table — filter by suburb, dwelling type (Unit/Terrace) and era, sort by price/rent/yield
- Per-listing: price, beds/baths, nearest transport, nearby school, shopping strip, an estimated weekly rent and gross yield, and an area-safety indicator, plus a link to the live listing
- A schematic (non-geocoded) suburb map, clickable to filter the table
- Full methodology and caveats in the page's own footer

Open the file directly in any browser — it needs no internet connection once saved. A live, shareable copy is also published at **https://claude.ai/artifact/6L5ajUhcoJQYbr4cgRbbBJ**.

**Related:** a question during this project's refresh spun off a separate comparison of *whole apartment blocks* (freehold, buy-the-building) for sale in Melbourne and Sydney — a different asset class from the individual strata units here. See [../UnitBlocks_2026-09/README.md](../UnitBlocks_2026-09/README.md).

## ⚠ Sale-status refresh — checked 29 September 2026

All 58 original listings were individually re-checked against their live realestate.com.au pages (8–11 days after the original 18–21 September pull). Sold/removed/under-offer listings are marked inline in the comparison page (struck-through address, status badge, dimmed row) rather than deleted, so the original 58-listing dataset stays intact for reference.

| Status | Count | Detail |
|---|---|---|
| Still active | 44 | A handful have new/reduced asking prices — see the page for current figures |
| Under offer | 5 | St Kilda (9/43 Dalgety St), Balaclava (4/38-40A Brighton Rd), Hawthorn (203/25 Lynch St), Carlton (169 Station St), Essendon (3/225 Buckley St) |
| **Sold** | 7 | St Kilda (4/25 Herbert St, $629k), Balaclava (202/78 Westbury St), Carlton (31 Keppel St), Northcote (404/17 Robbs Parade, $750k), Ivanhoe (**both** remaining listings — 608/443 & 206/443 Upper Heidelberg Rd), Albert Park (69 Little Page St, $1,078,000 — above its $960k–$1,020k guide) |
| **Removed from market** (404, not sold) | 2 | St Kilda (207/7 Belford St), Coburg (217/146 Bell St) |

**Notable price movements on still-active listings:** Hawthorn's 18/175 Power Street dropped from a $780k–$840k range to a flat $760,000 ask; Carlton's 120 Cardigan Street cut from $1,950,000 to $1,899,000; Balaclava's 10/2B Hawsleigh Avenue cut from $549,000 to $530,000; a few others moved from a price range to a single "asking" figure within the same band.

**Ivanhoe is now down to a single active listing** (2/16 Elphin Street) — both other Ivanhoe properties in the original 3-listing set sold within the refresh window, the highest sell-through rate of any suburb covered.

## ⚠ Sale-status rescan — in progress, started 7 October 2026

A second rescan, prompted by the user asking to "rescan realestate.com.au to see if there are any updates or removals." This pass covers the **full 104-listing dataset** (not just the original 58) and was still in progress when last saved — **only the first ~35 listings (St Kilda through Fitzroy, alphabetically by suburb as listed on the page) have been re-checked so far.** The remaining suburbs (Northcote onward) have not yet been rescanned this round.

Findings so far:

| Address | Change |
|---|---|
| St Kilda, 9/43 Dalgety Street | Under offer → **Sold**, $625,000, 22 Sep 2026 |
| Balaclava, 4/38-40A Brighton Road | Under offer → **Sold**, $600,000, 02 Oct 2026 |
| Hawthorn, 203/25 Lynch Street | Under offer → **Sold** — but the listing page shows a sold date of 22 Jun 2026, which predates this whole dataset (first pulled 18–21 Sep 2026). Most likely a stale/prior-sale record resurfacing on the same URL rather than this cycle's under-offer deal completing. Treated as off-market either way; marked with a `*` on the page. |
| Carlton, 101 Princes Street | Active → **Under offer** (new) |

Everything else checked in this first batch (30 listings across St Kilda, Elwood, Balaclava, Caulfield, Hawthorn, and most of Carlton/Fitzroy) came back active with prices unchanged from the last pull.

**Still to do**: rescan Northcote, Essendon, Preston, Coburg, Ivanhoe, Albert Park, and all 9 newer suburbs (Elsternwick, Windsor, Prahran, Malvern East, Camberwell, Moonee Ponds, Collingwood, North Melbourne, Richmond) — none of those have been checked since their original pull. The companion `UnitBlocks_2026-09` dataset (37 listings) is also pending its first rescan.

## New listings added — 13 existing suburbs re-searched, 29 September 2026

Each of the 13 suburbs was re-searched on realestate.com.au for current listings not already in the dataset. **21 new matching listings were found and added** (58 → 79 total) — one suburb (Essendon) had no new matches fitting the older-stock criteria on this pass.

| Suburb | New listings added |
|---|---|
| St Kilda | 2/25 Vale Street ($845,000); 4/15 Mitford Street ($740k&ndash;$760k) |
| Elwood | 3/21 Rothesay Avenue ($630k&ndash;$665k); 4/63 Ormond Esplanade ($590k&ndash;$615k) |
| Balaclava | 9/109 Hotham Street ($400k&ndash;$440k); 1/21 Carlisle Avenue ($650k&ndash;$690k) |
| Caulfield | 4/305 Hawthorn Road ($750k&ndash;$800k); 8/10-12 Newlyn Street ($740k&ndash;$790k) |
| Hawthorn | 13/34 Auburn Road ($795,000); 8/167 Riversdale Road ($535k&ndash;$565k) |
| Carlton | 279 Drummond Street ($900k&ndash;$990k, terrace); 93 Canning Street ($1.58M&ndash;$1.65M, terrace) |
| Fitzroy | 118 Kerr Street ($1,665,000, terrace); 32 Cecil Street ($1,480,000, terrace) |
| Northcote | 20/116 Arthurton Road ($525,000) — still tagged Newer build (non-target); genuinely older stock remains thin here |
| Essendon | *(none — nothing new fit the older-stock criteria on this pass)* |
| Preston | 2/19 Collins Street ($570k&ndash;$595k) |
| Coburg | 3/46 Hudson Street ($695,000) |
| Ivanhoe | 205/443 Upper Heidelberg Road ($360k&ndash;$380k) and 219/45 Linden Drive ($550k&ndash;$580k) — needed replenishing after 2 of the original 3 Ivanhoe listings sold |
| Albert Park | 7 Little Finlay Street ($1,180k&ndash;$1,260k, terrace); 58 Brooke Street ($1,150k&ndash;$1,250k, terrace) |

**Method for the new listings**: each suburb's current for-sale results were scanned for small-unit-number apartment/unit listings (matching the low-rise older-block profile) or, for Carlton/Fitzroy/Albert Park, additional Victorian terrace houses, cross-checked against the existing 58 addresses to avoid duplicates. Transport/school/shops fields reuse each suburb's already-established facts from the original research rather than being independently re-verified per listing; rent estimates follow the same per-suburb, per-bedroom-count approach as the original 58.

## Suburb expansion — 9 new suburbs added, 29 September 2026

The comparison was expanded from 13 to 22 suburbs, adding one more suburb group to each of the three eras. **25 new listings** were researched and added (79 → 104 total), following the same method as the original 58: realestate.com.au suburb searches scanned for small-unit-number apartment/unit listings (interwar and postwar categories) or Victorian terrace houses (terrace category), with transport/school/shops facts drawn from general knowledge of each suburb and rent estimated per-suburb, per-bedroom-count.

| Suburb | Era group | New listings added |
|---|---|---|
| Elsternwick | Interwar/Art Deco | 1/30 College St ($890,000); 7/37 Park St ($650k–$700k); 2/35 Trevelyan St ($570k–$620k) |
| Windsor | Interwar/Art Deco | 2/33 James St ($590k–$620k); 9/1 The Avenue ($625k–$675k); 7/2 Maddock St ($350k–$385k) |
| Prahran | Interwar/Art Deco | 1/8 Princes Close ($600k–$660k); 14/17-19 The Avenue ($599,000); 1/299 Dandenong Rd ($570k–$599k) |
| Malvern East | Postwar six-pack | 6/62 Sycamore St ($410k–$450k); 4/92 Waverley Rd ($475k–$510k) |
| Camberwell | Postwar six-pack | 16/217A Highfield Rd ($649,950); 2/452 Camberwell Rd, villa ($695k–$760k) |
| Moonee Ponds | Postwar six-pack | 1/14 Hutcheson St ($330k–$360k EOI); G08/20 Park St ($520k–$570k); 4-10 Young St ($780k–$820k) |
| Collingwood | Victorian terrace | 92 Gold St ($1,180,000); 23 Vere St ($1.0M–$1.1M); 117 Hotham St ($900k–$990k) |
| North Melbourne | Victorian terrace | 32 Lothian St ($800k–$880k); 10 Alfred St ($1.05M–$1.15M); 16 Melrose St ($1,100,000) |
| Richmond | Victorian terrace | 63 Church St ($810,000); 88 Hunter St ($900k–$960k); 18 Lennox St ($900,000 reserve) |

**Notes**: Camberwell and Malvern East (both affluent, low apartment-stock suburbs) turned up only 2 clean older-stock candidates each rather than the usual 3 — most current listings there are houses or newer-build apartments. Moonee Ponds' for-sale results skew heavily toward tall modern towers (Everage St, Hall St, Stonepine Drive); its 3 picks were the only genuinely small-block candidates found across two search pages. None of the 9 new suburbs' listings have been sale-status re-checked yet — that will need its own pass in a future refresh, the same way the original 58 were checked on 29 September.

## Scope and grouping

Suburbs were chosen to cover the three main eras of older Melbourne housing stock:

- **Interwar / Art Deco (1920s–30s)**: St Kilda, Elwood, Balaclava, Elsternwick, Windsor, Prahran
- **Postwar "six-pack" walk-ups (1960s–70s)**: Caulfield, Hawthorn, Preston, Coburg, Ivanhoe, Essendon, Northcote, Malvern East, Camberwell, Moonee Ponds
- **Victorian/Edwardian terraces (pre-1901–1910s)**: Carlton, Fitzroy, Albert Park, Collingwood, North Melbourne, Richmond

Within each suburb, "era" is a **proxy guess, not a confirmed fact** — inferred from unit-block size and unit-numbering patterns (a low single/double-digit unit number in a small block suggests an older low-rise; a three-digit unit number usually means a large modern mid/high-rise). Several suburbs' current listings turned out to skew toward newer stock despite the suburb's older-stock reputation (notably Northcote and most of Essendon) — those lots are honestly tagged **"Newer build (non-target)"** in the tool rather than mislabelled.

## Method notes / limitations

- **Estimated rent** is a rough weekly figure from general knowledge of each suburb's rental band for the dwelling type and bedroom count — not a rent appraisal.
- **Estimated yield** is simply (rent × 52) ÷ price — a starting point for comparison, not a return likely to be cleared once agent fees, vacancy, land tax, owners corporation fees and maintenance are accounted for.
- **Area safety** reflects general reputation and background knowledge, not official crime statistics. For verified, LGA-level figures, check the Crime Statistics Agency Victoria at [crimestatistics.vic.gov.au](https://www.crimestatistics.vic.gov.au).
- Session web-search quota was exhausted partway through this research; most data was gathered via direct browser navigation of realestate.com.au rather than search, and a handful of specific comparable-price claims (e.g. street-level sold prices referenced in chat but not carried into the page) were not independently re-verified.
- Desk-based screening only — **not** a valuation, rental appraisal or investment advice. Verify every figure independently before acting on anything here.
