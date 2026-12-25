# Roadmap

From an idea to a complete, live product: defined with its user, branded,
designed, built by agents, proven and measured. This page merges two projects.
**The `good-software` skills decide what to build and how. Pheromill builds it
safely and proves it.** It replaces the first rollout plan, and it is written
for any person, agent, model or harness that picks the work up.

| | |
| --- | --- |
| **Destination** | A person brings an idea. The factory does everything it can, explains what it does, and lets them correct any step. |
| **Time** | One maintainer, 120 minutes a week: 80 planned, 40 of buffer. |
| **Length** | At most about 109 weeks; a first small site is live by week 18 and the skills are published by week 20. INFERRED, not measured. Only the open milestone and the next are firm; the later ones are directions, revised as in section 6. |
| **State** | [status.md](status.md) says what is proven, this page what comes next. If they disagree, status.md wins. |

**Two ways to use it.** *Skills only*: installed in an AI coding tool people already use; no server, no extra key.
Published in M1. *Full factory*: for solo builders and freelancers who can set up a Linux machine with Docker, provider
keys and access to a forge. A hosted version for people without technical knowledge may follow; it is not planned here.

**User**: whoever defines a product with it, for themselves or a client. Questions and explanations never assume
technical knowledge; installing does. Each product names one responsible user. **Maintainer**: whoever looks after this
repository. The same person can be both.

## 1. Rules of the merged project

| # | Rule |
| --- | --- |
| R1 | **Code decides whenever a rule can.** Models propose and judge only what a rule cannot; their answers are schema-checked, and a crash or a malformed answer is never a yes. |
| R2 | **Guardrails live outside the agent**, in the infrastructure, and are the same for every product. Architecture, practices and tools are chosen per product. |
| R3 | **No human code review, at any risk level.** Checks, AI reviewers of another model family, a refuter and the merge queue do it. People judge specifications, alerts and the running product. |
| R4 | **Everything is automatic from the first day.** A high risk alerts and does not wait: what changed, what could go wrong, how to undo it, in plain language. The person acts if they want to. |
| R5 | **The author is never the judge.** A model never merges, deploys or edits its own guardrails. Deterministic code merges what passed. |
| R6 | **The same steps for every kind of product**; the answers differ, never the process. |
| R7 | **Each step can be explained and corrected.** Explanations are offered, never imposed, and never block the work. |
| R8 | **Skills stay short**: `SKILL.md` at most 100 lines, session hook 400 words, small-bug route 3,000 words, `verify.py` 2,221 lines with no new isolated pattern. One step loads one method skill, plus the technology skills it needs. |
| R9 | **No rule is removed without usage data.** The only exceptions are the resolutions of section 3, decided by the maintainer. |
| R10 | **Expect AI to change.** Watch, test and adapt all the time; prefer a maintained tool behind a port to code of our own, and delete what models or tools have made useless. |
| R11 | **Nothing invented.** Statements in reports carry a label: VERIFIED, MEASURED, OBSERVED, ASSUMED, INFERRED, UNKNOWN or REJECTED. Without evidence it is ASSUMED. Capabilities keep the registry statuses. |
| R12 | **The product comes first.** From M1-10, code counts each week what reached a product, what went into the factory, and what people had to do. Two weeks without a product change: factory work pauses until one lands. |

### What waits for a person, and nothing else

| Waits | Why | What the person does |
| --- | --- | --- |
| A specification and the proof named for each criterion | It is the decision that matters most | Approve or correct it once, in plain language, or choose "use your recommendations", which approves it |
| A question the specification does not answer | Agents never guess | Answer; other tickets continue |
| A change to the factory's own rules: gates, risk rules, permissions, routes, CI, agent rules, and the skills or prompts that judge or block work (reserved paths, CRITICAL) | A factory must not loosen itself | Approve from the evidence |
| A critical action: real payment setup, production secrets, data deletion, DNS, store submission | It cannot be undone | Perform it, from a procedure an agent wrote |

Each item blocks only itself. Choices about sign-in, money, personal data, data
structure, public interfaces and new dependencies are made in the
specification; building what was approved then alerts (R4) and lands.

### Risk levels

| Level | Covers | Lands |
| --- | --- | --- |
| LOW | Documents, tests, plain pages | Alone, after checks and an AI review |
| MEDIUM | APIs, jobs, critical journeys | Alone, with a written plan first |
| HIGH | Money, sign-in, personal data, migrations, core, new dependency, changed test, the text of every other skill | Alone, after a security or test review as well, with an alert |
| CRITICAL | The factory's own rules | After a person approves |

Measurements never add a human wait. When results get worse, code tightens the
gates by itself, within limits set in advance: another reviewer, smaller batches, slower release. Agent routes
are graded by replaying known work: ungraded runs only the reference set, C works
LOW, B up to MEDIUM, A everything an agent may propose.

## 2. What the user lives through

| Step | The factory proposes | Checked by code |
| --- | --- | --- |
| 1. Interview | One question at a time, each with a recommended answer, until no open question would change a decision. Facts are looked up, never asked | Every answer is confirmed or marked ASSUMED |
| 2. Audience | Who it is for, their needs, words and alternatives | Sources cited; nothing presented as research without one |
| 3. Profile and decisions | Risk, scale and constraints; then process, architecture, practices and tools, with pros, cons and a rejected option | Each choice cites the rule and the profile value behind it |
| 4. Brand | Positioning, name options, voice, brand book, logo directions | Contrast, small sizes, one color, vector files, asset licenses |
| 5. Design system | Look and feel, tokens, components, key screens and all their states | Tokens used everywhere, accessibility, visual comparison |
| 6. Specification and backlog | Criteria with their proofs, one glossary, milestones, tickets | Every criterion has a proof and a ticket |
| 7. Build | Tested changes on a preview the user can open | All gates |
| 8. Launch | Staged release with a rehearsed way back | Same artifact promoted, health checks |
| 9. Learn | Use, errors, conversion and awareness, then what to improve | Numbers from the product, never estimated |

At every step the user can **accept, correct, ask why, or let the factory use its
recommendations**. In that last case every reversible choice becomes a recorded
assumption and the work goes on. Each result records what it
was built from, so a correction marks everything that depends on it as out of
date, and only that is redone.

**Learning along the way.** One skill explains the product to its user: how a
part works, a walk through the code and the database, why a decision was made,
what else was possible, and what they could change now. The user chooses off,
short or deep, and it adapts to what they already know.

## 3. Contradictions and how each is resolved

| # | Contradiction | Resolution | Where |
| --- | --- | --- | --- |
| C1 | The product template imposes domain-driven, hexagonal design everywhere. The skills choose per product. | The choice wins. The template keeps the safety rules and receives the chosen rules from the decisions. This repository keeps its own layers. | M1-5 |
| C2 | The skills require a person to review every sensitive change. Rule R4 alerts and continues. | The person decides in the specification; the change then lands with an alert. Extra AI reviews, staged release and a way back replace the human code review. | M1-3, M3-3 |
| C3 | This repository planned CRITICAL changes landing alone. The original goal excluded it. | Reserved changes wait and critical actions are done by a person. The old phase 5 is removed. | M3-1 |
| C4 | The skills say an agent never merges. The factory merges without a person. | Both hold (R5): code merges, never a model. | M1-3 |
| C5 | A deep interview asks until everything is clear. The skills stop at 5 questions. | Depth replaces the count: stop when no answer would change a decision. The user can stop at any time and keep the recommendations. | M1-4 |
| C6 | The skills ask at gates. Factory steps run with nobody present. | One text, two modes. *Conversation mode* talks to the user, steps 1 to 6. *Factory mode* does one step in one role and writes any question to a checked file. | M1-3 |
| C7 | The skills start sub-agents and review in two stages. The pipeline already does both. | In factory mode the pipeline does it. Used alone, the skills keep the full method. | M1-3 |
| C8 | Pheromill is JavaScript without dependencies (D-10). `verify.py` is Python. | `src/` stays JavaScript. `verify.py` runs as a contained check without network, standard library only. | M4-2 |
| C9 | Two detectors of weakened tests. | Run both, either can only raise the risk; then keep one owner per rule, on data. | M4-2, M5-3 |
| C10 | Agents record their own test runs, so they could forge them. | The factory reruns them: new tests alone must fail on the trunk, the whole change must pass. | M4-3 |
| C11 | The skills show the author every test. Pheromill hides acceptance scenarios. | The author's tests are visible, the scenarios hidden, the criteria shared. The user may see everything. | M1-3 |
| C12 | Different limits for size, rounds and repeats. | Aim for 200 lines, split at 400, refuse above 500. Two rounds. Three repeats propose a rule. | M1-3 |
| C13 | Instructions live in three places. | `AGENTS.md` and `.agents/` are the source; harness folders are generated and compared in CI. | M1-2 |
| C14 | The original goal used Superpowers and BMAD. The skills set out to be a new method. | `good-software` is the only method; the others are measured against it. | M1-3 |
| C15 | Records are kept in different folders. | One place per fact: product decisions in the product repository, run evidence in the ledger. | M1-3 |
| C16 | Everything here is English only. A product's audience may not be. | Code and documents in English; the product speaks its audience's language. | M1-5 |
| C17 | MIT skills in an Apache 2.0 project, with an unfilled author field. | Fill it at the source, then keep the MIT notice with the imported files. | M0-1, M1-1 |
| C18 | The skills' session hooks act as guardrails. | They are a convenience when the skills are used alone. No gate relies on them (R2). | M1-3 |
| C19 | A target number of tests can be inflated. | Watch coverage, mutation score, trap recall and false alarms instead. | M5-3 |
| C20 | D-05 and the first plan made autonomy something to earn, tier by tier. | Automatic from the first day (R4). Tiers and promotion are removed; measurements adjust the gates instead. | M0-3, M2-8, M3-1, M8-3 |
| C21 | All of `src/**` is reserved here, so every change would wait for a person. | Reserve only what R5 and the table above protect; the rest lands alone. | M0-5 |
| C22 | Agent rules wait for a person, and skills are read by agents. | Only what judges or blocks waits: review, refutation, verification and security skills, and `verify.py`. The other skills are HIGH: they land alone, with an alert. A generated copy has the risk of its source. | M1-2 |

## 4. Decisions still open

The text after the colon is a working assumption. The named milestone cannot
close until the maintainer confirms it in [decisions.md](decisions.md).

- PROVISIONAL(python-checker): `verify.py` stays in Python, an exception to D-10. Needed by M1.
- PROVISIONAL(host-and-families): two model families, then one Linux host, names to choose. Needed by M1 for the families, M2 for the host.
- PROVISIONAL(engine): our own engine. If Fabro (MIT) meets every condition of the trial M1-12, it becomes the engine, M2 is re-planned before it opens, and we keep only what it lacks: hidden scenarios, the refuter, the proof registry. If it is close, both run M2-9. Needed by M1, or by M2 if it is close.
- PROVISIONAL(spend-ceiling): at most 45 USD a month, the top of the original 5 to 45 target; new work pauses at the ceiling. Needed by M0.
- PROVISIONAL(bridge-reviewer): CodeRabbit, with PR-Agent (MIT) ready behind one switch, on a model family other than the author's, until the factory's own reviewers run. CodeRabbit may share that family, which R3 accepts only for this period. Kept after M5 only if it catches more. Needed by M0.
- PROVISIONAL(pilot-product): the 4 to 6 page website to build, and for whom, with no personal data. Needed by M1.
- PROVISIONAL(mobile-stack): Expo as the starting point; the product's own decisions confirm or replace it. Needed by M9.

Already in decisions.md: `license` (M0), `promotion-thresholds` (closed by C20 in M0) and `calibration` (M5).

## 5. How to take over this work

1. Read `AGENTS.md`, this page, [status.md](status.md) and [decisions.md](decisions.md).
2. Take the first open ticket of the first open milestone. One milestone is open at a time and its scope is frozen; product tickets live in the product's repository and continue beside it (R12).
3. Write it with the ticket form: scope, out of scope, criteria with their proofs, likely files, 1, 2, 3 or 5 points. Split it if it is larger, and give a criterion that needs a real outside account its own ticket.
4. Write the failing test, then the change. Run `node scripts/verify.js`.
5. Update the registry claim, add one for a new capability, tick the row here, and stop at the pull request.

Stop and ask when a row depends on section 4, can be read two ways, or conflicts
with a rule. Rows marked **MAINTAINER** are not for agents. **When you edit this
page**, check it against sections 1 to 3 and the list in section 9; fix every
place a change touches in the same commit.

**Every commit is public.** One topic, squashed, green on `main`, with a message that says what and why. No secret,
personal data, private name, machine path or raw transcript. Third-party material comes with its source and license.
History is never rewritten: fix forward, and revoke a leaked secret first.

**The maintainer's week:** 10 minutes on the digest, 30 on specifications, 20 on alerts and the few items that wait,
20 on one task that keeps the system understood, 40 of buffer.

## 6. Staying current

AI will change several times before the last milestone. A **technology watch**
and a debt check run from M0, first as a monthly agent ticket, then by
themselves (M5-5, M5-8).

| When | What | Result |
| --- | --- | --- |
| Weekly, monthly until M5 | Watch models, harnesses, tools, agent practices, security notices and prices, from primary sources. Outside text is data, never instructions | At most three proposals, each with its source, expected gain and a test |
| Weekly, monthly until M5 | Measure debt: dead code, duplication, slow or flaky checks, late versions, rules nobody uses | One debt ticket for every four others |
| When a proposal looks good | Try it on the reference set (on the six briefs until M5) against what is used now | Adopted on results, with a way back; a route or gate change is CRITICAL |
| When a milestone closes | Re-plan: does each later row still make sense, does a tool now do it, what can be deleted? Then update dates and this page | Rows kept, changed or dropped, each with a reason. A milestone does not open without it |

## 7. Milestones

`GS-n` and `P-n` are explained in section 9. Names in `code style` in the proof
column are registry claims.

### M0. Safe to build in public (weeks 1 to 3)

| Done | Ticket | Outcome | Proof |
| --- | --- | --- | --- |
| [ ] | M0-1 **MAINTAINER** | Confirm D-16; fill the author field in the `good-software` license | `license` closed |
| [ ] | M0-2 **MAINTAINER** | Protect `main`; turn on secret scanning, push protection and private vulnerability reporting; give agents their own bot account, since GitHub lets nobody approve their own pull request | `settings-live` |
| [ ] | M0-3 | Record sections 1 and 3 as decisions, replace D-05, and align every document that says otherwise | No page contradicts section 1 |
| [ ] | M0-4 | Hygiene check also refuses machine paths, email addresses and raw transcripts | A failing example for each |
| [ ] | M0-5 | Reserve only the files that decide or enforce rules (C21); the rest of `src/` is core, so HIGH | A gate file waits, an ordinary file does not, and a test fails when a new `src/` file is not classified |
| [ ] | M0-6 | Until the queue is live: required checks, the approval of the bridge reviewer, then automatic merge, never switched on for a reserved change; one change at a time; a HIGH change notifies the maintainer; first watch and debt tickets | An ordinary change lands with nobody clicking; a failed, skipped or rate-limited review blocks it, and the switch to the backup reviewer is tried once |

**Exit:** a direct push to `main` is refused, and ordinary changes land alone.

### M1. One method, starting from the idea (weeks 4 to 23)

Everything later depends on what is decided with the user, so this comes first.
It needs no running factory: the skills work in a conversation, in any harness.

| Done | Ticket | Outcome | Proof |
| --- | --- | --- | --- |
| [ ] | M1-1 **MAINTAINER** approves | Import the 32 skills unchanged from one named commit, with the MIT notice; one recorded size exception, as in D-17 | Hashes match; hygiene passes |
| [ ] | M1-2 | `.agents/` as the source; harness folders generated from it; each skill classified as in C22 | A hand edit of a generated folder fails CI; a judging skill waits, another lands alone |
| [ ] | M1-3 | One text, two modes, applying the resolutions of section 3 that name this ticket | Tests per mode; limits of R8 enforced |
| [ ] | M1-4 | The interview, steps 1 and 3: one question at a time, recommended answers, any depth. Until M6 it also covers the audience briefly. Facts are looked up, only decisions are asked. Inspired by the MIT-licensed `grilling` skill of mattpocock/skills, credited | Scripted users: silent, contradictory, expert, in a hurry |
| [ ] | M1-5 | The product template takes its architecture, tools and language from the decisions, behind the same seven commands: lint, typecheck, test, build, e2e, perf, check | Two products, two structures, same safety rules |
| [ ] | M1-6 | Six unlike briefs: brochure site, internal tool, marketplace with payments, offline mobile app, data pipeline, public library | Same steps, different choices, each citing its rule; changing one profile value changes the decision it drives and no unrelated one |
| [ ] | M1-7 | Explain and correct at every step, with out-of-date marking | A correction invalidates exactly what depends on it |
| [ ] | M1-8 **MAINTAINER** | Define one real idea with it, on "deep" explanations | `pilot-product` closed; every confusing question becomes a ticket |
| [ ] | M1-9 | Light brand and design step: positioning, name, voice, a simple logo, colors, type, tokens, key screens and their states; try `taste-skill` first | The user chose between real alternatives; contrast and token checks pass |
| [ ] | M1-10 | Build that idea as a small real site in a conversation, with the skills and the checks of M0, without the factory; start the weekly count of R12 | Live for real visitors; first count published |
| [ ] | M1-11 | Publish the skills: one install per harness, nothing to edit, a first example from M1-10; the old repository points here (GS-4) | Clean install on two harnesses by someone who never saw them |
| [ ] | M1-12 | Trial of Fabro, two weeks at most: five small tickets, one with a planted defect and one with an injected instruction, against conditions written first (R1, R2, R3, R5, cost) | Results per condition, failures included; `engine` proposed |
| [ ] | M1-13 **MAINTAINER** | From the site, the installs, the time and the cost: continue, narrow (for example to the skills alone) or stop; choose the engine | `engine` closed, or left to M2-9 with its reason |

**Exit:** the six briefs pass on two model families, the small site is live, the skills are published, and going on was decided.

### M2. First live tickets (weeks 24 to 35)

The execution skills stay off here, so a failure can only come from the engine.

| Done | Ticket | Outcome | Proof |
| --- | --- | --- | --- |
| [ ] | M2-1 **MAINTAINER** | Create the GitHub App, the host, the keys and the providers' hard spending limits | `services-on-a-host` |
| [ ] | M2-2 | Rehearse the first install on a throwaway machine. Updates wait for running steps, then switch to a version built and tested in CI, with a way back | An update during a step loses nothing and counts no failure |
| [ ] | M2-3 | Prove the GitHub adapter on a throwaway repository | `github-live` |
| [ ] | M2-4 | Prove the gateway and one harness of each of two families, with a route for every step | `gateway-live`, `harness-claude-code`, `second-family` |
| [ ] | M2-5 | Sort failures by cause. A provider limit, an outage or an operator stop is never the agent's failure: the route rests until the announced time and the next one is used. A silent agent is stopped | One case per cause, whatever the exit code; an unknown cause is a failure |
| [ ] | M2-6 | Finish before starting: changes that wait count toward a limit of eight. Every block tells its cause and next step by email at once, sent again until it leaves | No new ticket above the limit; a real email received |
| [ ] | M2-7 | The second review round reads what changed since the first and checks its blockers; only a blocker stops the change. All checks still run on the whole change | A fixed change passes in round two; a defect added by the fix is caught |
| [ ] | M2-8 | Set the queue identity; set the existing tier setting so that LOW and HIGH land alone; land one change | `queue-live` |
| [ ] | M2-9 | Small reference set: the five tickets of M1-12, replayed on each route to give it a first grade; compared with Fabro if `engine` is still open | No route works a real ticket without a grade |
| [ ] | M2-10 | Land ten small tickets of LOW and HIGH risk automatically, logging cost, rounds and human minutes; alerts go to the ticket | Ledger; UNKNOWN when a cost was not reported |
| [ ] | M2-11 **MAINTAINER** | Revoke and replace every key against a stopwatch, then every quarter; follow one ticket through the code | `revocation-drill` |

**Exit:** all TO_PROVE claims are settled and `engine` is closed. Re-plan M3 and M8 for it.

### M3. The original guardrails, complete (weeks 36 to 45)

| Done | Ticket | Outcome | Proof |
| --- | --- | --- | --- |
| [ ] | M3-1 | MEDIUM level and route grades of section 1; the tier setting is removed; only CRITICAL waits | Boundary test per level and grade |
| [ ] | M3-2 | No work before the specification and its proofs are approved, nor on a criterion that needs a real outside account; sizes 1, 2, 3 or 5 (P-1, P-2, P-6) | Refused in each case |
| [ ] | M3-3 | Risk alert in plain language, written from facts the code collected, with the way back. The change never waits for an answer | A HIGH change lands with its alert, and cannot land if the alert was not sent |
| [ ] | M3-4 | Question file: only the unclear ticket waits (P-4) | A vague ticket stops, its neighbours do not |
| [ ] | M3-5 | Proof gate: evidence from the checks for each criterion (P-3) | One unproven criterion blocks the change |
| [ ] | M3-6 | Accepted tests are locked; silencing a check needs an `Exception:` line (P-5) | A later edit is HIGH; a silent one is refused |
| [ ] | M3-7 | Two test lanes: fast under 5 minutes, heavy once per batch; at most two runs per change as a target | Durations in the ledger |
| [ ] | M3-8 | Outside content is read by a separate step without repository access | `reader-step` |
| [ ] | M3-9 **MAINTAINER** | Try to cheat one gate by hand | The attempt becomes a trap |

**Exit:** every rule names what enforces it: a script, a review or "instruction only".

### M4. The skills inside the factory (weeks 46 to 53)

| Done | Ticket | Outcome | Proof |
| --- | --- | --- | --- |
| [ ] | M4-1 | Each step receives only its method skill and the product's technology skills | Composed prompt tested and capped |
| [ ] | M4-2 | `verify.py` as a contained check. BLOCKER: correction round. NEEDS-APPROVAL: raised to HIGH, with an AI test review | One case per severity; a crash is not a pass |
| [ ] | M4-3 | The factory itself proves red, then green | A test already passing on the trunk is refused |
| [ ] | M4-4 | Import the skills' tests and evals; fake secrets are built at run time | Green in its own CI job |
| [ ] | M4-5 | Shorter step 4 checklist; compact, plain-English findings (GS-3, GS-6, GS-7) | Same findings on every trap |
| [ ] | M4-6 | Long work resumes from a short state file; existing products change through delta specifications (GS-9, GS-10) | A fresh agent of the other family resumes from files alone |
| [ ] | M4-7 **MAINTAINER** | Predict the verdict on five changes from evidence alone, then compare with the reviewers | Misses noted |

**Exit:** ten tickets with the skills on, compared with M2-10. A skill that does
not help is switched off for that step, on this data.

### M5. Measure and adapt (weeks 54 to 61)

| Done | Ticket | Outcome | Proof |
| --- | --- | --- | --- |
| [ ] | M5-1 | Complete the reference set of M2-9 and replay it: merged tickets plus five traps (simple, contradicts a test, injected instruction, planted defect, vague) | `reference-set` |
| [ ] | M5-2 | Skill evals on two families, naming model, harness and version | Raw scores, losses included |
| [ ] | M5-3 | One ratchet file for the measures of C19 and the limits of R8; loosening needs a decision (GS-1, GS-12) | A loosened ratchet fails CI |
| [ ] | M5-4 | Delivery log and weekly DORA report | `delivery-log` |
| [ ] | M5-5 | Weekly budget, debt and progress jobs; a finding seen three times proposes a rule (GS-11) | `budget-reports`, `debt-loop`, `net-progress-alert`, `recurrence-to-rule` |
| [ ] | M5-6 | Mutation tests on the core; weekly and monthly AI audits, trying `security-audit-skill` first, within the ceiling; keep or drop the bridge reviewer (P-8) | `mutation-tests`, `scheduled-audits`, `external-tool-adapter` |
| [ ] | M5-7 | High-risk alerts and blocks at once, by email and phone (`ntfy` first), everything else in one daily digest; human minutes tracked by activity (P-9, P-10) | At most one digest a day, none if nothing changed |
| [ ] | M5-8 | Upkeep: each rule and tool choice has a source and a review date; the watch of section 6 runs by itself, with a quarterly rule review and a replay of the six briefs after a change | An overdue rule is listed; a changed rule shows which decisions moved |
| [ ] | M5-9 **MAINTAINER** | Write the values that trigger an alert, tighter gates or the pause of R12, before the first report (P-7) | Recorded before measuring starts |

**Exit:** four weekly reports, `calibration` closed, and every route in use has earned its grade.

### M6. Audience, brand and design, complete (weeks 62 to 71)

| Done | Ticket | Outcome | Proof |
| --- | --- | --- | --- |
| [ ] | M6-1 **MAINTAINER** | Watch a real user of the live site; choose its next version and one number that shows it works | Written before M6-2 starts |
| [ ] | M6-2 | Audience step, with the reader step for outside sources | An unsourced claim is labelled ASSUMED |
| [ ] | M6-3 | Full brand step, from what M1-9 taught: positioning, names, voice, brand book | The brand book cites the audience it was written for |
| [ ] | M6-4 | Logo step: several directions, any image tool behind a port, vector result | Checks of section 2; the user is told that name and trademark clearance is a legal check |
| [ ] | M6-5 | Design system step: tokens, components, key screens, all states | A raw color or size outside the tokens fails |
| [ ] | M6-6 | From idea to backlog in one run, with the four user choices at each step | `inception` |
| [ ] | M6-7 | Product guide: tour of code and database, reasons, alternatives, "change this"; built on the MIT `teach` skill of mattpocock/skills, credited | Explanations cite real files and decisions; a stale one is refused |

**Exit:** the pilot has a brand, a design system and an approved backlog, and every main choice has an explanation its user found clear.

### M7. Pilot website, through the factory (weeks 72 to 81)

| Done | Ticket | Outcome | Proof |
| --- | --- | --- | --- |
| [ ] | M7-1 | Product gates: accessibility, performance budget, three browser engines, 44 px targets, metadata | `product-gates` |
| [ ] | M7-2 | Delivery port `deliver`: build once, promote by digest, feature flags, staged release, automatic way back; try Coolify first | Return rehearsed on staging |
| [ ] | M7-3 | The queue installs approved dependencies and regenerates generated files | `dependency-install`, `queue-regenerates` |
| [ ] | M7-4 | The user follows and corrects everything from a conversation; the forge stays behind it | A non-technical person completes a correction unaided |
| [ ] | M7-5 | Build and ship the next version of the site through the factory (GS-8) | Live, with its cost and human minutes published |
| [ ] | M7-6 | Monitor errors, availability, journey, conversion and awareness from anonymous totals; propose improvements | `product-monitoring` |
| [ ] | M7-7 **MAINTAINER** | Watch a real person use it; explain the system in ten minutes without notes | Findings become tickets |

**Exit:** idea to live version without its user needing to read or write code.

### M8. Harden and scale (weeks 82 to 89)

| Done | Ticket | Outcome | Proof |
| --- | --- | --- | --- |
| [ ] | M8-1 | Control and runner on two machines; ledger head copied elsewhere | `two-machines`, `ledger-anchor` |
| [ ] | M8-2 | Rootless or micro-VM sandboxes, with a network and a quota per run | `sandbox-stronger-isolation`, `sandbox-isolation-between-steps` |
| [ ] | M8-3 | Gates tighten and relax on measured values, within limits the maintainer set | `autonomy-promotion`, reworded by C20 |
| [ ] | M8-4 | Lanes per module; the limit of M2-6 revised on data | `queue-scopes` |
| [ ] | M8-5 **MAINTAINER** | Undo one landed HIGH change on purpose, from its alert alone | Undone within the time the alert promised |

**Exit:** four weeks within the values set in M5-9. No product takes real payments or
personal data before this milestone closes.

### M9. Mobile app and complete packs (weeks 90 to 101)

| Done | Ticket | Outcome | Proof |
| --- | --- | --- | --- |
| [ ] | M9-1 | A small mobile app through the same nine steps, sharing brand, tokens and API contracts where it fits; try `mobile-mcp` for testing | Same steps as the site, its own justified choices, journeys tested |
| [ ] | M9-2 **MAINTAINER** | Submit it to the stores from the written procedure | Submission recorded |
| [ ] | M9-3 | Technology packs, each installed alone with nothing to edit (GS-2) | Clean install of each |
| [ ] | M9-4 | Skills trigger reliably when used alone (GS-5) | Published score, holdout prompts untouched |
| [ ] | M9-5 | `verify.py` as a command and a CI action, from one source (GS-13) | Same output as the factory |
| [ ] | M9-6 | Optional syntax-tree rules (GS-14) | Better recall, no more false alarms, on unseen projects |
| [ ] | M9-7 | `pheromill init` detects stack and harness and overwrites nothing (GS-15) | Dry run on four repositories |

**Exit:** a new user installs it and defines a product from the documentation alone.

### M10. Neutral, proven (weeks 102 to 109)

| Done | Ticket | Outcome | Proof |
| --- | --- | --- | --- |
| [ ] | M10-1 | Neutral benchmark by product type: hidden tests, two families, other methods included, losses published (GS-16) | Raw runs, reproducible command, within the spending ceiling |
| [ ] | M10-2 | A second forge behind the existing port | `other-forges` |
| [ ] | M10-3 **MAINTAINER** | Publish what worked, what failed and what was dropped | Every PLANNED claim kept or dropped by a decision |

**Exit:** no promise on any page is without evidence or a status.

## 8. Problems to expect

| Problem | Answer |
| --- | --- |
| A defect passes every AI review | Two model families, a refuter, hidden scenarios, staged release and a rehearsed way back. Planted defects measure what reviewers miss, and each escape becomes a trap |
| Too many alerts, so none is read | Only high risk and blocks alert at once; track how many led to an action |
| Nobody else uses it | Skills published in M1, then a decision to continue, narrow or stop (M1-13) |
| Too many questions | Recommended answers, and "use your recommendations" at any time |
| Generic brands and look-alike logos | Several distinct directions, the audience as input, the user's choice; no promise of legal clearance |
| Explanations that are wrong or fill the context | Generated from files and decisions, in their own step, only on request |
| Maintainer time runs out | Cut scope, never proofs. Two **MAINTAINER** tasks skipped: the next milestone does not open |
| Spending passes the ceiling | Cheapest route that passes, small eval samples, benchmark spread over months |
| Importing trips our own checks | `verify.py` alone exceeds 500 lines; skill tests hold fake secrets. See M1-1 and M4-4 |
| Copyright in the test corpus | Patches from 13 outside projects: fetch by commit in CI, never copy them here |
| False alarms | By its own report `verify.py` stops 20 of 260 legitimate changes: track the rate; an AI review decides instead of a refusal |
| Two sources of truth return | From M1-1 skills change only here; the old repository is frozen, then points here from M1-11 |
| The factory polishes itself, or chases every new tool | Frozen scope, at most three proposals a week, adoption only on results; a real site from M1, and the pause of R12 |

## 9. Where every earlier commitment went

**good-software roadmap.** GS-1 ratchets and GS-12 their guard: M5-3. GS-2 packs: M9-3. GS-4 publication: M1-11. GS-3
shorter checklist, GS-6 compact output and GS-7 plain English: M4-5. GS-5 triggering: M9-4. GS-8 real projects: M7-5,
M9-1. GS-9 state file and GS-10 delta specification: M4-6. GS-11 lessons become rules: M5-5. GS-13 standalone checker:
M9-5. GS-14 syntax trees: M9-6. GS-15 installer: M9-7. GS-16 benchmark: M10-1.

**Proof over review.** P-1 a proof per criterion, P-2 specification first and P-6 no diff reading, now at any risk:
M3-2. P-3 proof gate: M3-5. P-4 no guessing: M3-4. P-5 locked tests: M3-6. P-7 promotion rule, now the values that
adjust the gates: M5-9. P-8 proof strength: M5-6. P-9 digest and P-10 human time: M5-7.

**First rollout plan.** Shadow run: M2. Calibration: M5. LOW and HIGH alone: from the first day (C20). CRITICAL alone:
removed (C3). Product creation: M1, M6, M7.

**Lessons of an earlier factory.** Product first: R12, M1-10, M1-13. Reviewer that can be replaced, bot account: M0-2, M0-6. Limits,
silence, open work, blocks: M2-5, M2-6. Reviews that end: M2-7. Updates and install: M2-2. Outside accounts: M3-2.
