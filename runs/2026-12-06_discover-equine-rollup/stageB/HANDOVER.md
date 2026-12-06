# Stage B handover: equine roll-up market map (themes A, B, D; 11 countries)

Date: 6 December 2026. Authorised by the owner: "Run on A and D and B, include switzerland and austria and lux". Skill: `deal-sourcing-scraper` (repo version). Stopping point per the Stage B contract in `RUN_NOTE.md`: firm lists with source logs and coverage, a merged Excel file, and this handover. No earnings enrichment was done.

## Outputs

- `stageB_equine_firms.xlsx`:
  - **Summary sheet:** firms per country and theme, the high-confidence share, and coverage against the expected universe.
  - **Firms sheet:** 31,833 rows, filterable, 17 standard columns.
- `data/{UK,FR_BE_LU,DE_AT_CH,NL_IE,DK_SE}_firms.csv`: the per-country lists.
- `logs/*_sources.md`: per country, the Source Exhaustion Log, expected universe, coverage, smoke test and blocked sources.
- `raw/`: raw extracts from the Germany, Austria and Switzerland agent (WKO categories, BLV transporters, Mecklenburg-Vorpommern clubs).

## Firms found

A firm tagged "B;D" counts under B only. The D column excludes transporters.

| Country | A | A? | B | D | A coverage | B coverage | D coverage |
|---|---|---|---|---|---|---|---|
| UK | 2,274 | 961 | 465 | 559 | Riding schools about 40–60%; livery unknown | 100% of the APHA Type 2 list | Farrier companies 356 against 2,389 registered individuals |
| IE | 143 | — | 1,035 | 148 | About 95% of AIRE | 100% of the Type 2 register | Farrier register 100% |
| NL | 1,884 | — | 8 | 124 | About 83% by count; 352 confirmed | Low | Farriers about 18% |
| BE | 1,466 | — | 5 | 41 | About 86% (**gate met**) | No count | No count |
| LU | 14 | — | 9 | 0 | Low | Low | None |
| DE | 267 | — | 2 | 4 | About 5% | About 0% | About 0% |
| AT | 953 | — | 1 | 734 | 100% of WKO businesses | About 0% | 706 farriers, above the estimate |
| CH | 0 | — | 676 | 1 | 0% | 100% of the BLV register | About 0% |
| FR | 16,400 | — | 286 | 908 | About 100% of FFE (**gate met**) | About 55% | Farriers 36% |
| DK | 386 | — | 104 | 4 | 380/382 DRF clubs | 100% of Type 2; species not shown | Farriers 0 |
| SE | 781 | — | 360 | 853 | About 95% of SvRF clubs | 100% of permits; species not shown | 852 approved farriers |

## Reading the data (facts, then inferences)

- **The 80% gate:**
  - Met for theme A in FR and BE, and AT (licensed firms).
  - Met for the transporter registers in UK, IE, CH, DK and SE as lists.
  - Met for the farrier registers in IE and SE.
  - Not met for Germany, the largest market, in any theme. The cause is source access (FN robots.txt; directory terms), not time.
- **Different things are counted:**
  - In Sweden, Denmark and Belgium, theme A is mostly clubs: federation members, often associations.
  - In France and Austria it is mostly businesses.
  - In the UK it is mostly limited companies.
  - So country totals do not compare like for like. The `ownership_signal` column separates clubs from companies.
- **Transporter registers do not show species** in DK, SE and FR. Horse relevance is read from the name, so generic-named horse carriers are missed. Many register holders are private horse keepers (CH) or racing yards (UK).
- **Confidence grades were set by four agents and the lead.** Treat "High" as "came from an official register or federation list", not as "verified to be a target".
- **Inference: the UK companies register finds few yards by name.**
  - Only 88 of 453 BHS-approved centres matched a company name.
  - Many yards are sole traders or trade under a different company name.
  - **Implication:** a UK target list needs a website pass or a council licence crawl, not register names alone.

## Decisions needed from the owner (consolidated)

**Costs nothing; your consent only:**
1. **Free register credentials** (no payment, but an account or application per source):
   - Belgium: KBO/BCE open data (free account);
   - Denmark: CVR system-to-system (application);
   - Switzerland: Zefix public REST API;
   - UK: Companies House API key, through the secure credential form only.
2. **Network allowance:** OpenStreetMap (overpass-api.de, download.geofabrik.de) and the Swiss federation sites (fnch.ch). Both were blocked by connection resets.
3. **Browser or manual exports by a person:**
   - FNRS members (NL): the cookie click was refused by this session's permissions, and I did not override it;
   - the FN business list (DE): robots.txt bars AI agents;
   - EquisFair (Wallonia);
   - the OEPS club lists (AT).

**Costs money:**
4. **Licensed data** where directory terms forbid compiling lists:
   - Gelbe Seiten and Das Örtliche (DE);
   - search.ch and local.ch (CH);
   - hitta.se (SE);
   - krak.dk (DK);
   - Pages Jaunes (FR);
   - Gouden Gids (BE, NL);
   - Golden Pages (IE).

   Options: buy (KvK selection, Creditreform, D&B, 11880, Northdata), research manually, or accept the gap.

**Outside contact (needs written authorisation):**
5. **Requests to authorities** for unpublished lists:
   - Type 1 transporters (APHA, NVWA, Irish Department of Agriculture, French départements, Belgian regions, Luxembourg ALVA, Danish FVST);
   - species detail on the DK, SE and FR registers;
   - the SvRF list of clubs that run a riding school.

**Next work rounds:**

6. **Next sourcing work, no new access needed:**
   - website pass on the about 4,100 French register-only écuries, the about 1,500 unconfirmed Dutch stables and the 961 UK "A?" rows;
   - INSEE stock-file filter for French farriers (about 2 GB);
   - crawl of the 678 Swedish club websites;
   - UK council animal-activity licence lists.
7. **Personal data:**
   - Farriers and some permit holders are individuals. Phones, emails and officer names of individuals were left out.
   - Confirm this is the standard you want.

## Phase status

| Phase | Status |
|---|---|
| 0 Source evaluation | Complete in all five strands; Source Exhaustion Logs in `logs/` |
| 0.5 Smoke test | Complete per strand. UK: recall 5/10; precision above 90% for High and Medium rows, about 50% for Low |
| 1 Discovery | Complete within the source limits above |
| 1.5 Seed discovery | Partial (DE/AT/CH seeds; FR grid) |
| 2–3 Website crawl and registry enrichment | Not started (outside this round's contract) |
| 4 Output | Excel merged; no filtering (market mapping) |

## Learnings for the next run

- **France:** the FFE club map runs on a JSON locator endpoint, and the DGAL official lists sit in a public folder. Both are named in `logs/FR_BE_LU_sources.md`.
- **Soft 404:** the scraper reports `success=True` on a missing page (oeps.at), so a missing page must be detected from the page text.
- **UK:** the Companies House bulk file (about 0.5 GB zipped) streams in under a minute. Name rules need SIC guards, or names such as East Riding, Equipment and Horse & Groom slip through.
