# Prompt: find and test roll-up ideas in the equine industry

Paste everything below the line into a Claude Code session that can search the web, start sub-agents and use the `deal-sourcing-scraper` skill. Fill in the settings first; every one has a default, so the run does not need to stop and ask.

The run has two parts. Part 1 is idea assessment: find the roll-up ideas worth having and rank them. Part 2 runs the deal-sourcing scraper on the one or two ideas Ben picks. There is a checkpoint between them. Part 2 is not started until Ben has chosen.

Rough cost: Part 1 is about 6 to 8 sub-agents. Part 2 depends on the size of the universe; a UK scrape of one sub-sector is typically a few hundred firms and a few hours of run time.

---

## Settings (Ben edits these; defaults apply if left alone)

- **GEOGRAPHY:** UK first. Ireland and the Netherlands as a second look only if a UK idea is already consolidated.
- **TICKET:** platform buy of £1m to £5m EBITDA, bolt-ons of £0.2m to £1.5m EBITDA. Use these to judge whether enough targets exist.
- **TARGET SIZE FOR SCRAPE:** 5 to 100 employees, or turnover £0.5m to £15m where filed.
- **OWNERSHIP FILTER:** exclude firms already owned by PE, a corporate group or a franchise. Keep founder-owned and family-owned firms. Flag owners likely to be over 55 where it can be seen.
- **AI LENS:** yes. Ask of each idea whether an AI-native operating model (see `runs/2026-11-24-ideal-model/architecture-v3.md`) changes the economics of the roll-up, and how. Don't let this lens decide the ranking on its own.
- **IDEAS TO CARRY INTO PART 2:** 2.
- **CHECKPOINT:** yes. Stop after Part 1 and show Ben the ranked list.
- **OUTPUT FOLDER:** `runs/<today's date>-equine-rollup/`.

## 1. The job

Ben invests in and helps run services businesses. He wants to know whether there is a good roll-up to build in the equine industry, and if so, which one and who the targets are.

He wants a view he can act on and argue with, not a market report. A good result says which ideas are worth chasing, which are already taken, which are traps, and why. It ends with real company names.

## 2. How to work (Ben's standing rules)

- Plain English, British spelling, short sentences.
- For any claim the ranking rests on, give: the claim; the mechanism and who gains; what is visible today; the strongest counter-argument; what follows. Label it **[seen]**, **[reasoned]** or **[conjecture]**.
- Reason forward where evidence is thin. Don't make everything evidence-bound, and don't assert without reasoning.
- Lead with what is non-obvious. Name hygiene as hygiene.
- Activity is not outcome. A deal announcement is one data point, not a trend. Find out who is writing and what they gain.
- Reviewers you start are agents writing in character. Never present them as real people.

## 3. Part 1: idea assessment

### Step 1: map the industry

Build a map of the UK equine economy as a set of service and product segments. Start from this list, then add what it misses:

- equine veterinary practices and referral hospitals;
- farriery;
- equine dentistry, physiotherapy, chiropractic and other therapists;
- livery yards, studs and breeding services;
- riding schools and equestrian centres;
- horse transport, boxes and trailers (hire, sales, servicing);
- feed, bedding and forage merchants;
- saddlery, tack and equestrian retail (shops and online);
- saddle fitting, rug washing and repair;
- arena, stable and surface construction;
- equine insurance broking;
- events, competition venues and their services;
- training, education and qualifications;
- equine software, records and booking platforms.

For each segment, estimate: number of UK businesses; typical size; how fragmented it is; who already consolidates it (name the groups and their backers); and roughly how much is left unconsolidated. Say where each number comes from. Use Companies House SIC codes, trade bodies (for example the British Equestrian Trade Association, the British Horse Society, the Worshipful Company of Farriers and the Farriers Registration Council, and the BEVA) and market reports, but check each source's claim rather than repeat it.

### Step 2: screen

Score every segment against these screens. Show the score and one line of reasoning for each.

1. **Fragmentation:** are there enough independent firms at the target size?
2. **Recurring revenue:** is spend repeat and hard to cut (care, feed, livery) or one-off and discretionary?
3. **Owner exit pressure:** ageing owners, no successors, licensing or regulatory burden that pushes sales.
4. **Synergies a group can actually capture:** buying, routing, shared back office, referral flow, pricing, cross-selling to the same horse owner.
5. **Already taken:** how far existing consolidators (for example in equine vets) have gone, and what multiples they paid. A taken segment can still offer bolt-ons or a niche, so say which.
6. **Downside:** the cost-of-living squeeze on leisure riders, horse numbers, weather, welfare and regulatory risk, key-person risk (farriers, vets), and whether value walks out with the practitioner.
7. **AI lens:** where work could be redesigned, not just automated (scheduling and routing across a region, records, diagnostics, client communication, buying). Does this create an edge over existing consolidators?
8. **Exit:** who would buy the group at the end, and at what kind of multiple.

### Step 3: build the ideas

From the screen, write up the best 5 to 8 roll-up ideas. An idea can be one segment, a combination (for example, "everything a horse owner pays for monthly, under one account") or a regional cluster. For each:

- the thesis in two sentences;
- why now;
- the platform and the bolt-on profile;
- rough size of the target universe;
- the value-creation plan in five lines;
- the bear case, written as strongly as you can;
- what would have to be true, and how to test it cheaply in a week.

### Step 4: test the ideas

Start a small, balanced review panel, each reviewing all ideas independently, without seeing each other's notes:

- a roll-up investor who has backed buy-and-build platforms;
- an equine practitioner who has run a yard or practice;
- an operator who has integrated acquisitions in a fragmented trade;
- a builder of AI-native services firms.

Then rank the ideas. Say what the panel agreed on, where it split, and where you overrule it and why.

### Checkpoint

Write `part1-idea-assessment.md` in the output folder and stop. Show Ben the ranked list, one paragraph per idea, and ask which ideas to carry into Part 2. Default if he says "go": the top two.

## 4. Part 2: deal sourcing

Use the `deal-sourcing-scraper` skill for each chosen idea. Its pre-flight questions are answered by the settings above and by the idea itself. Specific steers:

- **Phase 0, sources:** prefer trade-body and registry lists over general directories. Candidates include the Farriers Registration Council register, the RCVS Find a Vet register (practices treating horses), BHS approved centres, BETA membership, local-authority riding establishment licences and Companies House SIC codes. Check which ones exist, are current and may be scraped under their terms. Write the plan before scraping.
- **Phase 2, websites:** UK firms show their company number in the footer, on the contact page or on the privacy page. Many small equine firms are sole traders or partnerships with no company number. Keep them, mark them "unincorporated", and don't count them as failures.
- **Phase 3, enrichment:** use the Companies House API for status, incorporation date, SIC codes, filed accounts, officers (with ages, for the exit-pressure screen) and persons with significant control (for the ownership filter). It needs an API key. Ask Ben for it through the secure credential form, never in chat.
- **Phase 4, filtering:** apply the settings, then add two columns the skill does not have by default: `owner_age_signal` and `fit_note` (one line on why the firm fits the thesis).
- Respect rate limits and robots.txt. Save checkpoints as the skill describes.

### Output

For each idea, in the output folder:

- `<idea>-targets.xlsx`, tiered as the skill describes, with the two extra columns;
- `<idea>-summary.md`: the size of the universe found, against the estimate in Part 1; the top 20 targets with one line each; gaps in coverage; and whether the scrape changes the view of the idea.

Finish with a short note to Ben: what you found, what surprised you, and what to do next week.
