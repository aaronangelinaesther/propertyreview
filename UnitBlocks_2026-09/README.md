# Unit Block Investments — Melbourne & Sydney (September 2026)

A screening pass on **whole apartment blocks** (freehold, "buy the building") currently for sale on realestate.com.au — a different asset class from the individual strata units covered in `Melbourne_2026-09/` and the Hong Kong / UK reviews elsewhere in this repo.

## The comparison page

**[unit-blocks-comparison.html](unit-blocks-comparison.html)** — a self-contained, offline-capable filter page with:

- **37 listings across Melbourne and Sydney**, filterable by city, era/type, and suburb/address search, sortable by estimated yield, cost per unit, total price or unit count
- **Cost per unit** (total price ÷ number of self-contained units) and **estimated rent per unit / gross yield**, with a ✓ marker wherever the listing itself states current or potential rent (16 of 37 have a public price; 6 of those have listing-confirmed income)
- A "hide POA/EOI" toggle, since a large share of the bigger Sydney blocks are sold by Expressions of Interest with no published guide price

Open the file directly in any browser — no internet connection needed once saved.

## Why this exists

Prompted by a question during the Melbourne suburb-comparison refresh about whether whole blocks of units (as opposed to individual strata flats) are ever listed for sale in the same target suburbs. They are — realestate.com.au has a dedicated "Block of Units" property-type filter — so this became its own quick comparison, then was expanded to Sydney on request.

## Scope & method

- Searched realestate.com.au's **Block of Units** filter state-wide: **100 results in VIC, 188 in NSW** (29 September 2026).
- Filtered down to suburbs matching this repo's Melbourne older-stock project — its 13 original suburbs, plus 9 more (Elsternwick, Windsor, Prahran, Malvern East, Camberwell, Moonee Ponds, Collingwood, North Melbourne, Richmond) identified for that project at the time of this research and **since added to `Melbourne_2026-09/`** in a 29 September 2026 expansion — and **equivalent-character Sydney suburbs** chosen to mirror the same three eras:
  - **Interwar/Art Deco**: Bondi, North Bondi, Bronte, Coogee, Bellevue Hill, Waverley, Rose Bay, Double Bay
  - **Postwar/Mid-Century walk-up**: Randwick, Kensington, Dee Why, North Manly, Neutral Bay, McMahons Point, Mascot
  - **Victorian/Edwardian terrace**: Paddington, Marrickville, Petersham, Burwood, Hurlstone Park
- The large majority of both state-wide result sets (regional Victoria/NSW, outer-suburban blocks) is **out of scope and excluded**.

### A key correction made during this research

The search-result card for each listing shows three numbers before the land size (e.g. "7 | 4 | 4") — **these are the total bedrooms / bathrooms / car spaces summed across the whole block, not the number of units.** The actual unit count only appears in the address itself when it uses a range (e.g. "**1-4**/63 Barkly Street" = 4 units) or in the listing's own description text. Every listing on the comparison page with a public price was opened individually to confirm the real unit count before computing cost-per-unit — this is not derived from the search-card numbers.

### Data-quality flags applied

- **One Caulfield "Block of Units" result was actually a single ordinary apartment** (a site mistagging) — excluded entirely.
- **Two blocks are newer builds that happened to match the suburb filter** — Malvern East (built 2022) and North Manly (a purpose-built 2017 boarding house) — kept on the page but tagged **"Newer build (non-target)"**, consistent with how the main Melbourne comparison handles out-of-era stock.
- **One Balaclava listing (3 & 3A Albion Street) is a rooming-house-style property**, not self-contained units (42 beds across mixed self-contained and shared-facility configurations) — unit count and cost-per-unit are left blank rather than forced.
- **St Kilda's 96 Grey Street is "Four Individually Titled Homes"** (apartments + a 7-bed house + a boarding house) rather than a simple flats block — kept, with its own listing-stated 10% gross yield, but flagged as non-standard.

## Cross-check against Domain.com.au and realcommercial.com.au (2 October 2026)

At the user's request, the search was re-attempted on two other sites to see whether realestate.com.au was missing any listings:

- **realcommercial.com.au** is a dead end for this purpose — it's a purely commercial-property site (warehouse/industrial, retail, offices, development land, hotels, medical, farming) with no residential "block of units" category. A keyword search for "block of units" gets tokenized into separate OR terms and returns hundreds of irrelevant industrial-unit results.
- **Domain.com.au** has no dedicated "Block of Units" property-type filter either (just House, Apartment, Townhouse, Land, Retirement), but a free-text keyword search ("block of units") combined with a suburb location does surface listings Domain itself tags **"Block of units"**. Spot-checked against 3 suburbs already in this comparison — St Kilda, Balaclava, Essendon — and every block-of-units listing Domain returned was an **exact address match** to one already on this page (1-4/63 Barkly St, 1,2,3&4/96 Grey St, 3 & 3A Albion St, 62 McPherson St), confirming agents list the same properties on both portals rather than one site holding exclusive stock.
- The only genuinely new results were outside this comparison's suburb list, surfaced via Domain's "search nearby suburbs" default (e.g. a Brunswick West block, $5.5M–$5.9M, 18 beds; a Darling Point block, POA, 17 beds) — not chased further, since the user's call was to stop at the confirmation rather than expand scope.
- **Conclusion**: no evidence realestate.com.au is under-representing whole-block stock in the suburbs already covered here; the single-source methodology stands.

## Rent & yield methodology

- Where a listing **states current or potential rental income directly** (6 of 37 — flagged with a ✓ on the page), that figure is used as-is.
- Otherwise, rent is a **per-suburb, per-bedroom-count desk estimate** from general market knowledge, the same approach used throughout this repo's other comparisons — not a rent appraisal.
- **Gross yield** = estimated (or confirmed) annual rent ÷ total asking price. No allowance for vacancy, agent fees, land tax, body-corporate/owners-corporation fees or maintenance.
- The 19 listings with **no public price** (POA / Expressions of Interest / auction with no disclosed guide) are included for completeness but excluded from all cost-per-unit and yield figures.

## Headline findings

- **Highest confirmed yield: 96 Grey Street, St Kilda — 10% gross** (listing-stated), though this is the non-standard mixed-title property, not a simple flats block.
- **Best "clean" confirmed comparable: 62 McPherson Street, Essendon** — 5 separate-title 2-bed units, confirmed $135,000 p.a. total rent, ~4.5% gross yield, $600,000/unit.
- **North Manly's purpose-built boarding house (15 studios, 2017-built)** posts the highest yield among priced non-mixed listings (5.33%, listing-confirmed) — but it's new-build stock, not the older-character asset this repo otherwise screens for.
- Most priced Melbourne and Sydney blocks land in a **3–6% estimated gross yield band**, generally lower than the individual-unit yields found in the main Melbourne comparison — consistent with whole-block premiums (development upside, scarcity value, no strata complexity) being priced in.
- **Sydney's larger eastern-suburbs blocks (Bellevue Hill, Rose Bay, Double Bay, Waverley) are almost uniformly sold POA** — no public guide price was found for any of them, limiting how much can be said about relative value there without contacting agents directly.

## Limitations

- A much smaller, more manual pass than the main Melbourne or Hong Kong comparisons in this repo — 37 listings, of which only 16 carry a public price.
- Rent estimates are desk-based unless marked confirmed; actual due diligence needs the real rent roll and tenancy schedule, not a per-suburb guess.
- "Cost per unit" doesn't account for unit-size mix within a block (a block advertised at a low cost/unit may simply have smaller units) — check the individual unit breakdown before comparing across listings.
- Desk-based screening only, **not** a valuation or investment advice.
