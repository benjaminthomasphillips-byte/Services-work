# Stage B sources log: Netherlands and Ireland (themes A, B, D)

Run date: 2026-12-06. Purpose: market mapping (no size thresholds). Ownership is a column, not a filter.
Data file: `stageB/data/NL_IE_firms.csv` (3354 rows; one row per firm per theme; deduplicated within country by normalised name + postcode).

## 1. Smoke test (Phase 0.5)

| Check | Result |
|---|---|
| Backends available | hyperbrowser, firecrawl, requests (keys loaded from `scripts/.env`; not printed) |
| Known-good URL (fnrs.nl home) | success via Hyperbrowser, 8,658 chars of markdown |
| Known-bad URL (fnrs.nl/this-page-does-not-exist-xyz) | **returned `success=True`** with a "Pagina niet gevonden" page. Fix: my fetch wrapper marks pages containing "pagina niet gevonden / page not found" as failures. |
| Missing dependency | `html2text` was not installed; installed with pip. |
| Env loading | `load_dotenv()` in scraper_client only found `.env` when called from the script folder; I pass the absolute path. |
| Detection logic check (KNHS API vs KNHS page) | First 10 KNHS API records matched the rendered page (names, street, postcode, city) 10/10. |
| Detection logic check (Stagemarkt API vs profile) | Hoefsmederij Anton van der Burg (Wijhe, 8131 VX) matches the profile page fields. |
| Parsing check (AIRE, Farriery Ireland) | 6 random rows hand-checked against pages: name, county, Eircode, phone correct. AIRE activity list initially captured website/email text; fixed. KNHS website field initially picked up a sponsor footer link (energie-intern); fixed. |

Crawl etiquette: robots.txt read for every site used; 1.0-1.5 s between requests per process (at most two processes on one host at once); no logins; no consent banners clicked; no contact with any business.

## 2. Expected universe and coverage

| Country | Theme | Expected universe (basis) | Firms in CSV | Coverage |
|---|---|---|---|---|
| NL | A | ~2,278 KvK entities in the horse-sport-and-riding-school SBI class (companydata.com KvK-derived count, 20 Nov 2026; 49% sole traders; includes sport/trading stables). Pensionstallen registered under farming SBI codes (01.43/01.62) are extra and not counted. KNHS newsletter reaches 361 hippische ondernemers (R3). | 1884 (352 named as manege/pensionstal; the rest are stables whose type is unverified) | ~83% by count against 2,278. Theme-A-certain share is lower: about 15% |
| NL | B | No register count. Directory floor: about 48 "paardentransport" listings on telefoonboek.nl (search snippet). NVWA licences are not published. | 8 | ~17% of the directory floor; universe unknown |
| NL | D farriers | 639 hoefsmeden (KVK, end-2023; R2) | 118 hoefsmid firms (28 with 2+ staff) + 1 bekapper | ~18% of farriers. The list covers apprentice-capable firms (SBB-accredited), which are the multi-person end. |
| NL | D other trades (forage, bedding, arena/stable/fencing, rug care) | Unknown; no count found. R4: one-person arena builders; rug care is micro-business. | 5 | not measurable; very low |
| IE | A | AIRE ~150 approved centres (AIRE letter, Jun 2025; R3). Livery-only yards outside AIRE: no count found. | 143 (+1 in NI) | ~95% of AIRE members. Unknown share of all livery yards. |
| IE | B | DAFM Type 2 register: 1,040 equine-authorised entries (Dec 2026 xlsx). Type 1 (<8 h) holders are not published. | 1035 rows (78 name-identified commercial transporters) | 100% of Type 2. Type 1 not covered. |
| IE | D farriers | 152 on Farriery Ireland register; ~350 operating (R2) | 142 (+11 in NI) | 100% of register (all-island); ~44% of the ~350 operating |
| IE | D other trades | Unknown | 6 | not measurable; very low |

**Coverage gate (market mapping, 80%) is met only for IE theme B (DAFM Type 2 register, 100% of Type 2 holders) and IE farriers against the register (100% of 152 registered, but about 44% of the ~350 believed operating).** It is not met for NL A, NL B, NL D non-farrier trades, IE A (livery-only yards) or any D trade other than farriers. The blocked sources below explain why and what would close the gap.

## 3. Source Exhaustion Log: Netherlands

### Theme A (pensionstallen, maneges, ruitersportcentra)

| Source | Type | Status | Firms | Blocker and proposed resolution |
|---|---|---|---|---|
| FNRS "FNRS Bedrijven" (fnrs.nl/fnrs-netwerk/fnrs-bedrijven) | Trade association (riding-centre and livery owners) | blocked | 0 | The list and map load only after accepting third-party embed cookies. My attempt to click the consent button was refused by the session's permission system, so I did not work around it. **Owner decision:** allow consent-click scraping, or have someone export the list in a browser. Likely the best single theme-A source (FNRS split from KNHS on 1 Jan 2025). |
| KNHS "Vind een manege" (knhs.nl; public JSON API GetRidingSchoolResults) | Trade association / federation | extracted | 83 | Only 83 maneges listed (after the FNRS split). Details (phone, website, number of indoor/outdoor arenas, dormitories) taken from each page. |
| SBB Stagemarkt (stagemarkt.nl public API organization-search), erkende leerbedrijven | Regulatory (statutory accreditation body under the WEB) | extracted: crebo25915, crebo25916, crebo25917, sbi_paardensport | 1842 | Covers firms accredited to train horse-sport and horse-keeping students; size band and number of places shown. Bias: misses yards that do not train students. Theme fit inferred from name. |
| KVK Handelsregister (search) / KVK API | Regulatory | blocked (cost) | 0 | Free search is one-by-one; API and selections are paid. Per brief, not paid. **Owner decision:** buy a KVK selection on the horse-sport/riding-school SBI class plus 01.43 and 01.62 (paid product "KVK Handelsregister selecties"; price not checked), which would give the full ~2,278+ list with KvK numbers. |
| KVK Open Dataset Basisbedrijfsgegevens (CC-BY, free) | Regulatory | partial (not used) | 0 | Free and bulk, but anonymised (no names) and BV/NV only. Useful for counts by SBI and province, not for a firm list. |
| companydata.com "Maneges in Nederland" | Commercial database (KvK-derived) | partial: count only | 0 | Free page shows 25 of 2,278 rows. Paging runs in its paid app; not used. Source of the universe count. |
| drimble.nl/kvk/<provincie>/93125 | Commercial directory (KvK-derived) | blocked | 0 | Cloudflare bot challenge. Not forced. |
| telefoonboek.nl ("pensionstalling" 485 results, "manege") | Commercial directory | blocked (terms) | 0 | robots.txt and terms carry an Art. 4 DSM text-and-data-mining reservation. Not extracted. **Owner decision:** licence or manual use. |
| De Telefoongids / Gouden Gids | Commercial directory | blocked | 0 | Incapsula bot wall (HTTP 403). |
| openingstijden.nl | Commercial directory | blocked (robots) | 0 | robots.txt: Disallow / for all agents. |
| Ranking / almanac | Industry ranking | does not exist | 0 | No Dutch ranking of livery or riding businesses found. Hippische Monitor (ABAB/HAS) gives economics only. |

### Theme B (paardentransport)

| Source | Type | Status | Firms | Blocker and proposed resolution |
|---|---|---|---|---|
| NVWA/RVO licence holders for animal transport (type I/II) | Regulatory | blocked (not published) | 0 | No public list found. Round 1 showed the RVO "Overzicht vervoerders" April 2025 PDF lists manure/mineral carriers. Editions of the same title for June 2022 and May 2024 appear in search; the 2024 file now returns 404 and they were not rechecked, but the title series looks like the manure one. **Owner decision:** file a Woo (Wet open overheid) request to NVWA for type I/II holders with equine authorisation. |
| SBB Stagemarkt | Regulatory accreditation | not applicable | 0 | No transport crebo for horses. |
| telefoonboek.nl "paardentransport" (~48 results) | Commercial directory | blocked (terms) | 0 | TDM reservation (as above). Names below came from search-engine snippets only. |
| Web search seeds | Search | partial | 8 | Low confidence. Includes one trailer-hire business (flagged) and one freight forwarder. |
| Trade association | Association | none found | 0 | No Dutch horse-transport association found. |

### Theme D (hoefsmeden, forage/bedding, arena/stable/fencing, rug care)

| Source | Type | Status | Firms | Blocker and proposed resolution |
|---|---|---|---|---|
| SBB Stagemarkt, crebo 25913 Hoefsmid (153 accredited firms) | Regulatory accreditation | extracted | 119 | Apprentice-capable farriers; 28 firms are in SBB's 2+ employee band. The 639 KVK total includes many sole traders not accredited. |
| Nederlandse Vereniging van Hoefsmeden (NVvH) member finder | Trade association | blocked (not found) | 0 | No website or member search found (nvvh.nl does not resolve). **Owner decision:** ask NVvH for a member list. |
| KVK hoefsmeden count (639) | Regulatory | count only | 0 | Paid selection needed for names (see theme A). |
| telefoonboek.nl "hoefsmid", "stro", "hooi" | Commercial directory | blocked (terms) | 0 | TDM reservation. |
| Web search seeds: arena builders, hay/straw, bedding, rug laundry | Search | partial | 5 | Low confidence; these trades have no directory, association or register found. Stagemarkt has no matching crebo. Best next source: exhibitor lists of Dutch horse trade fairs, and KVK selection on SBI 01.61/46.21/43.99 with horse keywords (paid). |
| Barefoot trimmers (bekappers) | Association | not attempted | 0 | Not searched in the time available; one bekapper appeared in the Stagemarkt farrier list. |

## 4. Source Exhaustion Log: Ireland

### Theme A (livery yards, riding schools, equestrian centres)

| Source | Type | Status | Firms | Blocker and proposed resolution |
|---|---|---|---|---|
| AIRE approved riding centres (aire.ie, list + detail pages) | Trade association (recognised by Fáilte Ireland and DAFM) | extracted | 143 (+1 NI) | 144 listed; Eircode, phone, activities (livery, instruction, trekking), some stated stable counts. |
| Horse Sport Ireland affiliated centres | Federation | none found | 0 | HSI points to AIRE for riding centres. |
| Golden Pages (goldenpages.ie) riding schools / livery | Commercial directory | blocked (robots) | 0 | robots.txt: `User-agent: * Disallow: /` (only named search bots allowed). **Owner decision:** licence or manual use. Would add livery-only yards not in AIRE. |
| CRO (core.cro.ie) | Regulatory (company register) | not attempted | 0 | Name search only, no activity code search; terms limit bulk use. Use later to enrich shortlisted firms. |
| Local authority / Fáilte Ireland approved activity providers | Regulatory | not attempted | 0 | Possible extra source for trekking centres. |
| Ranking | Industry ranking | does not exist | 0 | — |

### Theme B (horse transport)

| Source | Type | Status | Firms | Blocker and proposed resolution |
|---|---|---|---|---|
| DAFM List of Authorised Transporters (Type 2), assets.gov.ie xlsx | Regulatory | extracted | 1035 | 1,262 rows, 1,040 equine. No address or registration number. Name-based split: 78 commercial transporters (theme B;D), 21 bloodstock agents/shippers, 164 yards/studs, 771 individuals, 1 horsebox business flagged for possible self-drive hire. |
| DAFM Type 1 authorised transporters | Regulatory | blocked (not published) | 0 | Only Type 2 is published. **Owner decision:** request from transport@agriculture.gov.ie or FOI. |
| Golden Pages "horse transport" | Commercial directory | blocked (robots) | 0 | As above. |

### Theme D (farriers, haylage/shavings, arena construction, rug wash)

| Source | Type | Status | Firms | Blocker and proposed resolution |
|---|---|---|---|---|
| Farriery Ireland register (farrieryireland.ie/farriers/*) | Regulatory-style register (non-statutory) | extracted | 142 (+11 NI) | 154 profile pages in the sitemap; name, address, county, phone. All individuals. No firm or apprentice data. |
| Irish farriers' association member list | Trade association | none found | 0 | — |
| Web search seeds: arena construction/surfaces, shavings, haylage | Search | partial | 6 | Low confidence. Irish Field "Surfaces" supplements (tags Surfaces24-26) list more arena firms and could be mined next. |
| Rug wash/repair (IE) | Search | not attempted | 0 | Time. |

## 5. Field notes for the CSV

- `registration_number`: KvK and CRO numbers were not collected in this pass (no free bulk source with names; see blocked items). Stagemarkt rows carry the SBB leerbedrijf ID (`SBB leerbedrijf 100xxxxxx`), an official accreditation ID that can be matched to KvK later.
- `region` for NL is a postcode-zone approximation (first digit of the postcode), not the province. IE region is the county.
- `country = UK-NI`: entries in Northern Ireland found on all-island lists (AIRE, Farriery Ireland). Kept for completeness but in the UK lead's scope; drop or merge there.
- IE Type 2 rows have no address in the register. Name-based `subtrade` split: commercial transporter (name says transport/haulage/shipping, theme `B;D`), bloodstock agent/shipper, yard/stud (likely own-account), individual (commercial status unverified). Only the first group is a clear B target; the rest are kept because market mapping lists the full register.
- Stagemarkt theme A rows: fit is inferred from name and SBI/crebo. "sport/training/pension stable (type unverified)" and "stud/fokkerij" rows need a website check before being counted as livery or riding-school businesses. Some may be dealers or breeders, which are outside theme A.
- Stagemarkt hoefsmid rows: being an erkend leerbedrijf means the firm may take apprentices. "multi-person firm" is set only when SBB size band is 2+ employees.
- `confidence`: High = official register or statutory accreditation body (DAFM, Farriery Ireland, SBB); Medium = association directory with address (KNHS, AIRE); Low = search hit only.

## 6. Decisions needed from the owner

1. **FNRS member list (NL A).** It is behind a cookie-consent click, and the permission system refused my click. Allow a consent click, or have someone export it in a browser? This is the best NL theme-A source.
2. **KVK paid selection (NL A, NL D).** Should we buy a KVK Handelsregister selection on the horse-sport/riding-school SBI class plus 01.43 (horses) and 01.62 (services for animal husbandry, incl. hoefsmeden)? It is the only route to ~80% coverage with KvK numbers.
3. **Directories under a TDM reservation or robots ban** (telefoonboek.nl, Golden Pages IE; also openingstijden.nl). Licence, manual use, or accept the gap?
4. **Government lists not published:** NL NVWA type I/II transporter holders (Woo request) and IE DAFM Type 1 holders (FOI or email). Go ahead with requests?
5. **Northern Ireland rows** from all-island lists (12) are marked `UK-NI`. Hand them to the UK lead?

## 7. Left undone (time budget)

- Website/KvK extraction (Phase 2) for NL rows: not started. KvK numbers could be taken from privacy/terms pages of the ~600 NL rows with websites.
- Theme-A fit check for ~800 NL "type unverified" stables (website check for "pension", "les", "manege").
- IE rug care; Irish Field surfaces supplements; NL barefoot-trimmer associations; NL horse-fair exhibitor lists for D trades.
- CRO enrichment for IE companies.
