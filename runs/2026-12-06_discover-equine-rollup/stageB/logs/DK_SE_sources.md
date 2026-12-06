# Stage B: Denmark and Sweden source log (themes A, B, D)

Run date: 6 Dec 2026. Purpose: market mapping. No size thresholds. Ownership is recorded as a column, never used as a filter.
Output: `stageB/data/DK_SE_firms.csv`, with 2,465 rows after deduplication by country, normalised name and postcode (2 merges).

## 1. Result summary

| Country | Theme | Rows | Main source | Expected universe (basis) | Coverage reached |
|---|---|---|---|---|---|
| SE | A | 781 | SvRF club finder: 764 clubs, each with org no. Also 17 riding centres from the SJV transporter register | SvRF says "cirka 800 föreningar" (ridsport.se, Nov 2026). There are 435 riding schools, 312 of them club-run (SOU 2025:58 via R3). Commercial livery universe not established; R1 has 76,800 places keeping horses and about 20,000 horse businesses (LRF 2020). | Federation clubs: 764/~800, about 95%. Riding schools: the 312 club-run schools should be inside the 764, but SvRF does not flag which clubs run a school (only 2 have "ridskola" in the name). Non-club riding schools (about 123): very few found. Commercial livery: unknown/low. **Gate met for clubs only.** |
| SE | B | 360 | Jordbruksverket transporter register, 2,059 permits, all extracted | No count of horse transporters exists. hitta.se "Hästtransporter" returns 452 hits, but these include trailer and caravan dealers (count only). | Register 100% extracted. The register shows no species, so equine relevance comes from the name. 8 rows are clearly commercial horse transporters, 72 are livestock or general hauliers with horse coverage unverified, 259 are equine yards, trainers or dealers holding a permit, and 21 are vehicle hire/sellers. 40 holders carry the hire/seller flag ("Uthyrare/Försäljare"). **Gate not met for "commercial horse transporters".** |
| SE | D | 933 | Jordbruksverket approved farriers: 852 unique people (877 list rows). Also 81 transporters (B;D) and 1 builder seed | Approved farriers: 425 in 2020 (R2/R5). Most working farriers are not approved (Svensk Hov, 2026). hitta.se "hovslagare" returns 376 hits. SCB SNI 01.620 (services to animal husbandry, all species) has 5,116 firms in 2025, of which 4,563 have 0 employees and 553 have 1+. SCB SNI 01.430 (horse breeding) has 2,016. | Approved register: 852/852 = 100%. This is double the 2020 figure, probably driven by the title protection due from 2030. Non-approved farriers, barefoot trimmers ("hovvårdare", 5 hitta hits), feed/bedding, arena builders and rug wash: not covered (1 seed only). **Gate met for approved farriers only.** |
| DK | A | 386 | Dansk Ride Forbund "Find klubber": 382 clubs. Also 6 riding centres from the FVST Type 2 list | "ca. 470 rideklubber" (older FVST report, via R3). DRF's live finder now shows 382 (Sjælland 128, Bornholm 5, Fyn 33, Jylland 208, other 8). Independent riding schools and pensionsstalde: unknown number. DST 2024: DB07 85.51 sport/leisure teaching has 1,146 firms and 93.19 other sport has 903 (all sports, no horse split). | DRF: 380 of 382 rows, about 100% of the current federation list (81% of the older ~470 figure). Independents: about 6 found. **Gate met for clubs; not met for independent yards.** |
| DK | B | 104 | FVST list of authorised transporters for long journeys (Type 2), 271 entries, all extracted (list dated 06-12-2026) | No horse-transporter count exists. The Type 1 (short-journey) list is not published. | Type 2 list 100% extracted. Of its 271 entries: 5 clearly horse transporters, 24 livestock or specialist hauliers (horse coverage unverified), 74 equine yards or dealers, 14 non-equine (pigs, fish, dogs) excluded, and 154 natural persons or unclear names excluded. **Gate not met: Type 1 list blocked.** |
| DK | D | 34 | The 30 transporters (B;D) and 4 seed hits (arena, rug wash) | No farrier register exists; no regulation found (R2). DST 2024: DB07 01.62 services to animal husbandry has 634 firms and 01.43 horse breeding has 447. | Farriers: 0 found (blocked). Other D sub-trades: seeds only. **Gate not met.** |

Overall, the 80% market-mapping gate is met only for (a) federation clubs in both countries, (b) Swedish approved farriers and (c) the two transporter registers as registers. It is not met for commercial livery and riding schools outside the federations, for horse attribution within the transporter registers, for Danish farriers, or for D sub-trades other than farriers. Section 4 lists what each gap needs.

## 2. Source Exhaustion Log

### Sweden

| Source | Type | Status | Firms | Blocker and proposed resolution |
|---|---|---|---|---|
| Svenska Ridsportförbundet, "Hitta en ridklubb" (ridsport.se; IdrottOnline JSON endpoints `/appresource/.../search` and `/organisation`) | Trade association / federation | Extracted | 764 (A) | None for the clubs. The finder has no riding-school flag, and no public "hitta ridskola" finder exists. Fix: (1) a Phase 2 crawl of the 678 club websites for lesson/ridskola keywords (about 1 h), or (2) ask SvRF for its list of 435 schools (owner decision: this is contact with an association). Mobile phone numbers were not copied. |
| Jordbruksverket, approved farriers per län (jordbruksverket.se/.../godkanda-hovslagare) | Regulatory | Extracted | 852 (D) | Entries are natural persons, and phone numbers are published with consent. I kept name, place and län, and left out phone numbers. The list does not show multi-farrier firms or apprentices. |
| Jordbruksverket, database of approved transporters (etjanst.sjv.se/asken/.../visaTransportorer.jsp, JSF paging) | Regulatory | Partial (attribute missing) | 2,059 permits; 362 equine/transport-relevant kept (B) | The register shows no species and no address. Fixes: (1) ask Jordbruksverket for the subset authorised for horses (owner decision); (2) enrich the kept names via Bolagsverket/websites in Phase 3. The "Uthyrare/Försäljare" flag (40 holders) is recorded as a hire flag. |
| SCB Företagsregister FDBR07N (API), SNI 01.430, 01.620, 85.510, 93.120, 93.199 for 2025 | Statistics (counts only) | Extracted (counts) | n/a | Counts only, no firm names. SNI has no livery code; riding schools fall in 85.510/93.120/93.199, which cover all sports. |
| hitta.se | Commercial directory | Blocked (terms) | 0 extracted; hit counts only | The terms (section 2) forbid copying, downloading or mass collection of content. I used single searches for counts only: hästtransporter 452, hovslagare 376, ridskola 318, stallplats 41, ridbana 26, kutterspån 14, hovvårdare 5, hästsläp uthyrning 3. Fix: a licensed dataset (e.g. Enento/Bisnode, Dun & Bradstreet), bought only if the owner approves. |
| eniro.se | Commercial directory | Not attempted | 0 | Probably the same terms position as hitta (same market). Owner decision needed before any use. |
| allabolag.se | Commercial directory / company database | Not attempted | 0 | Time. It would be useful for enriching org numbers and financials of kept names, with a terms check first. |
| Svensk Hov member register (svenskhov.se/internt-medlemsregister) | Trade association | Blocked (login) | 0 | Members only. Hovslagarnas Riksförening Sverige (formed 2024) and Svenska Hovslagareföreningen: no public member list found. |
| Industry ranking or almanac | Ranking | Does not exist (not found) | 0 | None found for SE equine services. SOU 2025:58 is the only sector-wide source. |
| Web search seeds (Phase 1.5) | Search hits | Partial | 1 (Borga) | Search yield was poor; most hits were directory pages under the terms restrictions above. |

### Denmark

| Source | Type | Status | Firms | Blocker and proposed resolution |
|---|---|---|---|---|
| Dansk Ride Forbund, "Find klubber" (rideforbund.dk/go/klubber/find-klubber, 13 pages plus detail pages) | Trade association / federation | Extracted | 380 (A) | None. The DRF page shows no CVR; this could be filled through CVR lookup (see the next rows). Board members' names and e-mails were not copied. |
| Fødevarestyrelsen, authorised transporters for long journeys, Type 2 (pub.fvst.dk PDF, updated 06-12-2026) | Regulatory | Extracted | 271 entries; 103 kept (B) | The list shows no species. The Type 1 (≤8 h) list is not published. Fix: an aktindsigt (access-to-documents) request to FVST for the Type 1 list and species (owner decision). |
| CVR, Erhvervsstyrelsen "System-til-system" distribution | Regulatory company register | Blocked (credentials) | 0 | Needs credentials from Erhvervsstyrelsen, which are free but need an application. I did not register. Owner decision: apply, then pull branchekode 01.43.00, 01.62.00, 85.51.00 and 93.19.00 with addresses. |
| datacvr.virk.dk search; cvrapi.dk | Regulatory (UI) / API | Not used | 0 | datacvr is an interactive app; bulk branche extraction belongs on the S2S distribution above. The free cvrapi.dk tier is rate-limited and meant for single lookups; it is suitable only for spot-enriching kept names. |
| Danmarks Statistik API (ERHV1, GF12) | Statistics (counts only) | Extracted (counts) | n/a | 2024 firms: 01.43 = 447, 01.62 = 634, 85.51 = 1,146, 93.19 = 903. Workplaces (arbejdssteder): 01.43 = 363, 01.62 = 618. No horse split for 85.51/93.19. |
| krak.dk / degulesider.dk | Commercial directory | Blocked (Cloudflare challenge; terms) | 0 | Every category request returned "Just a moment… Enable JavaScript". I did not bypass a bot challenge on a directory whose terms probably forbid scraping. A search snippet shows krak "ridebaner" holds 28 firms near the searched area. Fix: a licensed dataset, or manual work (owner decision). |
| Danish farrier association ("Danske Hovslagere" / hovslagerlaug) | Trade association | Not found | 0 | No website or member list found in 2 searches and 5 domain probes. There is no regulator (R2). Fix: CVR S2S on branchekode 01.62.00 with keyword filtering, or a licensed directory. |
| Industry ranking or almanac | Ranking | Does not exist (not found) | 0 | None found. |
| Web search seeds (Phase 1.5) | Search hits | Partial | 5 | Midtsjællands Hestetransport (may have ceased), DækkenService.dk, Specialvask.dk (rug wash), RIDEBUND.DK ApS (CVR 34083207, arena), Gustavsen Anlæg (arena). The poidata.io and rentech "riding schools in Denmark" datasets are paid and not used (poidata returned 403). |

Stopping criteria: every source type was attempted and logged. The federation and register sources were exhausted in one pass, because each is a complete list with no further pages. Seed searches returned fewer than 3 new firms per round, so seed discovery was stopped. This follows the skill's rule: when overall discovery is exhausted, report the gap with counts.

## 3. Phase 0.5 smoke test record

- `UnifiedScraper()` loaded its keys from `scripts/.env`; no key values were printed. Available backends: `['hyperbrowser']`. The first run failed because `html2text` was missing; I installed it with `bs4` and `lxml`.
- Good URL: `https://www.ridsport.se` gave success=True through hyperbrowser, 12,489 chars of markdown.
- Bad URL: `https://www.ridsport.se/this-page-does-not-exist-xyz` gave success=False. All backends were tried, last error HTTP 404, so the error detection works.
- I did the extraction with plain `requests` through the proxy, because every source was static HTML, JSON or PDF. Delays were 1.1–1.2 s between requests. I checked robots.txt for ridsport.se and hitta.se; the paths I used are not disallowed.
- Known-answer validation of the classifiers (10 of 10 correct):

| Record | Expected | Result |
|---|---|---|
| Albo Ridklubb (SvRF) | A, Kivik 27737, org 802444-0748 | Match |
| Albertslund Rideklub (DRF) | A, 2620 Albertslund | Match |
| VAGNS HESTETRANSPORT (FVST) | B;D commercial horse transporter | Match |
| ODENSE INTERNATIONALE HESTETRANSPORT ApS | B;D commercial horse transporter | Match |
| Egene Ridecenter ApS (FVST) | A;B | Match |
| ESS HÄSTTRANSPORTÖR AB (SJV) | B;D commercial horse transporter | Match |
| BETTE GRIS ApS / Hendrix Genetics Swine | excluded (non-equine) | Match |
| A BAER REN & VILT AB | excluded | Match |
| Mörbylånga Åkeri AB (hire flag Ja) | B;D with hire flag | Match |
| Kungsbacka Ridklubb (Årets ridskola 2026) | A, org no. present | Match. The riding-school status is not flagged, which is a known limitation. |

## 4. Blocked items needing the owner's decision

1. **DK CVR System-til-system access.** The credentials are free but need an application to Erhvervsstyrelsen. This is the only route I found to enumerate DK independent yards, farriers and D firms by branchekode. Without it, DK A-independents, DK farriers and DK D stay largely blank.
2. **Commercial directories (hitta.se, eniro.se, krak.dk, degulesider.dk).** Their terms or anti-bot measures block extraction. The options are to buy a licensed extract (Enento/Bisnode or D&B), to do manual research, or to accept the gap.
3. **Regulator requests.** (a) Jordbruksverket: which permit holders are authorised for horses. (b) FVST: the Type 1 transporter list and species, via aktindsigt. Both are requests to authorities, not contact with businesses, but they need owner approval.
4. **SE riding-school identification.** Either crawl the 678 club websites (next step, about 1 h, no contact), or ask SvRF for its list of 435 schools (owner decision).
5. **Personal data.** The CSV has 852 Swedish farriers as natural persons, from a register they consented to appear on, plus about 150 transport-permit holders under personal names. Phone numbers, e-mails and board-member names were left out. Please confirm this handling is acceptable for the deal file.

## 5. Left undone (time)

- No Phase 2 or Phase 3 enrichment: CVR numbers for DRF clubs, websites and addresses for transporter-register names, size signals. The size_signal column is mostly empty.
- No sourcing for SE inackordering/stallplats or DK opstaldning beyond federation clubs, and none for feed/bedding merchants (hö, hösilage, spån; hø, halm, wrap, spåner) or fencing.
- No eniro.se or allabolag.se terms check.
