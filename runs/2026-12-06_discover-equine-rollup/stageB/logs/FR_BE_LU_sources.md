# Stage B: sources log for France, Belgium and Luxembourg (equine roll-up market mapping)

Run date: 6 Dec 2026. Skill: deal-sourcing-scraper (Pre-flight fixed by the lead: purpose = market mapping; no size thresholds; ownership recorded as a column, never a filter; no exclusions beyond the theme definitions).
Output: `stageB/data/FR_BE_LU_firms.csv` (17 columns as specified; one row per firm per theme; deduplicated within country by normalised name + postcode + theme).

## Result summary (rows in FR_BE_LU_firms.csv: 19,129)

| Country | A (keeping/teaching) | B;D (transporters) | D (farriers, forage, builders, rugs) | Total |
|---|---|---|---|---|
| France | 16,400 (FFE 9,815 + register-only 6,585; 7,896 carry a SIREN, 1,311 FFE rows SIREN-matched by name+postcode) | 286 (DGAL Type 2 equine-named 261 + register 25; incl. 3 flagged self-drive horsebox hire) | 908 (farriers 740; forage/bedding merchants 149, of which only 3 equine-specific by name; arena/stable builders 19; rug washing 0) | 17,594 |
| Belgium | 1,466 (Paardensport Vlaanderen 691, LEWB 637, openingsurengids 138) | 5 (FAVV long-journey) | 41 (farriers 36, arena builders 5 Low) | 1,512 |
| Luxembourg | 14 (FLSE clubs) | 9 (ALVA 2009 list, Low) | 0 | 23 |

Confidence: High 7,784 (official registers), Medium 11,331 (federations/directories with address), Low 14 (search hits, dated list).
Websites present on 6,231 rows (FR 5,869, BE 362). Theme A "écurie" rows from the register are flagged "to verify": the register cannot tell a livery or competition yard from a racing-ownership vehicle or breeder.
Not run: register query "haras" (mostly breeding studs, NAF 01.43Z; lower priority) and "sellerie" (saddlers, outside the themes). Phase 2 (website crawl) and Phase 3 enrichment are left for Stage C.

## Phase 0.5 smoke test (record)

| Check | Result |
|---|---|
| UnifiedScraper backends | hyperbrowser, firecrawl, requests all available (after `pip install html2text`, which was missing). |
| Known-good page (ffe.com) | Scraped via Hyperbrowser, content correct. |
| Known-bad URL (ffe.com/this-page-does-not-exist-xyz) | Returned `success=True` with a "Oups … page introuvable" body. **Success flags cannot be trusted; error pages must be detected from content.** All extraction in this run used structured JSON/HTML endpoints with explicit field parsing, so this did not affect results. |
| FFE locator API `/api/locator/{lat}/{lng}` | Returns the 150 nearest establishments, within about 40 km. Adaptive quadtree grid (60 km cells, split when 150 results don't cover the cell): 452 queries returned 9,835 unique establishments. |
| Detection validation, FFE status codes | Mapping CLAG/CLAF = teaching club pro/association, ORAG/ORAF = organiser pro/association, checked against IFCE *Chiffres clés 2025* (FFE data): teaching clubs pro 4,306 / asso 1,138 vs our CLAG 4,329 / CLAF 1,057; organisers pro 3,035 / asso 1,203 vs our ORAG 2,842 / ORAF 1,162. Within 2–7 %, so the mapping is valid. |
| Detection validation, equine filter on DGAL Type 2 list (no species column) | Random 30 included names: 30/30 clearly equine (precision ~100 %). Random 40 excluded: general hauliers, couriers, pet carriers, poultry/cattle farms. Recall is not measurable: horse carriers with generic names ("TRANSPORTS X") are missed. |
| recherche-entreprises API | Works, but the proxy often drops the TLS connection (`ws_closed_mid_exchange`, connection reset). The harvester uses retry/back-off and resumes per page. Hard cap: page × per_page ≤ 10,000 per query. Multiple NAF codes can be passed comma-separated. |

## Expected universe and coverage

| Country / theme | Expected universe | Basis | Found | Coverage | Gate (80 %) |
|---|---|---|---|---|---|
| FR A | 9,682 FFE establishments (2024); 13,379 IFCE sport/leisure enterprises (2022), of which 5,719 employers | IFCE *Chiffres clés 2025* (R1_demand.md, R3_keeping_trades.md) | 9,815 FFE + 6,585 register-only = 16,400 | FFE ~100 %; against IFCE 13,379 nominally >100 % (includes associations, organisers and some breeding/racing écuries not in the IFCE sport/leisure count) | **Met** |
| FR B | No official count of equine transporters. Inference: about 500 Type 2 holders carry horses (UK ratio 336/1,192 = 28 % applied to the 1,764 French Type 2 holders); Type 1 unknown | DGAL list + R4_supply_trades.md UK ratio | 286 | ~55 % of the Type 2 inference; Type 1 not measurable | **Not met** (no species field; Type 1 lists unpublished) |
| FR D farriers | 2,044 farrier enterprises (IFCE 2022) | R1_demand.md | 740 | 36 % | **Not met** (sole traders without "maréchal" in name or enseigne are invisible to keyword search) |
| FR D forage, builders, rugs | No count | — | 149 / 19 / 0 | n/a | Not measurable |
| BE A | About 1,700 federation clubs (Paardensport Vlaanderen ">1,000 local clubs" (2019) + LEWB "plus de 700"); Flanders economic study: ~345 manèges and livery yards | R1_demand.md; lewb.be | 1,466 (federations 1,328) | ~86 % of the club universe; Flanders PSV tags 232 livery + 94 manege against the 345 economic count | **Met** (federation-based; legal form/KBO number missing until KBO is unblocked) |
| BE B | Unknown (Type 1 lists regional, unpublished) | FAVV | 5 | n/a | **Not met** |
| BE D | Unknown (farriery not regulated in BE) | — | 41 | n/a | Not measurable |
| LU A | Unknown; FLSE lists 14 clubs; commercial yards (e.g. Kandel Frères ~120 boxes, Bouferterhaff) are partly outside FLSE | flse.lu; search results | 14 | Low (estimate <50 % of yards) | **Not met** (Editus and the ministry pension register are blocked) |
| LU B/D | Unknown | ALVA 2009 | 9 | n/a | Not met (list stale) |

## Source exhaustion log

### France

| Source | Type | Theme | Status | Firms | Blocker and proposed resolution |
|---|---|---|---|---|---|
| FFE club locator (JSON endpoint behind ffe.com/trouver-un-club) | Trade association / federation | A | Extracted | 9,815 rows (9,835 records before dedupe) | None. robots.txt allows; Content-Signal ai-train=no (we do not train; reference use only). Gives name, address, phone, website, FFE status, labels. No SIREN. |
| recherche-entreprises.api.gouv.fr (SIRENE/RNE, Etalab open licence) | Regulatory register | A, B, D | Extracted (keyword × NAF queries; 31 queries run, "haras" and "sellerie" not run) | 6,585 A-only + 1,311 SIREN matches to FFE rows; 25 B; 908 D | Flaky through the proxy (handled with retries). Keyword search on names/enseignes plus NAF filters. NAF 93.19Z and 85.51Z alone are too broad (>10,000 results, not equine-specific). Sole-trader farriers trading under a personal name with no "maréchal" enseigne are not findable by keyword. Resolution: an INSEE SIRENE stock-file download filtered on APRM (artisan trade code) would capture them; not done this run. |
| DGAL list of authorised transporters Type 2 (SPA2_TRANSPORTEUR_TYPE2.pdf, dated 06/12/2026) | Regulatory | B, D | Extracted (equine subset by name) | 264 equine-named of 1,764 holders | No species column. Resolution: ask DGAL/DDPP for the species field, or cross-match SIRETs to NAF via SIRENE (01.43Z, 93.19Z, 49.41A) in Stage C. |
| DDPP Type 1 transporter lists | Regulatory | B | Blocked (not published) | 0 | DGAL index publishes no Type 1 list; Type 1 authorisations are held per département. Resolution: owner decides whether to request them by email from DDPPs (no contact made). |
| IFCE / SIRE | Regulatory / statistics | A, B, D | Partial (counts only) | 0 | Used for universe counts only; IFCE has no public establishment-level list. |
| Pages Jaunes | Commercial directory | A, B, D | Blocked | 0 | robots.txt disallows `/annuaire/chercherlespros`; 403 bot protection. ToS forbid extraction. **Owner decision needed** (licensed data purchase, e.g. Solocal/Kompass, or accept gap). |
| Farrier associations (UFMF etc.) | Trade association | D | Blocked (no public directory found) | 0 | UFMF exists as an association (SIRENE) but no member directory was found online. Resolution: INSEE stock-file APRM filter (above), or ask the association. |

### Belgium

| Source | Type | Theme | Status | Firms | Blocker and proposed resolution |
|---|---|---|---|---|---|
| KBO/BCE Open Data (NACE-BEL 93.191, 85.510, 01.430, 01.620) | Regulatory register | A, B, D | Blocked (free account login required) | 0 | `download_kbo_opendata.py` needs a kbopub.economie.fgov.be account; none provided, and per instructions none was created. **Owner decision:** create a free KBO Open Data account and provide credentials, then run `process_kbo_download.py` with NACE 93.191/85.510/01.430/01.620/49.410. |
| Paardensport Vlaanderen club search (zoekrobot) | Trade association / federation | A | Extracted | 691 | None (robots allows). Activity tags: PENSION = livery 232; manege 94; group lessons 171; hippotherapy 89. |
| LEWB / Equiclub club search (equiclub.be, iframe behind lewb.be) | Trade association / federation | A | Extracted | 637 (site says "plus de 700") | None (robots allows; 10 s crawl-delay respected). |
| openingsurengids.be (maneges, hoefsmederijen; paardenwinkels evaluated) | Commercial directory | A, D | Extracted | 138 maneges added after dedupe; 36 farriers | Horse shops (147) are retail tack shops, outside the themes, so not loaded. |
| Gouden Gids / Pages d'Or | Commercial directory | A, B, D | Blocked | 0 | Incapsula bot wall (403). Not circumvented. **Owner decision** (licensed data, or accept gap). |
| FAVV/AFSCA long-journey transporters 12.3.1 (dated 1/12/2026) | Regulatory | B, D | Extracted (equine subset by name) | 5 equine-named of 34 entries | No species column. Short-journey (Type 1) authorisations are regional (Departement Omgeving, SPW, Brussels Environment) and not published. Resolution: owner may request them. |
| EquisFair (Walloon equine cluster) member list | Trade association | D | Blocked | 1 (via search snippet) | Member pages return 403/404 to automated fetch. Resolution: manual browser export by the owner. |
| Seed web search (arena builders, forage) | Search | D | Partial | 5 | bsearch.be is 403. No Belgian forage-merchant directory found. |

### Luxembourg

| Source | Type | Theme | Status | Firms | Blocker and proposed resolution |
|---|---|---|---|---|---|
| FLSE club list (WordPress REST `wp-json/wp/v2/club` plus club pages) | Federation | A | Extracted | 14 (43 posts are language duplicates) | Clubs are asbl; the operating yard behind each is not always named. |
| ALVA/ASV "relevé des moyens de transport agréés" | Regulatory | B, D | Partial (dated 16 Sep 2009) | 9 company-named entries authorised for equines (natural-person farmers excluded) | Stale. Resolution: request the current list from ALVA (owner decision). |
| Ministry list of authorised animal boarding establishments ("relevé des pensions au GDL", Jan 2025) | Regulatory | A | Blocked (URL now 404) | 0 | Found via search (names Kehlen, Kandel Frères, Mathëllef etc.) but the file has been moved. Resolution: owner locates the current file on agriculture.public.lu or requests it. |
| editus.lu (categories "centre équestre" 6490p, "pension chevaux" 1520p, "maréchal-ferrant" 1377p) | Commercial directory | A, D | Blocked | 0 | 403 to plain requests; a rendered fetch through the scraper service was refused by this session's permission policy. **Owner decision.** Probably the best LU commercial source. |
| Luxembourg Business Registers (lbr.lu) | Regulatory | A, B, D | Not attempted | 0 | No free search API; terms restrict automated use. Use in Stage C for single lookups only. |

## Items needing the owner's decision

1. **KBO/BCE Open Data (BE)**: free account needed. Provide credentials (or allow account creation) to add KBO numbers, legal form and NACE-based firms (93.191/85.510/01.430/01.620/49.410). This is the largest single gain for BE A/B/D.
2. **Pages Jaunes (FR), Gouden Gids (BE), Editus (LU)**: bot-protected and/or robots-disallowed, so not circumvented. Options: buy licensed extracts (Solocal/Kompass/Editus), allow an approved browser session, or accept the gap (mainly D-theme merchants/builders and LU yards).
3. **Type 1 transporter lists** (FR DDPPs, BE regions, LU ALVA current list): only obtainable by request. Approve outreach to the authorities, or accept B coverage at Type 2 level only.
4. **FR farriers (36 % coverage)**: next step without new permissions is an INSEE SIRENE stock-file download filtered on NAF 01.62Z plus artisan code (APRM) for maréchalerie. Approve the ~2 GB download in Stage C.
5. **LU ministry register of authorised animal boarding establishments** (Jan 2025 PDF, now 404): owner to locate the current file or request it from the Ministry of Agriculture.
6. **EquisFair cluster member list (BE)**: 403 to automated fetch; manual browser export by the owner would add Walloon D-theme firms.
