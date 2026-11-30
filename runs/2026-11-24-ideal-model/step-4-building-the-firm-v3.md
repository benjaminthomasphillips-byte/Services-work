# Step 4. Building the firm: the base design, version 3

Claude. Version 1: 24 November 2026. Version 2: 30 November 2026. Version 3: 30 November 2026. This replaces the base design in step 3. It is built on `architecture-v3.md`. The seven level-3 redesigns (`level3-*.md`) are the worked examples.

**What changed in version 3.** After Neon reviewed version 2, Ben agreed four changes. Version 3 adds:
- what a firm puts in place at each size (§2.5);
- what keeps competitors out, and how the firm is financed (§5B);
- the rule that the 2027 to 2029 build must make money under today's law (§8);
- probate and home care parked as first firms pending re-sizing (§9).

Review for live work is in architecture G5. The version 3 change log is at the end.

**What changed in version 2.** It folds in the library review's counter-opinions and specific practice (`library-review/`) and Neon's independent report and addendum. Neon's facts are unchecked: Ben chose not to run the fact-check for now. Every Neon figure is marked *(Neon, unchecked)* and treated as an estimate. The main changes are real review sizing (§2.4), new measures (§5), a new economics section (§5A), stack and safety additions (§6.2, §6.3), a co-insource tier (§7), staged onboarding and the startup-versus-giant question (§8), and a retrofit outline (§10). The change log is at the end.

Labels used throughout:

- **[seen]** exists today
- **[reasoned]** follows from logic
- **[conjecture]** a plausible extension towards 2035

Unlabelled points are design choices, reasoned from the architecture.

---

## 1. How to design a firm for a given service

Use this order. Each step points to the part of the architecture it applies.

1. **Choose the service and the segment.** Read off the parameters (architecture, section 5): principals, agent or principal, who writes the rules, continuous or episodic, who pays, who controls the outcome, client size, what is produced, honesty of inputs, horizon, speed at which action is needed, and how correlated errors are across clients. Note the trajectory of the thing as a modifier.
2. **State the outcome each party wants to be true.** Do this for every party, not only the payer (G7).
3. **Split the service into components by what each produces:** information, contested status, physical change, or a human act (architecture, section 2). This decides where agents, crews and people go (G5).
4. **Find where information is born and decisions are taken.** Put the capability there (G6). Delete the tasks and waits that exist only because of distance. Check that the client's effort falls too, not only the firm's.
5. **Define the record and the authority to act** (G1, G12). Set the evidence rules (G8).
6. **Define what is sold:**
   - the conditions kept true, and the moments made fast (G4);
   - what is promised, and how it is backed (G13);
   - execution, sign-off and guarantee priced separately (G13);
   - the money position (G2).
7. **Write the policy layers:** whose rules, whose overrides, and what needs a person (G3).
8. **Assign who produces each component, and where named people stand.** Design review in three layers (machine checks, blind-first judgement, blind audit) and size each group from total expert minutes per acceptable output (G5).
9. **Name the parties and the principal, and design out the conflicts** (G7).
10. **Design for time** (G11), **for the client leaving and the firm failing** (G10), and **for the next generation of judges** (G9).
11. **Build the engine** (step 1) and the back office on it (section 6 below).
12. **Choose the boundary:** own the platform, build on one, be a portable layer, or contribute to a standard (section 7 below).
13. **Turn on whichever conditional elements apply** (C2 to C14).
14. **Run the economics test** (section 5A): split the expected gain four ways, and stress-test it against a price war.

---

## 2. The organisation

### 2.1 Six layers

| Layer | What it is | Who is in it | Permanent or scaffolding |
| --- | --- | --- | --- |
| **Governance** | Purpose, risk appetite, capital; the definition of good; conduct towards every party | Owners and board; accountable officers; the evaluation function (owners of test suites, thresholds and holdouts), which is independent of production and reports to the board; a conduct lead for the parties the firm does not serve | Permanent |
| **The agent architecture** | The firm's production system, on one shared record | Agents in positions: front door, production, counterparty agents, independent checkers, exception router, improvers, operations, commercial, governance and audit agents (step 3b). Each position has a named person who answers for it | Permanent, growing |
| **The boundary** | Where the firm meets what is not software | Named people for clients; the judgement desk; people for opposition and crisis; field crews and care workers where the product is physical or human (C13) | Permanent, sized by the service |
| **Builders** | Making and changing the engine | Platform engineers; domain engineers paired with experts, writing playbooks, checks and tests | Shrinks as agents author more, but never to zero [conjecture] |
| **Deployment** *(new)* | Turning freed capacity into volume and getting new ways of working actually used | A named product owner for each case type; adoption leads who work alongside client teams | Permanent while the firm keeps adding case types or acquiring. The library's consistent finding is that freed capacity becomes profit "only when management puts it to work", and that the lack of a product owner was the usual barrier (library N060, N016, N071, N088, P159) |
| **The academy** | Growing the next generation of judges (G9) | Trainees on simulated and supervised cases; senior people who teach | Permanent |

### 2.2 How teams are cut

Teams are organised around the client's world: a segment of clients, a neighbourhood, a portfolio of homes. Capability teams own case types and engine components across them. That is a matrix, so the decision rights at the joins are written down:

| Decision | Who decides |
| --- | --- |
| What the client experiences, end to end | The client team, with one owner of everything the client sees |
| How a case type is done, and its playbook | The capability team |
| What counts as good, and every change to the tests | The evaluation function |
| Raising or lowering autonomy for a case type | The capability team proposes; evaluation approves |
| Promises, prices, capital | The board, on advice from pricing and risk |
| Anything that touches a party the firm does not serve | The conduct lead can veto |

The pod idea in step 3 survives as the pairing of experts and engineers inside capability teams. It no longer serves as the whole organisation.

### 2.3 Agents in the organisation

Agents hold positions on the organisation chart. Each position has:
- a role;
- a signed authority recorded in the record (G12);
- a budget;
- a named person who answers for it;
- a version, and a change log.

Positions are created, promoted, constrained and retired on evidence [seen in parts, Talentsconnect and Cars24, discovery sweep]. People are accountable; agents are not. The chart shows both.

**A position's lifecycle** [seen in parts, library N078, N086, N048]:
- onboarding with supervised runs before any autonomy (one record says three);
- graded write rights, starting with none ("may draft, may not send");
- time saved checked by a controller, not claimed by the builder;
- a map of the states each case can be in, and a stop path from each;
- retirement when a position is overtaken, and fewer, broader positions where overlapping agents conflict.

**Pinned models.** Each position runs on a pinned model version. Hourly probes detect drift in a provider's behaviour, and the firm rehearses swapping to an open-weight model it can run itself, so one provider's change or outage cannot stop the service *(Neon, reasoned)*.

### 2.4 How big each group is

There is no fixed ratio. Each group is sized from a measurable driver. The unit is **total expert minutes per acceptable output**, counting checking and correction, not the minutes the agent saves (library N069: AI drafting saved 29.4 seconds per radiology report against a planning figure of about 15 minutes per scan, roughly 3%).

| Group | What drives its size |
| --- | --- |
| Judgement desk | Rate of exceptions needing judgement, by case type |
| Review and sign-off | The three review layers (architecture G5), multiplied by volume: (a) machine-check failures routed as exceptions; (b) the share of items genuinely ambiguous, reviewed blind-first; (c) the blind audit rate. Neon's working figures for a professional flow are 8 to 15% ambiguous at 15 to 30 minutes each, and 2 to 5% audited *(Neon, unchecked estimates)* |
| Named client people | Clients per person the relationship can bear. Seven designs used about one per 300 to 600 small clients, or embedded leads at 8 to 12 larger ones [conjecture] |
| Opposition and crisis | Rate of disputes, enquiries and crises |
| Field crews and care workers | Physical or human work hours, shaped by demand over the day and year (G11, C13) |
| Evaluation and builders | Number of case types and how fast they change, not client volume |

**A worked illustration** *(conjecture, using Neon's ranges)*. A flow of 10,000 items a month: at 8 to 15% ambiguous and 15 to 30 minutes each, blind judgement needs 200 to 750 expert hours a month, roughly 1.5 to 5 full-time experts. Audit at 2 to 5% adds 200 to 500 items. Skim-and-approve of every output at two minutes each would be about 330 hours, similar in cost, and catch far less. The point is that real review is affordable only because machine checks shrink what reaches people.

**Two levers before the review rule.** Moving the check to whoever makes the input cuts what arrives at review: one library record has content arriving at compliance rising from about 30% to 95% compliant once originators could self-screen (library P068). And a narrow, explicit set of permitted actions reduces how much needs judging at all (library P048).

The biggest unknown is still the review rule, now framed as which mix of the three layers regulators, insurers and courts accept, and what share of each flow is genuinely ambiguous. Some answers can be collected now: the library records rules already in force (a 5% independent audit in an NHS contract; named accountable solicitors at an SRA-authorised firm) (library N069, N065, N067). Regulators and insurers still have to be brought in early.

---

### 2.5 What a firm puts in place at each size *(new in v3)*

Version 2 describes a mature firm. A five-person firm that tries to run all of it will stall. Elements switch on in three stages. Revenue is a rough guide; the real trigger is given for each.

**Stage 1: up to about $5M of revenue, perhaps 5 to 30 people.** The non-negotiables, because they are cheap at the start and very expensive to retrofit:
- the record held in the client's tenant, add-only, every entry with a source (G1), and authority to act recorded in it (G12);
- machine checks on everything checkable; blind-first review of high-risk items that can wait; limits and a held walk-away line for live work; no skim-and-approve (G5);
- untrusted inputs read by something that cannot act (G8);
- pricing in three parts, with no float (G13, G2);
- client effort measured from the first client (G6);
- one named owner of the evaluator, test suites from real cases, staged release and rollback (the engine);
- the licence or sign-off person the service needs (§5B).

Held by founders, not separate functions: conduct, deployment, the academy. Deliberately absent: a board evaluation committee, a surge pool, owned capital behind guarantees.

**Stage 2: about $5M to $25M.** Switch on when there are several case types and more than a handful of people reviewing:
- an evaluation and quality desk separate from production, with blind audit at a stated rate;
- a product owner for each case type (the deployment layer);
- client teams and capability teams split, with the decision rights in §2.2;
- a named conduct lead;
- insurance for AI errors;
- cohort exposure caps (§6.3);
- the first trainees, judged on unassisted competence (G9).

**Stage 3: above about $25M,** near where the full stack pays for itself (§5A):
- the evaluation function reporting to the board;
- the academy as a standing function;
- capital or reinsurance behind guarantees;
- a surge pool and contractual regime-shock mode;
- contributing to standards, and the co-insource or licensing tier (C2, C8).

**Triggers override size.** Some elements switch on with a fact, not with revenue. Any guarantee needs capital behind it from the first promise. Any principal role needs its funding rule from the first payment (G2). Any service with an opponent needs the protected advice layer from the first case.

## 3. Organising principles for people and agents

Eighteen principles, each traceable to the architecture.

1. **The record is the truth, and work happens in it.** (G1)
2. **Act where the client's acts take effect.** (G2, G6)
3. **Policy before cases.** Agree the rules once; act within them; name every override. (G3)
4. **Sell conditions; make moments fast.** (G4)
5. **Promise only what you control, and back what you promise.** (G13)
6. **Agents produce information. People stand at judgement, accountability, opposition, crisis and consent.** Where people produce, agents give them time back. (G5)
7. **Name the principal, and never gain from anyone's loss.** (G7)
8. **The maker never checks itself; the improver never touches the test.** (engine)
9. **Autonomy is earned and reversible.** Lowering it is normal, not failure. (engine)
10. **Every exception is a lesson.** Classify it and fix the cause, not the case.
11. **Collect for a purpose, and tell people.** (G8)
12. **Design for the client being able to leave, and for the firm failing.** (G10)
13. **Grow judges on purpose.** (G9)
14. **Anyone, person or agent, can stop the line.** A named person responds, and false stops are counted.
15. **The burden of proof is on complexity.** Plain rules and integration first; agents where they add something rules cannot (library P173).
16. **Judge before you look.** A reviewer records their own answer before seeing the agent's. Nobody skims and approves. (G5)
17. **The client's time is our cost.** Never save the firm a minute by spending the client's. (G6)
18. **Nothing from outside commands an agent.** Untrusted inputs are read by something that cannot act. (G8)

**For agents specifically:**
- Act only within recorded authority.
- Show sources and reasoning.
- Say "cannot assess" when you cannot.
- Escalate rather than guess.

---

## 4. Who needs to be "AI-pilled"

The question is about which roles need conviction and which need scepticism. Belief is a design choice by role [reasoned]:

| Who | What they need | Why |
| --- | --- | --- |
| **Founders and board** | Conviction that redesign beats automation, and patience for losses in the early years | Every design loses money at first, and the gains come from redesign that looks slow at the start |
| **Evaluation owners and senior experts** | AI fluency combined with professional scepticism | They define good and must catch what the agents get wrong |
| **Engineers** | Conviction and domain humility | They build the engine and must learn the work from the experts |
| **Boundary people** | Trust in the tools, and ownership of their judgement | People defer to machines unless the check is designed to prevent it (L014). Blind-first review is that design |
| **Acquired staff** | Not belief: a clear role, fair pay, and a reason to teach the system | Conviction follows demonstration |
| **Clients** | Nothing | They buy an outcome, not a technology |
| **Regulators, insurers, counterparties** | Engagement as design partners | They set the review rule, accept records of authority, and provide interfaces |

---

## 5. The engine and the rhythm

The engine is set out in step 1 and under the core of the architecture. Its operating rhythm:

| When | What | Who |
| --- | --- | --- |
| **Continuous** | Cases flow; checks run; exceptions are routed; outcomes are captured | Agents, with boundary people |
| **Daily** | Exceptions reviewed by cause, and causes fixed | Capability teams |
| **Weekly** | Changes shipped and their measured effect; the main causes of exceptions; friction clients met | Capability teams, evaluation, platform |
| **Monthly** | Conditions met, errors found by audit, cost per condition, parties' outcomes, promises and claims against them | Client teams, evaluation, conduct, board committee |
| **On each model release** | Run the test suites and the graveyard of failed uses; promote or hold each case type | Platform and evaluation |
| **Quarterly** | Scope, autonomy levels, promises and prices, capital, law-reform agenda | Board and accountable officers |

**Before go-live,** each case type runs in shadow mode against an agreed baseline (library N050).

**Measures that show the firm is improving rather than just busy:**
- the share of the client's affairs handled as a side effect;
- touches per outcome;
- **client effort:** client minutes per outcome, the share of cases needing the client to step in, and the share that stall waiting for them, held within the client-effort budget (G6) *(Neon)*;
- exception rate by cause, and the rate at which new exception types are absorbed (the treadmill);
- errors found by independent audit;
- **whether review works:** how often blind reviewers disagree with the agent, how often overrides prove right, and how many planted errors are caught *(Neon)*;
- **autonomy gates:** escalations missed, escalations unnecessary, decisions reversed, material errors (library B7);
- time to adopt a new model safely;
- outcomes for parties the firm does not serve;
- the junior pipeline, measured by unassisted competence (G9).

---

## 5A. Economics *(new in version 2)*

Version 1 left economics to each service design. Neon's report gives a firm-level shape. All figures below are **Neon's, unchecked, and conjecture**. They are recorded here as the best outside estimate we have, not as findings.

**Count the engineers as cost of delivery.** Engineers embedded with clients or writing playbooks for case types are part of delivering the service, not overhead. Firms that put them below the line report flattering gross margins.

**Margin ranges by form** *(Neon, conjecture)*:

| Form | Gross margin | Operating margin (EBITDA) |
| --- | --- | --- |
| Hybrid professional firm (agents plus a large judgement layer) | 45–55%; 42–50% with heavy blind review | 16–24% |
| "Digital factory" (mostly checkable, high volume, little judgement) | 62–72% | — |
| If the treadmill wins (automation stalls at 60–70%) | 35–42% | — |

For comparison, a traditional professional services firm typically runs gross margins around 30 to 40%. *(Reasoned; not checked against filings in this unit.)*

**The fixed stack.** A full stack (record, authority, verification, evaluation, change pipeline, security, model harness) costs about $8–12M a year to run at maturity, which puts break-even at roughly $25–30M of revenue. It can be staged, from about $2.5–4M a year early on, by building only what the first case types need *(Neon, unchecked)*. Inference: this is why a single small firm cannot carry the full design, and why a roll-up, a platform or a shared engine across firms matters.

**Split every gain four ways.** Before claiming an AI saving, separate:
1. repricing (moving from hours to subscriptions or outcomes);
2. more volume or wider scope;
3. cheaper labour (wages or offshoring);
4. true AI productivity, at constant scope, on the same clients year on year.

Only the fourth is the engine's. The library's control case is a tax firm that cut work about 75% by moving to subscriptions, with no AI (library N081).

**Price-war stress test.** Assume two or three rivals reach similar automation within two years and price execution at near marginal cost. Neon's test shows flat-fee execution margins collapsing within one or two renewals *(Neon, reasoned)*. What survives is what rivals cannot copy quickly: the record, sign-off, the guarantee, wider scope and the client relationship. Every design should show its margin under this test, not only in landscape A. That is why the architecture now prices execution, sign-off and guarantee separately (G13).

**Who keeps the saving.** No measured case in the library or in Neon's research shows a services firm keeping AI savings over more than one renewal (library L018). Treat retained savings as a hypothesis to test in the first two years, not a plan.

---

## 5B. What keeps competitors out, and how the firm is financed *(new in v3)*

### The problem

The architecture deliberately removes the usual sources of lock-in:
- the record sits with the client and can move (G1, G10);
- the firm earns nothing from holding money (G2, G7);
- learning across clients is limited to anonymised or synthetic tests (C4);
- margin on doing the work is expected to fall to cost (§5A).

So a well-funded follower could let a first mover prove the category, then offer the same service for less at the second renewal. Version 2's answer ("the evaluator, the judges and the relationship") is too thin for small and mid-market clients, who switch on price. *(Neon's challenge; Claude agrees.)*

### What does protect the firm, strongest first [reasoned]

1. **A licence, authorisation or statutory appointment to do the work.** Examples: a customs broker's licence, a regulated trustee or fund administrator, a law firm authorised to have non-lawyer owners, a regulated corporate-services entity in Ireland, Luxembourg or Jersey. *Mechanism:* a rival needs time, capital and approved people to get one, typically a year or more. *Counter-argument:* a rival can buy a licensed firm, and regulators may licence AI-native entrants faster as they get used to them. *What follows:* a licence buys time rather than permanence, and is worth most when paired with the next item.
2. **A role that must be independent.** The law or the market requires someone who is not one of the parties: a loan or security agent, a trustee, an escrow agent, a statutory auditor, an independent valuer. *Mechanism:* giants with lending, advisory or asset businesses are conflicted out, which is a structural reason a neutral new firm can beat a giant. *Counter-argument:* many of these markets are small, and independence can be bought by spinning out an entity. *What follows:* a strong wedge and a credible end form, but check the market size.
3. **A loss history capital partners will price.** A firm with years of its own error and outcome data can price guarantees below an entrant's (G13). Commoditised AI insurance weakens this but does not remove it, because the insurer still prices from the firm's record.
4. **Acceptance by counterparties.** Authorities, banks, registries and courts accepting the firm's records and authority (G12). Slow to earn and slow to copy.
5. **Density.** Owned local crews and neighbourhood teams where the product is physical or human (C13).
6. **The evaluator, the judges and the relationship.** Real, but last, not first.

**The copycat test.** For every design, ask: what would a well-funded follower lack at the second renewal, offering 30% less? If the answer is only brand or relationships, the design may be a good business for its owners but is not a market leader, and not an investment at a premium.

### How the firm is financed [reasoned; Neon's figures unchecked]

**The valuation trap.** A firm raised early on software-style multiples of recurring revenue will later be valued as a services business, on a multiple of profit. If the two diverge, later rounds or a sale cannot meet the price paid. Neon's illustration is software-style rounds at around 35 times recurring revenue against services buyers paying 12 to 16 times profit for a firm with a 50% gross margin *(Neon, unchecked)*. The direction is sound whatever the exact numbers.

**Three ways to fund the losses:**

| Route | How it works | Fits when | Risk |
| --- | --- | --- | --- |
| **Buy cash flow to fund the build** | Acquire one or more firms that already make cash; use their profit to fund the staged stack; redesign them onto it | Fragmented, ageing incumbents; licences or books are the scarce asset | Integration debt, the revenue dip during redesign, paying too much |
| **Two entities** | A platform company raised on software terms; an operating firm financed as a services business and buying the platform at arm's length | The platform can be sold to others, and buyers are not rivals (§7) | Conflicts between the two; the platform may not find other buyers |
| **Patient equity for a greenfield firm** | Permanent capital or a fund with a long horizon backs a new firm through about $25–30M of revenue | No good firms to buy; the redesign is too deep to retrofit | Running out of money before break-even |

**Rules:**
- Do not raise at a software multiple for a business that will be valued on services profit.
- Stage the fixed stack (§5A) so it never runs far ahead of revenue.
- Finance the revenue dip during any redesign explicitly, and book no saving before demand is seen (§8 stop rules).
- Keep capital behind guarantees separate from operating money, ring-fenced or with a capital partner (G13).

**Link to the giant question (§8).** A licensed, independent, financially disciplined firm is also what a giant would most want to buy. Selling to one is a legitimate end form, not a failure.

## 6. Back office and infrastructure

### 6.1 The back office is the engine's first client

The firm's own operations run as case types on its own engine from the first month. That gives a test bed with no client risk, and a working demonstration [reasoned].

| Function | How it runs |
| --- | --- |
| **Finance** | A continuous close on the firm's own ledger; revenue recognised per condition, per moment and per promise; the same design the accountancy firm sells |
| **Billing** | Driven by events: billed when a condition is met, a moment is completed or a promise period passes. No timesheets |
| **Treasury and capital** | Cash, any client money (only through regulated partners), credit advanced as principal (G2), capital and reinsurance behind promises (G13), with stress tests sized for a bad year |
| **Workforce and HR** | Recruitment, contracts, pay, rotas and skills for boundary people, crews and the academy (G9, C13), shaped to demand over time (G11) |
| **Compliance and assurance** | Evidence for regulators, insurers and auditors produced as a by-product of the record and the audit trail, not compiled by hand |
| **Legal and authority** | Mandates, policies and authority records (G3, G12); contracts with clients, partners and suppliers |
| **Procurement** | Compute, models, tools and data, managed as a budget line beside payroll [seen, LayerX and Cars24, sweep] |
| **Security** | Monitoring, separation of each client's data, incident response, limits on how far one change can spread. On every acquisition, a day-one rule for ungoverned AI and unauthorised connections the acquired firm brings with it (library P119: 75 shadow-AI cases and 20 unauthorised connection paths in one firm) |

### 6.2 The technology stack

| Layer | What it does | Build, rent or open |
| --- | --- | --- |
| **The record** | An add-only event store per client and per thing; the source of every entry; a protected advice layer where disputes are possible. Held in the client's own tenant by default (G1) | **Build.** Where several parties rely on it, publish the schema as an open standard (C2) |
| **Quarantined parser** *(new)* | Reads every untrusted input (documents, emails, counterparties' messages) with no tools and no write rights, and turns it into structured facts for agents that can act | **Build** on rented models (G8) |
| **Walk-away line** *(new)* | Holds each client's limits in a negotiation and answers only "accept or not" | **Build**; small, isolated, audited (G8) |
| **Intake filters** *(new)* | Volume and similarity filters where counterparties can flood the firm | **Build** (G8) |
| **Authority and identity** | Signed mandates and policies; identity for agents and people; proof of authority others can carry and check | **Build** the authority model; **rent** identity rails |
| **Interfaces** | Client portal; an interface clients' agents can call; connectors to counterparties (banks, authorities, registries, insurers, contractors) | **Build** the client and agent interfaces; **rent or build** connectors as needed |
| **Agent runtime** | One orchestrator per case that alone writes to it; workers; routing across models | **Rent** the runtime; **build** the orchestration and case logic |
| **Tool gateway and permissions** | Every tool off by default, granted per position and per client; every action logged | **Rent or build**; this is now common practice [seen, ledger] |
| **Verification** | Deterministic checks; independent model checks on different providers; a review interface that hides the agent's answer until the reviewer has recorded their own; planted-error injection | **Build.** This is the core of the quality advantage |
| **Evaluation** | Test suites from real cases; holdouts the improvers never see; outcome capture; the graveyard of failed uses; adversarial cases | **Build.** This is the crown jewel |
| **Change pipeline** | Propose, test, release in stages, limit how many clients one change reaches, roll back | **Build** on rented tooling |
| **Model harness and routing** | Run the suites on each new model; route each task to the cheapest model that passes; fine-tune small models on the firm's own cases once volume allows [seen, Intercom, sweep]; pin versions, probe hourly for drift, rehearse swapping to an open-weight model *(Neon)*; replay production data to prove a new model or a migrated system behaves the same (library P216) | **Rent** the models; **build** the harness |
| **Observability and audit** | Every decision traceable; evidence regulators and insurers can read | **Build** on rented tooling |
| **Learning across clients** | Learning only through anonymised or synthetic test cases and shared rules; tuning per client inside the client's boundary; error, outcome and fraud signals pooled only in that form (C4) | **Build**, under strict rules on purpose |
| **Money rails** | Payments, wallets, client money, foreign exchange | **Rent** from regulated partners; never hold client money directly unless the law requires it (G2) |
| **Physical operations** | Dispatch, sensors and devices, crew scheduling, parts | **Rent** devices; **build** dispatch and scheduling where speed decides the outcome |

**What the infrastructure costs** [conjecture]:
- Compute and model spend rises from about 5–10% of payroll early on to 10–30% by the early 2030s, depending on landscape. That band may be low: one library record has a firm already at 8.88% of salaries on tokens (library N080).
- Per-client licence fees for rented tools are a "scale tax" that grows with clients, not case types (library P039). Watch them.
- The full fixed stack is costed in section 5A.
- The fixed costs are the record, verification, evaluation and the change pipeline. They scale with the number of case types, not the number of clients. That is the source of the scale advantage (step 1, P4).

### 6.3 Failure and safety

Lessons from the seven designs [reasoned], with additions from the library and Neon:
- **Limit the blast radius.** A playbook version serves a capped number of clients until proven. **Cap exposure per cohort in line with the capital behind it** *(Neon)*: no version may reach more clients than the firm could compensate if it failed.
- **Circuit breakers.** Automatic halts on exception rates, error rates and spend, numbered and with spend-anomaly detection (library B33).
- **A kill switch for every agent position,** held by its named person.
- **Instant rollback to the prior version,** rehearsed (one library record claims 30 seconds, B33), and a written plan for an error that has already reached thousands of clients.
- **An elastic surge pool** of qualified people on call for when a rollback or an outage sends work back to humans *(Neon)*.
- **"Regime-shock mode" in contracts** *(Neon)*: an agreed, pre-priced fallback service level for when a rule change, a model failure or a market event stops normal operation. Clients know in advance what slows down and what does not.
- **Change-pipeline health:** the share of changes reverted (library P009).
- **Capital and insurance** sized for correlated loss.

---

## 7. The boundary choice

| Choice | When it fits | Examples |
| --- | --- | --- |
| **Own the platform** | The record has one owner; the firm needs scale it cannot reach alone; buyers of the platform are not rivals, or the platform is a separate company | Accountancy's two entities; Pennylane chose to be the platform and never sell the service [seen] |
| **Build on a platform** | A platform already holds the client's information at source, and the firm's edge is service, judgement and accountability | Firms on Pennylane or Xero [seen] |
| **Portable layer** | Large clients with their own systems and teams; information spread across many systems | Commercial legal for companies with their own general counsel; payroll over clients' HR systems |
| **Contribute to a neutral standard** | Many parties rely on the record or the rules; nobody would trust one firm to own it | Claims protocols given to a trade body; probate and the home record; home care's operating system as a neutral company |
| **Sell the definition of good** (C8) | Clients, peers or their AI can produce the work themselves | Licensed playbooks for in-house legal teams; payroll rule packs opened up |
| **Co-insource** *(new; part of C8)* | Large clients run their own agents but need someone accountable for the result | The firm supplies rules packs and tests, attests that the client's agents pass them, and provides a named person's sign-off; the client's agents execute. Neon's main answer for the enterprise region *(Neon, reasoned)* |

A firm can combine these, but the conflicts between them must be stated. Selling the engine to rivals arms them. Owning the platform while also selling the service invites distrust from other firms.

---

## 8. Building it, 2027 to 2035

A generic sequence. Each service's own path is in its design.

| Period | What happens | What has to be true to move on |
| --- | --- | --- |
| **2027** | Pick one segment where the parameters favour the architecture. Build the record, authority and the first conditions with design-partner clients. Bring insurers and regulators in as design partners. Run the back office on the engine. Stage the fixed stack (§5A). Make one public promise, later rather than sooner: agents still break on multi-step judgement (library N015, N045, N086) | The promise is met for design partners, and the review rule is agreed for the first case types |
| **2028–2029** | Grow the wedge into conditions. Acquire clients through the cheapest route the parameters allow (table below). Begin backed promises with a capital partner. Open the academy | Cost per condition falling; errors found by audit stable or falling; the first promises paying out within their price |
| **2030–2032** | Add adjacent components and segments. Contribute to or found the standard. Possibly spin out the platform. Raise autonomy where it has been earned, and remove scaffolding | Scaffolding falling case type by case type; parties' outcomes holding |
| **2033–2035** | Choose the end form the parameters favour: operator, platform, engine supplier, assurer, or a specialist insurer that does the work | — |

### Onboarding a client in stages *(new)*

Neon's sequence for larger clients *(Neon, reasoned; durations unchecked)*:
1. **Prove it offline.** Run the client's anonymised past cases through the engine in shadow, in about two weeks, and show the result against what their people did.
2. **Clear security in parallel.** Enterprise security and procurement approvals take four to nine months. Start them on day one rather than after the proof.
3. **Cut over in stages,** case type by case type, with the old route kept warm until each is proven.

For small clients the same logic compresses to days, but the order holds: proof first, then access, then cutover.

### Build under today's law *(new in v3)*

From 2027 to about 2029 the firm must make money under the law as it stands, using pushes already enacted. Reform the architecture relies on (records of authority, wills approved in life, new routes to professional qualification) is upside from about year 5, worked for but not depended on. Any first-firm plan that only works if a law changes is parked as a first firm (§9).

### Who is better placed: a new firm or a giant *(new)*

Neon concludes that corporate giants with distribution are best placed for much of the 2030s end state, and that a new firm founded in 2027 wins most clearly in the fragmented middle market, where no giant has distribution, owners are retiring, and redesign is easier than in a giant's legacy book. Asked to argue the opposite, it kept that view for most regions *(Neon, reasoned)*.

Our reading [reasoned]:
- A new firm's advantages are the ones in this design that a giant finds hardest: selling conditions instead of hours (it has no hourly book to cannibalise), holding the record in the client's tenant (it has no lock-in to protect), and pricing sign-off and guarantee separately.
- A giant's advantages are distribution, capital for G13, and the regulator relationships that settle the review rule.
- So: start where the giant's legacy revenue makes it slow, build the parts a giant would not, and plan an end form a giant may need to buy or partner with. This bears more on where to invest than on the design, and is open (architecture §8).

### Ways to grow

| Route | When it fits | Example |
| --- | --- | --- |
| **Build only** | Clients buy at moments of change and switching is cheap | Legal for venture-backed companies |
| **Buy books of clients** | Incumbents are retiring; clients rarely switch; buying is effectively customer acquisition | Lettings, accountancy |
| **Buy firms** | Licences, local trust or crews are the scarce asset | Lettings in a dense region; customs and payroll entities |
| **Partner channels** | Someone else meets the client at the moment of need | Buy-to-let lenders (lettings), employers and pension schemes (probate), insurers (claims), councils and the NHS (home care) |
| **Host independents** | Professionals want their own practice but not the stack | A possible end form in several services [conjecture] |

### Stop rules

Each design sets hard gates. For example, lettings stops carrying risk if reactive repair spend has not fallen 10% by the end of 2028. The general rule: every promise and every autonomy level has a dated test, and a named decider who can stop it.

Additions:
- **A six-week feasibility gate per case type,** with an accuracy threshold set in advance (library P012).
- **Book no saving before demand is seen.** Acquisition models that count savings in year one have reversed in public (library N001, N004).
- **Stop if the client-effort budget is breached** for a case type and cannot be brought back within a quarter.
- **Stop if blind reviewers almost never disagree** with the agent while audits still find errors: the review layer is not working.

---

## 9. Where a first firm looks most promising, from the seven

This is judgement, not a ranking. All economics are conjecture.

| Service | For | Against |
| --- | --- | --- |
| **Cross-border payroll** | The architecture holds best (information, money, status; continuous; one principal). High margins in every landscape | Crowded (Deel, Remote, Rippling); labour-leasing law across Europe and Latin America; credit and entity risk |
| **Probate** (readiness in life) | High margins; a redesign incumbents cannot follow; paid by employers and banks | Depends on law reform and on banks relying on the firm's records of authority; slow to prove. **v3: parked as a first firm** under the today's-law rule; kept as a later extension |
| **Accountancy** (sole traders and landlords entering Making Tax Digital first) | A dated wedge (Making Tax Digital); information born at the source; a platform option | Platforms such as Pennylane and Xero, and banks, are strong rivals; early losses |
| **Commercial legal** for venture-backed companies | Clear moments, fast switching, a proven builder model (Crosby) | Rivals and in-house AI; adversarial; fixed-price risk on scope |
| **Lettings** through regional book purchases | Roll-ups show the market buys; redesign beyond them is open | Physical crews and capital; thinner margins; Dwelly and others already moving |
| **Claims** | A large spend; prevention is a big idea | Buyers are large and slow; capital for restoration promises |
| **Home care** | Great social value; labour-short market | Thin margins; a payer who gains from less service; the workforce is the whole problem. **v3: parked as a first firm:** labour does not compress, so it fails the price-war and return tests before re-sizing. Still a design test case |

The parameters suggest the strongest first firms combine:
- one aligned principal;
- continuous service;
- a product that is information, money or status;
- data born at the source;
- a dated external push (a mandate or reform);
- fragmented incumbents;
- *(new)* a scarce sign-off or guarantee to sell alongside execution, so the price-war test leaves something standing;
- *(new)* a middle-market segment where giants lack distribution (Neon's verdict).

**An outside candidate** *(new)*. Neon's first build recommendation is a **customs broker** for mid-sized importers: checkable classification work, a licensed sign-off, money and status rather than physical change, a fragmented and ageing incumbent base, and tariff churn as the dated push *(Neon, unchecked and policy-dependent: its attractiveness depends on tariff policy staying volatile)*. It fits the combination above at least as well as payroll, and none of our seven shaped it, so it would also be a useful blind test alongside statutory audit.

---

## 10. Still to do

- **Retrofitting a messy incumbent** with many systems: what it takes to reach this design, and what to throw away. The Zedra case study is planned as the real test. Inputs gathered so far, not yet a design:
  - **The library's sequence** (assembled from separate vendor claims; inference): read-only extraction first (P210); map what people actually do, not the org chart (P179, P128); find money lost between systems so the retrofit pays for itself (P100, P165); write the policy before building agents (P145, P089); replay production data to prove equivalence (P216); cut over in phases and switch the old tool off (P128, P030); make each site's onboarding repeatable (P187). The record is built beside the old systems, read-only, before anything is written back.
  - **Neon's 36-month template** for a 300-person accounting partnership *(Neon, reasoned; figures unchecked)*:
    - corporate giants can retrofit by decree; partnerships need partner consent, so the retrofit is a governance project first;
    - finance the revenue dip explicitly, rather than hoping it does not happen;
    - keep the existing client contracts in the firm rather than moving clients to a new company, which triggers re-tendering and loses consent;
    - pay partners who give up hours a royalty on the playbooks and tests their judgement built;
    - the most likely failure is partners voting to stop during the dip; the alternative is selling the book to a firm already built this way.
  - **Tensions to settle:** the cheapest process-mapping tools watch people (library P179), against G8; and plain integration may deliver the first gains before any agent (P173).
- **Where to build or invest,** in detail, across the whole map of services rather than only these seven.
- **A blind test on a service none of the seven shaped:** statutory audit.
- **Putting the work into the library** as a draft synthesis, with your notes.
- **Compare with ChatGPT's independent report** when Ben commissions it.
- **Re-size the contenders** (v3: narrowed). Accountancy, commercial legal, cross-border payroll, and claims or lettings, under engineers counted in cost of delivery, real review hours by layer, the price-war test and the copycat test (§5B). Probate and home care are parked as first firms.
- **Blind tests:** statutory audit, plus an independent loan or security agent, to test the §5B barriers and the proposed merges of elements.
- **Check Neon's load-bearing figures** against primary sources (filings, court and regulator records), not against Neon's own research files.

---

## Change log: version 1 to version 2

| Where | Change | Source |
| --- | --- | --- |
| Header | Built on architecture v2; Neon facts unchecked | — |
| §1 | New parameters; client-effort check; three-part pricing; three review layers; economics test as step 14 | Architecture v2 |
| §2.1 | Sixth layer: deployment (product owner per case type, adoption leads) | Library N060, N016, N071, N088, P159 |
| §2.3 | Agent position lifecycle; pinned models, drift probes, open-weight swap drills | Library N078, N086, N048; Neon round 1 (resilience) |
| §2.4 | Sizing on expert minutes per acceptable output; three review layers with Neon's ranges; worked illustration; two levers before the review rule; review rules already in force | Neon round 2 §4; library N069, N065, N067, P068, P048 |
| §3 | Principles 16 to 18 (judge before you look; the client's time is our cost; nothing from outside commands an agent); 15 extended | Architecture v2 G5, G6, G8; library P173 |
| §4 | Blind-first review as the design against deference | Library L014 |
| §5 | Shadow mode; graveyard; client-effort, review and autonomy measures; unassisted competence | Neon round 2 §4; library N050, N053, B7 |
| §5A | New economics section: engineers as cost of delivery, margin ranges, fixed stack cost and staging, four-way split, price-war test, who keeps the saving | Neon round 1 and round 2 §4, §7; library N081, L018 |
| §6.1 | Day-one rule for shadow AI in acquisitions | Library P119 |
| §6.2 | Record in client's tenant; quarantined parser; walk-away line; intake filters; blind review interface and planted errors; graveyard and adversarial tests; model pinning and replay; learning across clients replaces pooled data; token spend may exceed band; per-client licence "scale tax" | Neon round 1; library P216, N080, P039 |
| §6.3 | Cohort exposure caps tied to capital; instant rollback; surge pool; regime-shock mode; revert rate | Neon round 1; library B33, P009 |
| §7 | Co-insource tier | Neon round 1 (enterprise region) |
| §8 | 2027 promise timed later; staged client onboarding; new firm or giant; four new stop rules | Neon round 2 §2, §8; library N015, N045, N086, P012, N001, N004 |
| §9 | Two new criteria; customs broker as an outside candidate | Neon round 2 §8 |
| §10 | Retrofit inputs from the library and Neon; ChatGPT comparison and re-sizing added | Library synthesis §5; Neon round 2 §6 |

**Not adopted from Neon.** Its concrete organisation charts at $5M, $30M and $100M and its bottom-up customs model are left in Neon's report, not copied here: they are for one service and rest on unchecked figures. They are worth revisiting if the customs broker is pursued.

---

## Change log: version 2 to version 3

| Where | Change | Source |
| --- | --- | --- |
| Header | Built on architecture v3; version 3 summary | — |
| §2.5 | New: what a firm puts in place at each of three stages, with triggers that override size | Neon review of v2, point 4 |
| §5B | New: what keeps competitors out (licences, required independence, loss history, counterparty acceptance, density, the evaluator); the copycat test; the valuation trap; three financing routes; rules | Neon review of v2, points 1 and 2 |
| §8 | New: build under today's law from 2027 to about 2029 | Neon review of v2, point 5, as narrowed and agreed |
| §9 | Probate and home care parked as first firms | Neon's sequencing note, agreed with reasons given |
| §10 | Re-sizing narrowed to the contenders; loan-agency blind test; fact-check against primary sources | Neon's sequencing note |
