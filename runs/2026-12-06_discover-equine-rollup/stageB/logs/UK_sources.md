# Stage B sources: United Kingdom (themes A, B, D)

Run: 6 December 2026, main session. Output: `data/UK_firms.csv` (17 standard columns).

## Pre-flight (fixed in 00_BRIEF.md amendment)
Market mapping; no size thresholds; ownership as a column; no exclusions beyond the theme definitions.

## Source Exhaustion Log

| Theme | Source | Type | Status | Firms | Blocker and proposed resolution |
|---|---|---|---|---|---|
| A, B, D | Companies House bulk file `BasicCompanyDataAsOneFile-2026-12-06` (all active companies; name keywords plus SIC codes) | Regulatory (register) | Extracted | 16,870 equine-word name hits screened; 4,248 kept across A/A?/B/D | Only incorporated firms. Sole traders and partnerships, the majority of riding schools (BEF audit), are absent. Companies House API (officers, filing history) needs a free key: not requested in this round. |
| B | APHA Type 2 (long-journey) transporter authorisations, valid 2 Nov 2026 | Regulatory | Extracted | 336 horse entries: 128 specialist by name, 122 general hauliers or individuals, 40 racing yards, 46 air/sea carriers (excluded as not targets); 290 in the file | Type 1 (short-journey, under 8 h) authorisations are not published. Resolution: FOI request to APHA, which is outside contact and needs the owner's authorisation. |
| A | BHS approved riding centres and livery yards (494 directory pages listed in bhs.org.uk sitemap; `/api` disallowed by robots.txt, so not used) | Trade association | Extracted | 453 UK centres (41 overseas dropped); 88 matched to a Companies House row by name, 365 added | Page does not say reliably whether livery, riding school or both. |
| A | BEF riding-school audit (1,028 identified) and local-authority animal-activity licence lists (England 2018 Regulations) | Trade association; regulatory | Not extracted | — | BEF list not published. Licences sit with about 300 councils, each publishing differently: a council-by-council crawl is a later round. |
| A | ABRS, British Riding Clubs (334 club pages in BHS sitemap) | Trade association | Not extracted | — | Riding clubs are members' clubs, not operators. ABRS not attempted for time. |
| D | Farriers Registration Council register (2,389 registered to practise, 31 Dec 2025) | Regulatory | Count only | — | The register lists individuals (personal data); not copied. The Approved Training Farrier list (138, the best marker of farrier businesses with apprentices) sits behind the MyFRC login: not used. |
| D | Forage, bedding, arena, stable and fencing firms | Commercial directories (Yell, Thomson, Checkatrade) | Not attempted | — | Only Companies House names are used. Many such firms carry no equine word in their name: a directory pass is a later round. |

## Expected universe and coverage

| Theme | Expected universe (basis) | Found | Coverage |
|---|---|---|---|
| A riding schools | 1,028 identified (BEF audit) to 1,497 or fewer (BHS, 2026) | 327 company names say riding school or centre; 453 BHS approved centres; 1,107 other equine companies with sport or boarding SIC (precision about 50%) | Not computable for livery. For riding schools, roughly 40–60% if BHS and named companies overlap little. **Below the 80% gate.** |
| A livery | No count found in round 1 | 290 named livery companies, plus the above | Unknown |
| B horse transport | APHA Type 2 horse authorisations: 336 | 290 non-carrier entries plus 175 equine-named transport or horsebox-hire companies | 100% of the Type 2 list. Type 1-only operators unknown. |
| D farriers | 2,389 registered individuals; firm count unknown | 356 farrier companies (names) | Firms with a company: unknown share. Most farriers trade as sole traders. |
| D other trades | Unknown | 192 (construction 122 incl. 70 SIC-only Low; forage 47; arenas 19; rug care 2) | Very low (inference) |

## Smoke test (Phase 0.5)

- **Recall on 10 known UK answers:**
  - Found: Preston Horse Transport (Bell Fold), Peden Bloodstock, Luck Greayer Bloodstock Shipping, KJD Horsebox Hire, Wellington Riding.
  - Missed: Stonecroft Equestrian Centre and Barrack Livery Yard (both listed for sale in round 1), Hartpury, Oldencraig, Tredstep.
  - Result: 5/10. Misses trade under company names without the yard name, or are not companies.
- **Precision, random 40 rows:**
  - Name-explicit A rows (livery, riding, centre, stables) and APHA rows were correct.
  - SIC-only A rows were about half riders, coaches or agents; they were downgraded to Low and flagged.
  - Estimated precision is above 90% for High and Medium rows, and about 50% for Low.
- **Gate:**
  - The skill's 90% accuracy test passes for High and Medium rows only.
  - Name matching to Companies House is weak: only 88 of 453 BHS centres matched by name, about 19%.

## Decisions for the owner

1. **Coverage gaps (A, D):** accept them for this mapping round, or authorise a council licence-list crawl (A) and a directory pass (D).
2. **Companies House API key:** this would allow officer ages (succession signal) and the accounts history. Ask for it through the secure credential form only.
3. **APHA Type 1 list:** an FOI request is outside contact, so it needs written authorisation.
