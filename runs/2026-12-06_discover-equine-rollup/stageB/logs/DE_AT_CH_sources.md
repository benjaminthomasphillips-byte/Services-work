# Stage B: sources for Germany, Austria and Switzerland (themes A, B, D)

Run date: 2026-12-06. Purpose: market mapping. No size thresholds. Ownership is a column, not a filter.
Output: `stageB/data/DE_AT_CH_firms.csv` (2,638 rows; one row per firm per theme; transporters are "B;D").
Raw extracts: `stageB/raw/` (wko_*.json, ch_blv_transporters_equine.json, de_mv_lv.json, seeds.json).

**Gate status: NOT MET for Germany (A, B, D) or for Switzerland (A, D).** The main blockers are robots.txt opt-outs for AI agents, and directory terms that forbid compiling address lists. The owner needs to decide on these (see the last section). Austria is close to complete for licensed businesses (WKO). Swiss transporters are complete (BLV register).

## Rows extracted (after dedupe)

| Country | A (keeping / teaching) | B;D (transport) | D (yard services, excl. transport) | Total |
|---|---|---|---|---|
| DE | 267 (216 Vereine, 52 Betriebe; Mecklenburg-Vorpommern only) | 2 (search hits) | 4 (search hits: 3 arena builders, 1 stable builder) | 273 |
| AT | 953 (408 Einstell/Reitstall/Pension/Reithalle; 545 listed only as Reitschule, of which 487 are flagged "relevance unverified") | 1 | 734 (706 Hufschmied, of which 22 are Lehrbetriebe; 10 Hufpfleger flagged; 21 horse-feed traders; 1 arena builder) | 1,688 |
| CH | 0 | 676 (official register; 323 hold Typ 2) | 1 (search hit) | 677 |

## Expected universe, basis and coverage

| Country | Theme | Expected universe (basis) | Found | Coverage |
|---|---|---|---|---|
| DE | A | ~5,000–7,500 listings. Gelbe Seiten counts seen on 2026-12-06 (they overlap): Reitställe 2,051, Reitschulen 2,556, Pferdepensionen 1,040, Reitvereine 436. FN: ">10,000 firms, trades and service companies" have the horse as their main business, across all trades (R1, FN Jahresbericht 2025). FN club count not evidenced in round 1. Saxony median livery yard is 16 places, mean 22 (R3, LfULG 2023). | 267 | ~4–5% |
| DE | B | Unknown. Gelbe Seiten "Pferdetransporte" shows 20 listings. Type 1/2 approvals are issued by each Kreisverwaltungsbehörde and there is no public national list. The Swiss ratio below suggests several hundred to a few thousand approval holders, mostly private (inference). | 2 | <1% |
| DE | D farriers | ~3,500 practitioners (EDHV 2023, R2). Gelbe Seiten: Hufschmiede 304, Hufbeschlag 339. | 0 | 0% |
| DE | D builders, feed, rug wash | Gelbe Seiten Reitplatzbau 18; others not sized | 4 | n/a |
| AT | A (licensed) | WKO category totals: reitstall 408, pferdepension 397, reithalle 398 (mostly the same firms), reitschule 653 | 953 unique | 100% of WKO categories |
| AT | A incl. Vereine | Not sized. OEPS clubs were not reachable as a list. A 2023 thesis lists 59 OEPS-rated riding schools. | 953 | unknown (Vereine missing) |
| AT | D farriers | ~500 farrier businesses (R2, WKO extract). WKO hufschmied category total is 716. | 716 | 100% of WKO; above the R2 estimate |
| AT | D feed | WKO futtermittelhändler total is 907, filtered by name to horse-relevant | 21 | partial (name filter only) |
| AT | B | No public register found; no WKO category | 1 | n/a |
| CH | B | BLV register (version 02.12.2026): 1,026 transporter entries, of which 694 cover equids (363 Typ 1, 331 Typ 2) | 676 rows (after dedupe; 10 hold both types) | 100% of register |
| CH | A | ~600–900. search.ch counts seen: Reitstall 341, Reitschule 334, Pferdepension 228 (they overlap) | 0 | 0% |
| CH | D farriers | ~190 (search.ch "Hufschmied" 189 entries) | 0 | 0% |

## Source Exhaustion Log

### Germany

| Source | Type | Status | Firms | Blocker and proposed resolution |
|---|---|---|---|---|
| FN Betriebssuche / Vereinssuche (pferd-aktuell.de → pferdesport-deutschland.de) | trade association (national federation) | blocked | 0 | robots.txt has `Disallow: /` for ClaudeBot, Claude-Web, anthropic-ai, ChatGPT-User, GPTBot and others. Not scraped beyond the one homepage request that found the robots file. **Owner decision:** ask FN for an export or licence of the FN-gekennzeichnete Betriebe and Vereine list, or have a person export it by hand. |
| Landesverbände (MV, SH, Westfalen, BW, Bayern, Sachsen, Berlin-Brandenburg) | trade association | partial | 267 (MV only) | Only MV publishes a plain list (216 Vereine and 52 Betriebe, matching the site's own "über 220 / über 50"). SH, Westfalen and others use an embedded search, probably fed by FN, or have no list. Hosts for Hannover, Weser-Ems, Hessen, Rheinland, Thüringen and Sachsen-Anhalt gave proxy or connection errors; the domain guesses may be wrong. Resolution: same FN data request as above. |
| Handelsregister / Unternehmensregister | regulatory | blocked | 0 | No free bulk or keyword search. offeneregister.de Datasette returns 502. Northdata bulk access is outside its terms. Resolution: a paid provider (Northdata Pro/API, Creditreform, D&B) with an NACE/keyword query. Owner decision (costs money). |
| Hufbeschlag recognition (HufBeschlG 2006) | regulatory | n/a | 0 | Recognition is granted per Land and no public register was found. EDHV (~3,500 practitioners) has no member finder online that could be found. hufbeschlagschmiede.de gives an SSL error. |
| Tiertransport Typ 1/2 approvals | regulatory | n/a | 0 | Issued by Kreisverwaltungsbehörden. No public list found (searches of Bavaria, BW, Berlin, Köln). |
| Gelbe Seiten | commercial directory | blocked (terms) | 0 (counts only) | robots.txt allows /branchen pages, but the Nutzungsbedingungen forbid using the directory to compile or supplement address directories and forbid "Auslesen der Daten" for commercial use. Only hit counts were read, for sizing. **Owner decision:** buy licensed data instead (e.g. 11880/klicktel Data Management, or the publishers' own address data). |
| Das Örtliche | commercial directory | blocked (terms) | 0 | Same publisher clause as Gelbe Seiten. |
| 11880.com | commercial directory | not used | 0 | robots.txt allows. The user terms could not be found, but 11880 sells address data commercially (klicktel Data Management). Treat as a purchase option. |
| wlw.de | commercial directory (builders) | blocked | 0 | robots.txt disallows all user agents. |
| meinestadt.de, golocal.de, ortsdienst.de | commercial directory | blocked | 0 | robots.txt disallows ClaudeBot. |
| OpenStreetMap (Overpass API, Geofabrik extracts) | open data (ODbL) | blocked (network) | 0 | overpass-api.de: connection reset. Mirrors kumi, private.coffee and mail.ru returned errors (DB down or 504). Geofabrik download stalled. This is the best licence-clean source for riding facilities (`leisure=horse_riding`) in all three countries. **Owner decision:** allow these hosts, or run the extract outside this sandbox. |
| Web search seeds (Phase 1.5) | search hits | partial | 6 | Low yield, as expected for small trades. |

### Austria

| Source | Type | Status | Firms | Blocker and proposed resolution |
|---|---|---|---|---|
| WKO Firmen A–Z (firmen.wko.at): categories reitstall, pferdepension, reithalle, reitschule, hufschmied, futtermittelhändler | regulatory-grade (statutory chamber register of Gewerbe holders) | extracted | 1,687 rows | robots.txt allows category pages (`?page=` pagination redirects to an error page, so the run split by Bundesland and then Bezirk). Unique rows equal the reported national totals for all 6 categories. The Reitschule category includes trainers and other unrelated members, so 487 rows are flagged. No register numbers are shown in the list view; the detail pages were not fetched. |
| WKO: Pferdetransport | regulatory | n/a | 0 | No such category. pferdemietwagen means Fiaker (horse-drawn carriages), not transport. |
| Firmenbuch | regulatory | blocked (paid) | 0 | Paid. Not bought, per brief. |
| OEPS (oeps.at): Vereine, Reitschul-Hufeisen ratings, Betriebe designations | trade association | blocked (partial attempt) | 0 | The site is a single-page app. The homepage rendered through Hyperbrowser, but no Vereins/Betriebe route was found, and alt.oeps.at was not tried. Resolution: render the OEPS list pages with UnifiedScraper (about 30 minutes more), or request the list from OEPS. Without it, AT Vereine are missing. |
| Herold.at | commercial directory | not attempted | 0 | Out of time. Check its terms before use; it likely has the same clause as Gelbe Seiten. |
| Tiertransport approvals (TTG 2007) | regulatory | n/a | 0 | No public list found. |

### Switzerland

| Source | Type | Status | Firms | Blocker and proposed resolution |
|---|---|---|---|---|
| BLV "Liste Tiertransportunternehmer" (PDF, 217 pages, version 02.12.2026) | regulatory | extracted | 676 rows (694 equine entries) | None. The approval number is in registration_number. Many holders are private horse keepers, not businesses (59 show a company legal form). |
| Zefix (ZefixPublicREST) | regulatory | blocked | 0 | Returned 503 with a redirect to maintenance-ejpd.admin.ch three times, about 30 minutes apart. The public REST API needs free registered credentials; none were registered, per brief. One attempt to use the web front end's internal API was refused by this session's permission classifier and not retried. The LINDAS SPARQL mirror has robots `Disallow: /`. **Owner decision:** register for Zefix REST credentials, or approve LINDAS use. |
| Swiss Equestrian (SVPS/FNCH): fnch.ch, info.fnch.ch Reitbetriebe database | trade association | blocked (network) | 0 | Connection reset through the proxy (fnch.ch, info.fnch.ch). swiss-equestrian.ch loads but has no list. Resolution: allow the host, or get an export from SVPS. |
| Schweizerischer Hufschmiedeverband | trade association | blocked | 0 | hufschmiede.ch is a parked domain; hufschmied.ch redirects to an unrelated site. The real association URL was not found. |
| IG Reitplatzbau | trade association | blocked | 0 | igreitplatzbau.ch gives a connection error. One member was found through the Aargau agreement PDF (search hit). |
| search.ch / local.ch (localsearch) | commercial directory | blocked (terms) | 0 (counts only) | The terms forbid scrapers and forbid compiling address directories. Counts were read for sizing. The official API needs a key; none was registered. **Owner decision:** licence the data or get an API key. |

## Phase 0.5 smoke-test record

- UnifiedScraper started with backends `hyperbrowser, firecrawl, requests` after `pip install html2text` was added. Known-good page (oeps.at): success via hyperbrowser, 27.5k chars. Known-bad URL (oeps.at/this-page-does-not-exist-xyz): **returned success=True** with the text "Leider wurde nichts gefunden". So the soft-404 check has to look at page content, not the success flag.
- Detection and parsing were checked against known answers:

| Check | Expected | Actual | Match |
|---|---|---|---|
| WKO parser on hufschmied p1, first record | Kurt Fabsics, 1220 Wien, Lehrbetrieb, website set | same | yes |
| WKO totals vs unique rows (6 categories) | 408/397/398/653/716/907 | identical | yes |
| BLV parser, first 5 equine records vs PDF text | IDs, names, postcodes | same | yes |
| BLV species filter | Equiden/Pferd rows only | 694 rows; the cattle-only VIANCO AG is excluded | yes |
| MV parser counts | site says "über 220 Vereine, über 50 Reiterhöfe" | 216 + 52 | yes (approx.) |
| Hufpfleger flag | barefoot trimmers flagged separately | 10 rows flagged | yes |

## Left to do (time budget used, about 90 minutes)

1. Owner decisions on the blocked sources below. Germany is the largest gap.
2. OEPS list pages through a rendered scrape (AT Vereine and the rated Reitschulen).
3. WKO detail pages, if Firmenbuch numbers or legal form are needed for AT. Each page takes about 4 seconds.
4. Phase 2 Impressum crawl for DE and AT websites (166 rows have a website) to get HRB/FN numbers.
5. Feed, bedding and rug-washing firms (D) in DE and CH have not been sourced. They are not in any accessible register.

## Decisions needed from the owner

1. **FN data (DE A, biggest gap).** FN's robots.txt opts out of AI agents. Do you want to (a) request or licence the FN Betriebe/Vereine list from FN, (b) have a person export it, or (c) accept the gap?
2. **Licensed directory data (DE, CH).** The terms of Gelbe Seiten, Das Örtliche and localsearch forbid compiling lists. Do you want to buy a licensed extract (11880/klicktel, Creditreform, D&B; branches Reitställe, Pferdepensionen, Reitschulen, Hufschmiede, Pferdetransporte, Reitplatzbau)?
3. **Network allow-list.** Allow overpass-api.de / download.geofabrik.de (OSM, ODbL) and fnch.ch / info.fnch.ch?
4. **Zefix.** Register for free ZefixPublicREST credentials, or approve the LINDAS SPARQL endpoint despite its robots.txt?
5. **Paid German register data (Northdata / Handelsregister) for HRB enrichment.** Do you approve spending on this?
