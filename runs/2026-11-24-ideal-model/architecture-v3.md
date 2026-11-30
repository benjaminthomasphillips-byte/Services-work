# The architecture of an AI-native services firm, version 3

Consolidated by Claude. Version 1: 24 November 2026. Version 2: 30 November 2026. Version 3: 30 November 2026.

**What changed in version 3.** Neon reviewed version 2 and Ben accepted four of its points. Version 3:
- splits review into work that can wait and live work (G5);
- names what keeps competitors out, now that lock-in has been designed away (G13, and a new section in the base design);
- keeps law reform in the architecture but bars the 2027 to 2029 build from depending on it (G3);
- adds a selling caveat to openly priced credit (G2).

The base design (`step-4-building-the-firm-v3.md`) adds stages by firm size and how the firm is financed. Neon's proposed merges of elements are not made; they will be tested in the statutory audit and loan-agency blind tests. Each change is in the version 3 change log at the end. Neon's figures remain unchecked.

**What changed in version 2.** Version 1 was built from our own seven redesigns and a blind re-score. Version 2 folds in two outside sources that challenged it:

- **the AI implementation library review** (`library-review/`), especially its counter-opinions, which were held back at Ben's request and are now incorporated;
- **an independent report and addendum from Neon**, commissioned with `prompts/independent-commission.md` and `prompts/neon-follow-up.md` (Part A sections 2 to 8, and Part B).

**Neon's facts are unchecked.** Ben chose not to run the fact-check (section 1 of the follow-up) for now. Where version 2 rests on a Neon figure, it is marked *(Neon, unchecked)*. Neon's numbers are treated as reasoned estimates, not evidence. Its structural arguments are judged on their logic.

Every change is listed in the change log at the end, with its source. Sections that did not change keep version 1's wording.

## How it was derived

The architecture comes from seven level-3 redesigns of services firms. Each was designed from the client's outcome, not from today's task list, then reviewed by a builder and a practitioner and revised:

- accountancy for small businesses;
- residential lettings;
- commercial legal for growing companies;
- insurance claims;
- probate;
- home care;
- cross-border payroll.

The elements were then scored three ways:
- by the designs' own authors;
- by two independent scorers who saw the designs with all verdicts removed (a strict architect, and an operator asking whether the wording would guide or mislead a builder);
- by a reconciliation of the three.

Where at least two of the three sources pointed the same way, the change was made. The working files are in this folder: `architecture-scorecard.md`, `blind-score-a.md`, `blind-score-b.md`, `blind-reconciliation.md`.

Version 2 then tested the result against the library review and Neon. A change was made where an outside source gave a mechanism our design had missed, or where it agreed with a weakness our own reviews had already flagged. Where Neon and our design simply disagree on a judgement, both views are recorded in section 8 rather than one being adopted.

**What it is.** A reasoned design, tested against seven cases, two independent readings and one independent outside design. It is not evidence that such firms work. All headcount and economics figures are conjecture.

---

## 1. The architecture in one paragraph

An AI-native services firm:
- keeps a shared, live record of the thing it serves, with authority to act recorded in it, held where the client controls it;
- acts where its client's acts take effect, in whatever money position its legal role requires, within policies written in layers by those with the right to write them;
- sells conditions kept true and moments made fast, prices execution, sign-off and guarantee separately, and backs what it promises with capital sized for a bad year;
- decides, component by component, whether agents, owned crews or people produce the work, and puts a named person wherever judgement, accountability, opposition, crisis or consent meet the service;
- **makes that person's review real: machines check everything checkable, and people judge the ambiguous cases before they see the agent's answer;**
- **moves work to where information is born without moving effort onto the client, and measures the client's effort as a cost;**
- names every party it affects and whose outcome it serves, and builds its revenue so it never gains from their loss;
- designs for capacity in time and for the service to survive the firm;
- runs on an engine that turns every case into a tested improvement, governed by people who own the definition of good, while it deliberately grows the next generation of those people.

---

## 2. Where it applies: by component, not by service

Every service mixes components. Ask what each component produces.

| What the component produces | What the architecture is for it | Seen most in |
| --- | --- | --- |
| **Information, a decision, money, or uncontested legal status** | The whole design | Accountancy, payroll, most of probate |
| **Contested status** (an opponent is involved) | The design, plus rules for privilege and for adversaries | Legal, claims |
| **A physical change to a thing** | The control layer, plus owned capacity and capital | Lettings, claims |
| **A human act** (care, comfort, presence) | The governance, payment and workforce design around the act, not the design of the act itself | Home care, probate at the moment of death |

**Confirmed independently.** Neon's own map, built without sight of ours, drew the same line: information and decision work bundles into full-stack firms, while physical and relational work keeps a large human core and gains most from coordination, not production. *(Reasoned; two independent derivations agreeing is weak support, not proof.)*

---

## 3. The core: thirteen elements in five groups

Thirteen elements is close to a checklist. Grouping them shows what each is for.

### Group A. The record and the right to act

- **G1. Shared record.** A live record of the thing the service is about: the business, the home, the estate, the person, the employment. It is owned by whoever owns the thing. Every entry has a known source and is added to, never edited. It is readable by every party with a right to it, and able to outlive the relationship and the firm. Where disclosure to an opponent is possible, advice sits in a separate protected layer, and the working record is written for its most hostile reader.
  - **Where it lives (new).** By default the record sits in the client's own tenant or storage, and the firm works on it under the authority in G12. That is what makes G10 credible and keeps the firm from becoming a toll-gate.
  - **Who may keep it (new).** A record that others rely on needs legal or statutory backing, or a recognised standard, before counterparties will act on it. Whoever keeps a shared record is barred from monetising access to it. Where the keeper would be tempted to charge a toll, or the setting is adversarial, the fallback is a record each party holds encrypted, sharing only signed attestations of the facts the other side needs ("rent paid to date", "deductions correct") rather than the data.
- **G12. Authority as a record.** Who may act, on what, within what bounds, granted by whom and until when, is signed and held in the record. Where counterparties will not yet rely on it, the firm buys them the same assurance and argues for the law to recognise it.
- **G8. Evidence and adversaries.**
  - Collect only for a stated purpose, more narrowly in a home or on a body.
  - Never track what can be declared.
  - Evidence may always help the person. It may count against them only where law requires or permits it and they were told when it was collected.
  - Design for parties who deceive and who learn: gaps in where evidence came from trigger scrutiny, and fraud handling is kept separate from settlement.
  - **Untrusted inputs are read by a component that cannot act (new).** Documents, emails and messages from outside the firm are first read by a parser with no tools and no write rights, which turns them into structured facts. Only those facts reach agents that can act. A hidden instruction in a counterparty's document then has nothing to command.
  - **Negotiating agents get a walk-away line they cannot see past (new).** Where an agent negotiates with another party's agent, the client's walk-away position is held by a separate component that answers only "accept or not". The negotiating agent never holds the number, so it cannot be talked into revealing or breaching it.
  - **Flood filters (new).** Where counterparties can generate claims, complaints or correspondence at machine scale, intake has volume and similarity filters, and adaptive opponents are assumed: an agent that passes every test can still be learned and gamed once live (library N079, B29).

### Group B. Acting in the client's world

- **G6. Capability where information is born, without moving effort onto the client.** The firm's capability sits where information is born and decisions are taken. That may be the client's systems, the thing itself, counterparties' systems, or a third party the client deals with in calm times. Where a regulator holds the client responsible, the client oversees the firm live.
  - **The trap (new).** Moving work to the source can quietly move it onto the client: more approvals, more uploads, more questions in chat. Then the firm's costs fall because the client's rise.
  - **The rule (new).**
    - Use machine connections first (bank feeds, payroll and invoicing systems, device data); ask a person only for what no machine holds.
    - Where a decision is needed, propose a default and act on it unless the client overrides within a stated time, rather than waiting for an answer.
    - Measure the client's effort as a cost: client minutes per outcome, the share of cases needing the client to step in, and the share that stall waiting for them.
    - Set a budget: client effort may not rise by more than a set fraction of the firm time saved. Neon suggests no more than 0.10 client minutes per firm minute saved *(Neon, a design rule rather than a fact; the number is a starting point)*.
- **G2. Acting in the flow, with the money position set by role.** The firm acts where the client's acts take effect (money, commitments, work, destinations), under a mandate that can be withdrawn, and is never a payee that nobody checks.
  - As the client's agent, it acts from the client's account.
  - Where law or contract makes it the principal, it advances money only by necessity, earns nothing from holding it, prices any credit openly, backs the role with capital and makes it transferable.
  - **How the principal funds it (new).** Either the client posts collateral (a deposit or letter of credit) and the yield on it goes back to the client, or the firm extends credit at an open, stated price. Both are sized for a bad year. Neither may become a hidden float. (Library N073 records a rival planning to fund itself by holding collected client money for about 80 days: exactly what this rules out.)
  - **Selling it (new in v3).** Incumbents in payroll and corporate services often earn a large share of profit from float and foreign-exchange spreads, which lets them advertise a lower headline fee. Neon puts it at 15 to 25% of profit in small-business payroll *(Neon, unchecked)*. Open pricing wins with buyers who audit total cost, and can lose headline-price tenders with small businesses. The answer is to sell on total cost, with the rival's float and spreads shown, not to bring back hidden float.
- **G3. Policy as work, in layers.** The firm makes, tests and maintains the client's policy, and acts within it.
  - Rules come in layers, each owned by whoever has the right to write it: the state, collective agreements, the client.
  - Overrides are allowed and named.
  - A decision that harms a party who did not set the policy may apply only rules that party was shown in advance, with a fast appeal to a person. Otherwise a person decides.
  - The firm works with the rule-writers to change the layers it does not own. Law reform is part of the product where the law is the bottleneck.
  - **But the first years must not depend on it (new in v3).** A firm founded in 2027 must make money under the law as it stands, using pushes already enacted (Making Tax Digital is one). Reform is upside from about year 5. Changes to law and professional rules routinely take seven to twelve years, and many stall *(reasoned; Neon's examples unchecked)*. The architecture still designs for the reformed world; the build plan does not bet on reaching it.

### Group C. What is sold and promised

- **G4. Conditions and moments.** The firm sells conditions kept true ("tax already set aside", "the home is dry and legal", "the estate is routed") and moments made fast (a contract signed today, a claim settled this week). Each condition is designed to shorten its moment. Where the thing declines, conditions are judged against its expected path.
- **G13. Promises priced and backed.** The firm guarantees what it controls and never guarantees what the law already gives. Physical promises, credit and losses that hit many clients at once are backed by capital sized for a bad year. Outcome risk beyond that is placed with a capital partner, priced from the firm's own evidence.
  - **Price in three parts (new).** Execution (doing the work), sign-off (a named person's accountable judgement) and guarantee (capital behind the result) are priced separately, even when sold together.
  - **What protects the sign-off and the guarantee (new in v3).** They hold their price only where something stops a rival offering them. The strongest barriers are institutional: a licence or authorisation to do the work, a statutory appointment, or a role the law or market requires to be independent of the parties (a lender cannot act as its own loan agent). These are compatible with the rest of the architecture because they protect the firm without holding the client's record or money hostage. The base design (§5B) sets out the full answer.
  - **Never sell execution alone at a flat fee (new).** Execution is what AI makes cheap for everyone, so a flat fee for it alone falls to marginal cost in a price war. Neon's stress test shows flat-fee execution margins collapsing within one or two renewals once several firms reach similar automation *(Neon, reasoned)*. Sign-off and guarantee hold value because they are scarce and carry liability. The library agrees from the other side: no held case shows a services firm keeping AI savings through a renewal (library L018), and bolt-on value is "competed away to customers within 18 months" (L018).

### Group D. Who produces, and who is trusted

- **G5. Who produces, and where people stand.**
  - Decide what produces each component: agents for information, decisions, money and status; people or owned crews for physical change and human acts.
  - Where people produce, agents exist to return their time.
  - Put a named person wherever judgement, accountability, opposition, crisis or consent meet the service.
  - **Make review real, not ceremonial (rewritten).** Version 1 said "sampling, or review of every output". That choice turns out to be false. When an agent is usually right, people who review its answer mostly agree with it: experts in one trial took the agent's lean 86% of the time (library L014, N018, secondary summary), and showing the agent's reasoning did not improve joint performance (L014). Skimming and approving every output costs the most and catches the least. Review is therefore designed in three layers:
    1. **Machine checks for everything checkable.** Reconciliations, rule tests, totals, cross-references and second-model checks run on every output. Anything that fails goes to a person as an exception, not for approval.
    2. **Blind-first judgement on the genuinely ambiguous cases.** A person forms and records their own view before seeing the agent's answer, then compares. Neon estimates 8 to 15% of items in a typical professional flow, at 15 to 30 minutes each *(Neon, unchecked estimate)*.
    3. **Blind sampled audits.** A further 2 to 5% of items the machine and the agent both passed are re-done blind by a person and compared *(Neon, unchecked estimate; library N069 records an NHS contract already requiring independent audit of at least 5%)*.

    Skim-and-approve is not used anywhere.
  - **Live work is different (new in v3).** Blind-first review suits work that can wait: tax positions, risk ratings, claims decisions, audit sign-off. It cannot work in live, contested moments: a negotiation call, a lender's waiver call, an adjuster on the phone during a storm. There the person acts with the agent's brief in front of them, so quality comes from:
    - limits agreed in advance, written into the authority record (G12);
    - the client's walk-away line held separately, so neither person nor agent can concede past it (G8);
    - a blind review afterwards of a sample of live sessions, against what a reviewer would have done;
    - a record of the session good enough for that review.

    Every case type is labelled as waiting or live, and its review is designed to match.
  - **Measure whether review works.** Track:
    - how often blind reviewers disagree with the agent;
    - how often an override turns out to be right when the outcome is known;
    - how many deliberately planted errors the review catches.

    A review layer that never disagrees is not evidence that the agent is right.
  - **Size each group from total expert minutes per acceptable output** (library N069), counting checking and correction, and from the review rule that insurers, regulators and courts will accept. The library records at least five rule forms already in use: sampling at a stated rate, every output, a bounded set of permitted actions, review by confidence band, and a person gating only the final act (library N069, P048, P070, P145).
  - **Approvals do not become precedent automatically (new).** A person's approval of an agent's output is not written back into the agent's knowledge or tests unless it came from a blind judgement. Otherwise the firm trains its agents on what reviewers waved through (library B33, P145, P174).
- **G7. Parties, principal and conflicts.**
  - Name every party affected, whose outcome the firm optimises, and the duty owed to each, ranked by law where the law ranks them. Where the person served is not the payer, the person is the principal.
  - **Two kinds of duty to other parties (new).**
    - In a **stewardship** service the firm acts for or on behalf of the other party's interests: tenants in a managed home, beneficiaries of an estate, the person receiving care, employees on payroll. Its revenue must never rise when their outcome worsens.
    - In an **adversarial** service the other party is an opponent: the other side of a contract, a claimant the firm defends against. The firm cannot serve their outcome, and should not pretend to. It owes them procedural fairness: lawful process, accurate statements, and no coercion or deception, including by its agents.

    Version 1 applied the stewardship rule to everyone. That was too strong for legal and claims work, where an opponent's loss is sometimes the client's gain. *(Neon, Part B; reasoned.)*
  - Where a revenue line could rise against a party's interest, keep deciding separate from earning, price by band or form, check a sample independently, and disclose what remains.
  - The firm earns nothing from:
    - holding money;
    - less care;
    - a stewarded party's loss;
    - a client staying in a form or relationship that no longer suits it.
  - There is no self-dealing. This is a real difference from named rivals, not hygiene: the library records rivals earning commission on contractors and holding client money (library F004, N062, N073).
- **G9. Succession of judgement.** Agents remove the work through which juniors used to learn. The firm therefore designs and funds a route to judgement that replaces it (simulation, supervised exceptions, rotations), and agrees with the professional bodies that it counts.
  - **The route must prove unassisted competence (new).** Training counts only if the trainee shows, on cases they handle without the agent, that they can reach and defend the right answer alone. Otherwise juniors learn to supervise an agent they cannot check, and the blind review in G5 has nobody qualified to do it. The library shows the easy path: a 60% cut in senior time spent on juniors, with "no measure of independent judgment" (library P191).

### Group E. Resilience in time

- **G11. Demand in time.** Capacity is shaped to deadlines, seasons, daily peaks, correlated physical surges, and promises that run for decades.
- **G10. The service survives the firm.** The client's record, authority and service can move to another provider, or be taken over by one, if the client leaves or the firm fails. That includes custody over long periods where the promise outlasts the firm. This is not proven until a successor has actually run the service. Holding the record in the client's tenant (G1) is the most practical step towards it.

### Underneath all five: the engine (from step 1)

Every case produces a signal, and an owned process turns signals into tested changes. That process covers:
- corrections sorted by what they mean, separating genuine errors from carried-over preferences (library B3);
- outcomes captured;
- test suites built from real cases, plus deliberately planted errors and adversarial cases that past cases cannot contain;
- changes released in stages and rolled back if they fail;
- each new model tested and adopted, and a dated list of failed uses re-tested at each model release (library L019, N053).

People own the evaluator, meaning what counts as good. Agents improve against it and never touch it. Autonomy is a dial for each type of work, raised on evidence and lowered after failure. **Raise it on four measures (new):** escalations missed, escalations that were unnecessary, decisions reversed, and material errors (library B7, inference).

**The engine has a treadmill (new).** The world keeps producing new exceptions: rule changes, new counterparties, new fraud, new client types. Neon calls this the "Red Queen" problem: the firm must improve just to stand still. Its estimate is that automation may plateau at 60 to 70% of work in many services, with gross margins of 35 to 42% rather than the higher figures if the treadmill wins *(Neon, conjecture)*. The engine must therefore be judged on the rate at which new exception types are absorbed, not only on the share of today's work automated.

---

## 4. Conditional elements, with the condition that switches each on

| Element | Switches on when | What it requires |
| --- | --- | --- |
| **C2. Standards** | Several parties rely on the record or the rules | Run the standard as a company only where those who must rely on it would trust one the firm runs. Maintain rules standards jointly with the rule-writers |
| **C4. Learning across clients** *(renamed from "Pooled data")* | Pooling is lawful, and either untraceable or used only for purposes the law names | Keep each client's data inside that client's boundary. Learn across clients only through anonymised or synthetic test cases and shared rules, never by moving one client's data into another's work. Tune per client inside their boundary. Pool error, outcome and fraud signals only in that form, and price and improve from them |
| **C8. Selling the definition of good** | Clients, peers or their AI can produce the work themselves | License, open or sell layers of the firm's work. Where buyers are rivals, do it through a separate company. **Includes a "co-insource" tier (new):** for enterprises running their own agents, the firm sells the rules packs, the tests, attestation that the client's agents meet them, and a named person's sign-off, while the client's agents do the execution |
| **C9. Pace set by the person** | The person served is the principal, and the service acts on their body, home or bereavement, or they are in crisis. Not where that person is the opponent or physics sets the clock | Pace and dignity outrank speed |
| **C10. A payer who gains from less service** | The payer benefits from providing less: councils, and insurers on some lines | Separate finding need from paying for it |
| **C11. Decline as the trajectory** | The thing served declines: a body, an ageing building, an estate | Measure against an expected path; plan the end |
| **C12. Unpaid co-producers** | Parties other than the client produce part of the service: family carers, tenants, employees declaring their location | Bring them inside the service; pay them where they want it, otherwise protect them and reduce their burden. Their effort counts in G6's client-effort budget |
| **C13. Producing workforce** | People or crews produce the service | Supply, contracts, pay and skill are designed to the shape of demand. Own the workforce where speed or continuity decides the outcome |
| **C14. Machine-speed response** *(new)* | Action is needed faster than a person can be reached: cyber incidents, fraud in progress, market or payment events | Pre-agreed actions the agent may take alone within tight bounds, automatic containment before review, and a person reviewing after the fact within a set time |

---

## 5. The parameters that predict the form

The form the architecture takes in a given service is predicted mainly by these:

| Parameter | Range | What it changes |
| --- | --- | --- |
| **Principals: how many, how aligned, and who is the principal** | One aligned owner; opposed parties; a payer whose interest runs against the beneficiary's | Record ownership, neutrality and advocacy duties, the money position, stewardship or adversarial duty (G7) |
| **Agent or principal in law or contract** | The firm acts for the client, or the law makes it the employer or payer | Money position, capital, credit risk |
| **Who writes the rules** | The client; the state; unions and employers through collective agreements | How policy is layered; who must co-own the standard. *Confirmed by Neon as a real driver.* |
| **Continuous or episodic** | Daily cash flow to once in a lifetime | Conditions or moments; surge capacity; how clients are reached when there is no repeat purchase |
| **Who pays and who benefits** | The same party, or split | Who the principal is; checks that revenue does not rise against the beneficiary |
| **Who controls the outcome** | The firm, or a court, a counterparty, a family, physics | What can be guaranteed; when a capital partner is needed |
| **Client size and in-house capability** | Sole trader to a scale-up with its own general counsel, or an insurer | The firm as the client's function, a layer inside the client's systems, a co-insource partner, or a licensor |
| **What is produced** | Information, contested status, physical change, a human act | Section 2: what the architecture designs |
| **Honesty of inputs and likelihood of dispute** | Calm and honest, to fraud and litigation | Evidence rules, a protected advice layer, separating fraud from settlement, quarantined parsing |
| **Horizon of the promise** | Weeks to decades | Custody, long-tail liability, capital, slow feedback |
| **Speed at which action is needed** *(new)* | Days, to seconds | Whether a person can be in the loop before action, or only after it (C14) |
| **How correlated errors are across clients** *(new)* | One client's error stays with them, to one rule change or model fault hitting every client at once | Blast-radius limits, staged release, capital for correlated loss (G13) |

**Demoted from the main table:** *trajectory of the thing* (improving, stable or declining). Neon argued, and on reflection it holds, that trajectory changes how conditions are judged and priced (C11) and what fiduciary care is owed, but does not change the firm's shape. It is now a modifier on G4 and G7, switched on through C11.

**Scale parameters** set cost and boundary, not shape. These are volume, the number of jurisdictions and density.

---

## 6. The seven services in brief

All figures are conjecture, for 2035, and come from each design. **They have not been re-worked for version 2.** In particular, they were sized before the review design in G5 changed. Real blind review costs more than the sampling most of them assumed, so headcounts are probably low and margins probably high. Neon's estimate for a hybrid professional firm is a gross margin of 45 to 55%, or 42 to 50% with heavy blind review *(Neon, conjecture)*. The figures below also do not separate AI from repricing and consolidation (see section 7, lesson 10).

| Service | What the firm sells | Where it sits | People vs a traditional firm | Margin (landscapes A / B / D*) |
| --- | --- | --- | --- | --- |
| **Accountancy** (5,000 small businesses) | Conditions: tax already set aside, safe to spend, books closed today, a record lenders and HMRC trust; a finance function | Where invoices and payslips are made; in the money flow; in the owner's chat | About 63 to 78, against 110 to 120 | ~31% / 22% / −9% |
| **Lettings** (5,000 homes) | Homes kept legal, safe, dry, paid and ready; a net-yield contract; a renter network | In the home's data, the money, the tenant's phone | 32 to 49 inside, plus a field crew, against 125 to 145 | ~17–19% / — / ~9% |
| **Commercial legal** (growing companies) | Commitments made fast and to the client's policy; readiness for diligence | At the points where commitments are made: sales approval, purchase order, vendor sign-up | ~10 clients per person in landscape A | ~28% / 34% / ~0% |
| **Claims** (insurers) | Prevention, and restoration by a date; paid per policy-year plus a share of the fall in claims | In the insured risk's data and in owned crews | Core 221 to 289, plus about 260 in crews | ~23% in A |
| **Probate** (households) | An estate routed in life, so most deaths need no probate; paid by employers, banks and pension schemes | Where people are well: employers, banks, pension providers | 216 to 321, against about 900 | ~50% / 41% / 15% |
| **Home care** (12,000 people) | A good day at home, per person-week in need bands, with a share of outcomes | In neighbourhood teams of salaried practitioners | 66% to 77% of a traditional provider | ~7% / −4% / −3% |
| **Cross-border payroll** (150,000 employees) | Staff lawfully employed, paid right, every authority square, cost known; the employment form as a setting | In HR systems, banks and authorities' interfaces | 226 to 306, against about 750 | ~45% / 50% / 16% |

\*A: capability compounds. B: capability plateaus. D: prices collapse. Not every design gave figures for every landscape; a dash means none was given.

---

## 7. What the tests taught, across all seven and the outside sources

1. **Redesign, do not automate.** Automating today's steps (level 1) is already being done, and fast, by AI roll-ups such as Dwelly. The gains come from moving to where information is born (level 2) and redesigning the service and the firm's boundary (level 3).
2. **The bottleneck is usually outside the firm.** Owners who do not answer, landlords and contractors who go silent, counterparties and authorities. Redesign removes the wait through contracts, standing policies, money and moving to the source. Sending more messages does not.
3. **The product changes more than the headcount.** In several services the firm sells something bigger than before (a finance function, a yield, prevention, a routed estate), so its people move to different work rather than simply falling in number.
4. **Risk and capital come back** once the firm controls the work. It can then price and back promises, but only for what it controls.
5. **The firm must be trusted by the parties it does not serve:** tenants, claimants, beneficiaries, employees, the person receiving care. That is now core, not hygiene. Toward opponents, the duty is fair process, not their outcome.
6. **Where the product is a human act, labour does not compress.** Agents are judged by the human time they return. The workforce becomes the firm's main design problem.
7. **Judgement must be manufactured,** and the route must prove people can judge without the agent.
8. **Law and institutions are design variables, not only constraints.** Several designs depend on law reform (statutory nominations, wills approved in life, recognised authority records), on counterparties' interfaces, and on the review rule regulators and insurers accept.
9. **Review usually rubber-stamps (new).** When an agent is right most of the time, people approving its work add little. Real review is blind and targeted, and costs more than the sampling most of our designs assumed (G5).
10. **The firm keeps a saving only if it owns something the client cannot get elsewhere (new).** Savings on flat-fee execution pass to clients within a renewal or two (library L018; Neon's stress test). They are kept where the firm holds the record, the data, a wider scope, sign-off or a guarantee. Any margin claim must split the gain four ways: repricing, more volume or scope, cheaper labour, and true AI productivity at constant scope on the same clients. A tax firm in the library cut its work about 75% and its revenue about 15%, keeping owner earnings, purely by moving to subscriptions, with no AI (library N081): the control case.
11. **Moving to the source can move effort onto the client (new).** It must be measured and budgeted (G6).
12. **Plain rules and integration may deliver the first gains before any agent (new).** The library's strongest retrofit examples credit integration and explicit rules, with AI supplementary (library P173, P165, P100). That supports writing policy first (G3) and does not weaken the architecture, but it does mean "agents by default" is the wrong reading of G5.

---

## 8. Limits and open questions

- **Origin bias.** Every element's wording owes something to these seven services, and the first wording came from accountancy. The next blind test should use a service none of them shaped. **Statutory audit** is the obvious candidate: the payer is the audited company, while the beneficiaries are shareholders and the public.
- **Thirteen core elements is a lot,** and version 2 adds rules inside them rather than removing any. Further use may show some can merge.
- **The review rule is still the biggest unknown for headcount,** but the question has changed. It is no longer "sampling or every output". It is which mix of machine checks, blind judgement and blind audit regulators, insurers and courts will accept, and how much of a flow is genuinely ambiguous. That share drives headcount more than anything else.
- **Who wins the end state (new disagreement).** Neon concludes that corporate giants with distribution (Intuit, Marsh, Optum, Accenture are its examples) are best placed for much of the 2030s end state, and that new firms are strongest in the fragmented middle market, where no giant has distribution and owners are selling. Our design assumed a new firm could lead. Asked to argue the opposite, Neon kept its view for most regions. This is not settled, and it matters most for where to build or invest. *(Neon, reasoned.)*
- **Moats may erode (new).** Data portability rules such as the EU Data Act make records easier to move, which helps G10 but weakens lock-in. Insurance for AI errors may become a commodity, which weakens guarantee as a scarce product. If both happen, what is left is the evaluator, the judges and the relationship. *(Neon, reasoned; regulation dates unchecked.)* **Version 3:** that list was too thin for small and mid-market clients. Licences, statutory appointments and required independence are added as the main barriers; see base design §5B.
- **Learning across clients may be unlawful or unwelcome (new).** Clients, especially enterprises, may forbid it contractually, and data protection may forbid it in law. C4 is written to survive that, but the compounding argument in step 1 is weaker if cross-client learning is limited to synthetic tests.
- **The treadmill (new).** If new exceptions arrive as fast as old ones are absorbed, automation plateaus and margins sit nearer 35 to 42% than the higher figures *(Neon, conjecture)*.
- **Agents still break on multi-step judgement (new).** The library records a peer-reviewed benchmark with 41 to 87% failure across seven agent frameworks, and builders saying verification now takes longer than building (library N015, N045, N086). The designs' 2035 figures assume this improves.
- **Ownership may not be the cause (new).** A working paper in the library finds AI-native start-ups about 25% smaller, mostly where AI is built into what is sold (library N127). The product route (C8) may explain more of the headcount gap than operating firms does.
- **Limiting the blast radius,** so that one bad change cannot reach every client at once, is now a parameter (correlation of errors) but is still untested as an element.
- **"The service survives the firm" is unproven** until a successor has actually run a service.
- **All economics are conjecture.** All company figures cited in the designs (Dwelly, Pennylane, Crosby and others) are self-reported. Neon's figures are unchecked.

---

## Change log: version 1 to version 2

| Where | Change | Source |
| --- | --- | --- |
| Header, derivation | Added the outside sources, the rule for adopting a change, and the warning that Neon's facts are unchecked | — |
| §1 summary | Added real review, client effort, record in the client's control, three-part pricing | Follows the changes below |
| §2 | Noted that Neon's independent map drew the same component line | Neon round 1, map of services |
| G1 | Record held in the client's tenant; shared records need legal backing; keeper may not monetise access; encrypted client-held records with attestations as the fallback | Neon round 1 (primitives), Part B on hypothesis 1 |
| G2 | Principal funds the role through client collateral with yield returned, or openly priced credit | Neon Part B on hypothesis 2; library N073 |
| G4 | Unchanged | — |
| G5 | "Sampling or every output" replaced by three layers (machine checks, blind-first judgement, blind audit); no skim-and-approve; review measures; size on expert minutes per acceptable output; five rule forms already in use; approvals not written back as precedent unless blind | Neon round 2 §4; library counter-opinion 1 (L014, N018, B33, P145, P174), findings 1 and 2 (N069, P048, P070, P145) |
| G6 | Renamed; the client-effort trap and rule: machine connections first, default with passive override, client effort measured, a client-effort budget | Neon round 2 §4 |
| G7 | Stewardship and adversarial duties split; conduct noted as a real difference from rivals | Neon Part B on hypothesis 3; library F004, N062, N073 |
| G8 | Quarantined parser for untrusted inputs; walk-away line held separately; flood filters; adaptive opponents | Neon round 1 (security); library counter-opinion 3 (N079, B29) |
| G9 | Route must prove unassisted competence | Neon Part B on hypothesis 5; library P191 |
| G10 | Linked to the record held in the client's tenant | Follows G1 |
| G13 | Price execution, sign-off and guarantee separately; never sell flat-fee execution alone | Neon round 1 economics and round 2 price-war test; library L018 |
| Engine | Separate errors from preferences; planted and adversarial tests; graveyard of failed uses; four measures for raising autonomy; the treadmill | Library B3, L019, N053, B7; Neon round 1 ("Red Queen") |
| C4 | Renamed; tenant boundaries; learning across clients only through anonymised or synthetic tests; per-client tuning | Neon round 1 (data) |
| C8 | Co-insource tier for enterprises running their own agents | Neon round 1 (enterprise region) |
| C12 | Co-producers' effort counts in the client-effort budget | Follows G6 |
| C14 | New: machine-speed response | Neon round 1 (map dimension: speed) |
| §5 parameters | Added speed at which action is needed and correlation of errors; "who writes the rules" confirmed; trajectory demoted to a modifier | Neon Part B on hypothesis 4; Neon round 1 map |
| §6 table | Warning that figures predate the review change and do not split AI from repricing; Neon's margin range | Neon round 1 economics; library N081 |
| §7 lessons | Added 9 (review rubber-stamps), 10 (who keeps the saving; four-way split), 11 (client effort), 12 (rules and integration first); amended 5 and 7 | Neon round 2 §4; library L014, L018, N081, P173, P165, P100 |
| §8 limits | Reframed the review unknown; added who wins the end state, eroding moats, cross-client learning, the treadmill, agents on multi-step judgement, ownership may not be the cause | Neon round 1 and round 2 §2; library N015, N045, N086, N127 |

**Not adopted.**
- Neon's eight-primitive stack as a replacement for the thirteen elements. Its primitives map onto our elements and the technology stack in step 4; the useful parts are folded into G1, G5, G8 and the engine.
- Neon's coined terms (System 3\*, algedonic signals, cybernetic outcome firm). Plain descriptions are used instead.
- Neon's conclusion that giants win most regions, as a design rule. It is recorded as an open disagreement in §8, because it bears on where to invest more than on how to design.

---

## Change log: version 2 to version 3

| Where | Change | Source |
| --- | --- | --- |
| Header | Version 3 summary | — |
| G2 | Selling openly priced credit against rivals' hidden float: sell on total cost | Neon review of v2, point 7 |
| G3 | Law reform kept in the design; the 2027 to 2029 build must make money under today's law | Neon review of v2, point 5, as narrowed by Claude and agreed by Ben |
| G5 | Review split: blind-first for work that can wait; limits, walk-away line and blind sampling afterwards for live work | Neon review of v2, point 6 |
| G13 | Licences, statutory appointments and required independence as what protects sign-off and guarantee | Neon review of v2, point 1 |
| §8 | "What is left" extended to institutional barriers | Neon review of v2, point 1 |

**Not adopted in version 3.** Merging G2 with G6 (they answer different questions). Merging G1 with G12, and folding G11 into G5 and G13, are held for the statutory audit and loan-agency blind tests.
