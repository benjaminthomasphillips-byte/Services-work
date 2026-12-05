# Prompt: equine roll-up opportunities, idea assessment then deal sourcing

Written 5 December 2026. Paste everything below the line into a Claude Code session that has these two repositories attached:

- `benjaminthomasphillips-byte/new-idea-assessment`, which holds the idea-assessment method and its skills;
- `benjaminthomasphillips-byte/Services-work`, where the run is saved.

The prompt adds no method rules of its own. It starts the method's **Discover** block, stops for Ben at the decision page, and then runs the **deal-sourcing-scraper** on the candidates Ben picks.

Fill in the settings first. A setting marked "not stated" stays unset. The run treats it as an open question for step 0 and does not invent a value. An earlier run emptied a shortlist on thresholds the AI had made up.

---

## Settings (Ben edits these)

- **THEME:** roll-up opportunities in the equine industry.
- **INTENDED USE:** a shortlist of equine roll-up candidates, so Ben can choose one or two to source targets for.
- **GEOGRAPHY:** not stated. Ask at step 0. The recommended reading is UK first, with one or two other countries compared on the same rows.
- **CHEQUE SIZE / PLATFORM SIZE:** not stated.
- **SCRAPE THRESHOLDS (employees, revenue):** not stated. Set these at the Stage B checkpoint, not before.
- **WHO PAYS:** consumer-paid (horse owners) and business-paid lines are judged on equal terms. Ben's instruction for this run (5 December 2026): "dont worry about b2c vs b2b". This replaces, for this run only, the evaluation preference in the `map-activity-before-solution` note. Record it in `00_BRIEF.md` as confirmed scope.
- **OWNERSHIP:** existing PE, corporate and AI buyers go in a column. They are never used as a filter in Stage A.
- **OUTPUT:** `Services-work/runs/<YYYY-MM-DD>_discover-equine-rollup/`, on this session's branch. Runs are not committed to `new-idea-assessment` (see its `CLOUD.md`).

## Stage A: idea assessment (Discover mode)

1. **Use the `idea-assessment` skill.** Read, in this order:
   - `CLOUD.md` in the `new-idea-assessment` repository, because this is a cloud session;
   - `START_HERE.md` and `OWNER_NOTE.md`;
   - `.claude/memory-snapshot/MEMORY.md`, then the notes it lists that bear on this task. At least these:
     - `rollup-reference-not-vertical`;
     - `discover-from-signals-not-sectors`;
     - `map-activity-before-solution`;
     - `stay-on-governing-question`;
     - `use-method-by-default`;
     - `discount-incumbent-digital-claims`;
     - `summary-overstates-evidence`;
   - `_shared/OWNER_STANDARDS.md`.

   Then follow the **Discover** block in `07_LAUNCH.md`, with the theme and intended use above. The method governs wherever this prompt is silent.

2. **Frame the ask first (method step 0).** "Equine roll-up" can be read several ways, and the readings lead to different propositions. Some of them:
   - one fragmented trade, consolidated (vets, farriers, livery, feed merchants, transport, tack and saddlery, therapists, insurance broking, and others);
   - a cross-trade roll-up built around the horse owner's recurring spend;
   - a regional cluster of different equine services;
   - an AI-enabled roll-up, where the mechanism is the point and equine is one application;
   - the large-cap route: taking a scaled equine incumbent private.

   Run the quick searches for existing players. Then ask Ben one to three multiple-choice questions, covering at least geography and which readings are in scope, before writing `00_BRIEF.md`. Treat any segment Ben names as a lead, not the scope.

3. **Map the activity before ranking anything.**
   - Start from what a horse owner, yard or stud must buy over a year.
   - Segment by the distinctions that change the economics, with customer and payer columns on each line.
   - Much equine spend is paid by individual owners. That is neither a plus nor a minus here (see WHO PAYS). Judge each line on its economics: whether spend recurs, how fragmented the trade is, what a group can actually capture, and the exit.

4. **Discover from signals, not a preset list.** Use the `03` starting points country by country:
   - business-transfer marketplaces;
   - registers with ageing owners;
   - licence registers;
   - capacity rationing and complaints;
   - trade press reading filed accounts.

   Existing consolidators go in a column. Crowding is a question about price and entry, not a reason to exclude.

5. **Compare on equal terms.** Give each candidate segment or route the same budget and the same columns before developing any one of them. Name the deciding variable in the round contract, and show coverage beside any ranking.

6. **Write the outputs:**
   - `PROPOSITIONS.md`, with at least three propositions;
   - quick assessments on the strongest two to four, because the intended use is a shortlist;
   - an independent conclusion audit (method 7.1);
   - `DECISION.md` on format section 14.

7. **Stop at `DECISION.md`** and close as `START_HERE.md` step 7 says. If Ben does not reply, the run is parked.

## Stage B: deal sourcing (only for candidates Ben picks)

1. Use the `deal-sourcing-scraper` skill from `new-idea-assessment/.claude/skills/`; it is newer than the synced copy. Read its `SKILL.md` and `country_profiles/` for each country in scope. If no profile exists for a country, use `template.md`.
2. Answer its pre-flight questions from Ben's choices on `DECISION.md`. The default purpose is **market mapping**, which tiers on data completeness only. Size and ownership thresholds apply only if Ben sets them at this checkpoint. If he doesn't, keep ownership as columns.
3. Follow its mandatory gates: the source coverage gate (Phase 0) and the API and detection smoke test (Phase 0.5). For equine, the sources to evaluate include:
   - professional registers (farriers, vets treating horses, approved riding centres);
   - trade-association member lists;
   - local-authority licences for riding establishments and livery;
   - Companies House by SIC code.

   Check each one's terms before scraping it. Sole traders and partnerships with no company number stay in the list and are marked "unincorporated".
4. **Keys.**
   - The scraper's Hyperbrowser and Firecrawl keys load from the skill's `scripts/.env`, as `CLOUD.md` describes. Don't copy them anywhere.
   - If a Companies House key is needed, ask Ben through the secure credential form, never in chat.
5. **Outputs for each candidate:** the tiered Excel file the skill produces, a handover note in the skill's template, and a one-page summary. The summary compares the universe found with the Stage A estimate and says whether the scrape changes the view on `DECISION.md`.

## Boundaries for both stages

- No outside contact. Answer what the desk can, and name what only a person could.
- Don't amend the method, the format or the skills during the run. Put proposed changes in `RUN_NOTE.md`.
- Commit and push the run folder to this session's branch of `Services-work`. If any shared file in `new-idea-assessment` is changed, say so prominently in the closing message.
