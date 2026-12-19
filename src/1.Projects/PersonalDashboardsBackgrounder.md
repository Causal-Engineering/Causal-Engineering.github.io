# Personal Dashboards — Backgrounder

*Sparse on purpose. One page of trustworthy numbers for a man's radar screen: Spiritual, Health, Professional, Friendships, Ventures, Home, Money, Attention. KPIs, defects, operational efficiency, bad habits traded for good.*

*Engineering specification for the herdr + pi.dev implementation: [Personal Dashboard — Engineering Specification](./PersonalDashboardEngineeringSpec.md).*

## Step 0 — the precondition

| # | Test | If fail |
|---|---|---|
| 0 | Do I love God above all else? | STOP. The dashboard serves the man; the man does not serve the dashboard. |

A dashboard is a servant, never a master. When the numbers and the person conflict, the person wins. Metrics are for stewardship, not for self-worship. See [I don't need ME!](../Manifesto.md) and [TRIZ Strategy](./TRIZ%20Strategy.md).

## What a personal dashboard is

One page. Five to nine numbers. Each number has a definition, a source, a cadence, a threshold, and an action. It is not a life score, not a feed, not a gadget dashboard, not a productivity aesthetic.

| Rule | Test |
|---|---|
| Purpose-relative classes (Jevons) | Does this metric class enable an assertion I can act on? |
| Lead before lag | Does the number predict or only report? |
| One home per fact | Is there exactly one place this number is written? |
| Honest numbers | Would I write the embarrassing value on the wall? |
| Every number has an action | What do I do when it turns red? |
| Cost less than it returns | Does tracking this cost more than the problem it prevents? |

## The radar screen — domains and starter measures

| Domain | KPI (lag) | Lead measure | Defects counted | Cadence | Source |
|---|---|---|---|---|---|
| Spiritual | Holy Hour kept (days/7); Scripture read | First block started on time; phone away | Missed Holy Hour; busyness substitute | Daily / weekly | Journal, wall chart |
| Health / Body | Training sessions/week; sleep hours; weight/strength | Drills between blocks; beef-centered meals at home; bedtime cutoff | Missed training; late screen; skipped meal; injury niggle | Daily / weekly | Training log, health log, wall chart |
| Professional / Craft | Visible artifacts shipped/week; focused blocks | Blocks started on time; one active project | Reorg instead of ship; unshipped WIP; meetings accepted | Weekly | Repo, journal, calendar |
| Friendships | Meaningful contacts/week; promises kept | Reach-outs scheduled | Isolation streak; unanswered messages; cancelled visit | Weekly | Messages, calendar |
| Ventures / Portfolio | Artifacts shipped; active ventures ≤3; $/mo | Prospecting/outreach actions; closed-loop count | New loop opened before old closed; stale repo; inventory idle | Weekly / monthly | Repo, ledger, receipts |
| Home / Homestead | Repairs/garden tasks done; food stored; utility spend | Weekly 15-minute inspect/clean block | Deferred repair; waste; outage gap | Weekly / monthly | Maintenance log, receipts |
| Money / Stewardship | Spend vs budget; giving | Weekly ledger reconcile | Unlogged spend; subscription leak; impulse buy | Weekly | Bank, receipts |
| Attention / Time | Blocks completed/planned; open loops | Shutdown done; first block protected | Broken blocks; doomscroll/feed; unprocessed inbox > threshold | Daily / weekly | Calendar, journal, inbox count |
| Learning / PKM | Notes expressed/shipped; time-to-find <30s | Capture doors working; weekly review done | Collector's fallacy; duplicates; unread pile | Weekly / monthly | Vault, wall chart |

Rule: no more than 2–3 numbers per domain. Start with five domains; add the rest only after 30 days.

## KPI, defect, efficiency — definitions

| Type | Definition | Personal examples | Rule |
|---|---|---|---|
| KPI (lag) | Outcome you actually want | Artifacts shipped; sessions trained; days sober/Holy Hour kept | Few; slow; not daily emotional score |
| Lead measure | Action that predicts the KPI | Blocks started on time; reach-outs; ledger reconciled | Track daily/weekly; this is what you change |
| Defect | Countable failure event with a witness | Missed block; dropped promise; unlogged spend; late screen | Every defect has a code, a witness, a count |
| Operational efficiency | Output per input | Artifacts per 40 blocks; sessions per week; minutes to find a note; cycle time per project; $/day; defects per week | Always state numerator and denominator |

Efficiency formulas (pick only what you will act on):

| Measure | Formula | Target / trigger |
|---|---|---|
| Output rate | Artifacts shipped ÷ focused blocks | Trend up; red if 0 for 2 weeks |
| Findability | Seconds to retrieve a known item | < 30 seconds |
| Cycle time | Days from project start to shipped | Red if > planned; oldest card first |
| WIP | Active projects in progress | ≤ 3; red at 4 |
| Defect rate | Defects per week by code | Trend; high-S fixed regardless of count |
| Stewardship rate | Spend per day outside property tax | ~$10/day; red at 2× for two weeks |
| Recovery | Bedtime / wake / sleep hours | Red below floor two nights running |
| Review fidelity | Reviews done ÷ scheduled | Shortened never skipped |

## Defect taxonomy — FMEA-lite for one person

| Code | Failure mode | Symptom | S | O | D | Default threshold | Countermeasure / guard |
|---|---|---|---|---|---|---|---|
| D1 | Missed first block / Holy Hour | Day starts in reaction | 8 | 1–10 | 1–10 | ≤4/7 | Phone out of room; first block protected |
| D2 | Missed training / conditioning | Body drift, stiffness | 6 | 1–10 | 1–10 | <4 sessions | Stack 4-min drill on each focus block |
| D3 | Feed / short-form / news | Minutes gone; mood sour | 7 | 1–10 | 1–10 | Any night use | Device mode, no phone in bedroom, physical friction |
| D4 | Open loops pile up | Inbox/mind clutter | 6 | 1–10 | 1–10 | >5 open loops | Capture door + daily sweep |
| D5 | Reorg instead of ship | Structural changes, no output | 7 | 1–10 | 1–10 | 0 artifacts/week | Freeze structure until one thing ships |
| D6 | New loop before close | Active ventures >3 | 7 | 1–10 | 1–10 | 4 active | Kill one before opening one |
| D7 | Promise/contact decay | Silent weeks, missed reply | 6 | 1–10 | 1–10 | 2 weeks no contact | Waiting-for log; weekly reach-out |
| D8 | Spend leak / subscription | Unlogged spend, idle tool | 5 | 1–10 | 1–10 | Any unlogged | Weekly reconcile; cancel unused |
| D9 | Deferred home repair / outage gap | Small problem grows | 6 | 1–10 | 1–10 | >30 days open | Weekly 15-min inspect block |
| D10 | Late sleep / no recovery | Tired, sloppy, short fuse | 7 | 1–10 | 1–10 | 2 nights below floor | Shutdown checklist; stack on evening cue |

Score S/O/D 1–10 from evidence; RPN = S × O × D; anything S ≥ 7 is fixed regardless of RPN; re-score after the fix. A fix that does not lower the defect count is a bandaid. Tie to [FMEA — Full Treatment](./TRIZFMEA.md).

## Bad habits traded for good — habit stacking table

| Old habit (cue → routine → reward) | New habit | Stack on (anchor) | Minimum viable version | Track |
|---|---|---|---|---|
| Alarm → phone/feed → stimulation | Phone stays out; pray and read Scripture | Alarm off, before leaving bedroom | 2 minutes of prayer + one verse | D1; first block on time |
| Arrive at desk → open tabs/loops | 5-minute mind sweep, then one block | First coffee / sitting down | 5 lines on paper | D4; blocks completed |
| After 25-min focus → drift | 4-minute Tabata or martial drill | End of each focus block | 60 seconds movement | D2; drills/week |
| Late evening → screen/scroll | Evening shutdown: phone out, paper book | After last meal / dish done | 10-minute shutdown list | D3, D10; bedtime |
| New idea → open new venture loop | Write it in the 12-problems parking lot | Moment the idea appears | One line, no action | D6; active ventures ≤3 |
| 3 pm dip → snack/impulse buy | Water or prepped beef/protein; wait 10 min | After lunch / energy dip | 1 glass water + 10-min timer | D8; unlogged spend |
| Weekly isolation → no contact | Send one message; schedule one visit | End of weekly review | One message | D7; contacts/week |
| Open vault/repo → reorganize | Ship one artifact or 30-min build block | Opening the repo/PKM | One dated artifact/week | D5; artifacts/week |
| Bored → feed/news scroll | Read one saved paper 10 minutes | After a meal or phone pickup | 1 page | D3; screen defects |
| Saturday → skip review | Shortened weekly review, never skipped | First Saturday block | 5-minute version | Review fidelity; cycle time |

Habit rules:

1. **Implementation intention.** Write it as *When X happens, I do Y.* No vague resolutions.
2. **Stack on an existing anchor.** The anchor is something that already happens without fail — alarm, coffee, meal, end of block, Saturday.
3. **Minimum viable version first.** The 2-minute version survives a bad week; the heroic version does not.
4. **Environment beats willpower.** Move the biscuits out of the house; delete the bookmark; phone out of the room. Add friction, not a vow.
5. **Never miss twice.** A miss is data (defect code, trigger), not a moral collapse. Next rep restarts immediately.
6. **One or two trades at a time.** Three new habits at once is a new loop tax; trade one, hold it 30–60 days, then add.
7. **Do not turn a preference into a prohibition.** Make the bad option slower and louder, not impossible — unless it is a real wall.

## Dashboard layout — one page

| Panel | Numbers | Review cadence | Threshold → action |
|---|---|---|---|
| Daily strip | Holy Hour y/n; first block start; drill; capture count; bedtime | 5 min at close | Red → tiny restart next morning, no lecture |
| Weekly review | Blocks done/planned; artifacts shipped; defects by code; promises kept; contacts; spend vs budget; open loops | ≤90 min, never skipped | Red → one dated change, put on calendar |
| Monthly | Venture frontier; training trend; cycle time; defect Pareto; review misses; ledger | 30 min | Retire any metric that changed no action in 4 weeks |
| Quarterly | Habit trades won/lost; 40-principle / matrix refresh; dashboard refactor | Half day | Keep four things; date the new version |

Keep it on paper or plain text. One page. Same number every week inside a block. Pencil.

## Where the data comes from — evidence spine

| Source | Feeds | Rule | Check |
|---|---|---|---|
| Journal | Spiritual, attention, qualitative dates | One line daily; date it | Cold read weekly |
| Calendar / time blocks | Planned vs actual | Scheduled vs done diff | Weekly |
| Wall chart | One number per week per domain | Honest numbers only | Visible, in pencil |
| Receipts / bank | Money, materials, cost | Weekly reconcile | Second hand check |
| Training / health log | Body, sleep, injury | Mark missing; never impute silently | Weekly trend |
| Repo / git / journal | Artifacts shipped | Dated commits / entries | Monthly audit |
| Defect ledger | Defect counts, S/O/D, kill condition | One home per defect | Re-score after fix |
| Messages / contacts | Promises, friendships | Log waiting-for | Weekly reach-out |

Evidence rules borrowed from the [RSI Architecture Roadmap](./TRIZ%20RSI%20Architecture%20Roadmap.md): raw immutable record; provenance IDs; separation of observation from inference; one home per fact; cold verification; missing data marked, not treated as zero. If it is not logged, it is not a witness.

## Cadence, thresholds and actions

| Cadence | Time | What | Stop condition |
|---|---|---|---|
| Daily close | 5 min | Capture, daily strip, next block | All five written, even zeros |
| Weekly review | ≤90 min | Defect Pareto, re-score, one dated change | Over 90 min = re-planning, cut short |
| Monthly | 30 min | Domain KPIs, habit trade review, retire dead metrics | Only actions, no essay |
| Quarterly | Half day | Refactor dashboard, refresh 40 principles/matrix, keep four | Date the new page |

Trigger table:

| Trigger | Action |
|---|---|
| Holy Hour ≤4/7 | Restart next morning with 2-minute version; no guilt |
| Blocks <80% planned | Cut scope; kill a project before adding |
| Any S ≥ 7 defect | Fix regardless of count; cold check after |
| 4+ active ventures/projects | Kill one in front of a witness |
| Open loops > threshold | Triage (must/should/release), not item-by-item processing |
| Review missed 2 weeks | Run re-entry protocol; shortened review today |
| Unlogged spend | Reconcile this week; cancel unused subscription |
| No defect action changed in 4 weeks | Retire that metric |

## Failure modes of a personal dashboard

| Failure mode | Symptom | Guardrail |
|---|---|---|
| Collector's fallacy | Dashboard grows, nothing changes | One action per number; retire dead metrics |
| Vanity metric | Score rises, life does not | Lead measures + cold verifier |
| Over-measurement | Tracking costs more than it returns | Max 2–3 numbers per domain; 5-min daily cap |
| Goodhart / gaming | Number optimized by fudging | Honest numbers; definition fixed; second hand |
| Moralizing | Shame produces hiding | Numbers are facts, not verdicts; never miss twice |
| Missing data treated as zero | Fake trend | Mark missing; state denominator |
| Definition drift | Same metric means different things | One home per fact; typed definition |
| The metric becomes master | The man serves the dashboard | Step 0. Person wins. |

## 90-day pilot — dated agenda

| Week | Drill / build | Done when |
|---|---|---|
| 1 | Pick five domains; pick ≤2 measures each; baseline week | Page written, all starting numbers recorded |
| 2 | Build one-page paper dashboard + defect ledger | Sheet on wall; defect codes defined |
| 3 | Daily strip only | 7 consecutive days logged |
| 4 | First weekly review | ≤90 min; one dated change |
| 5 | Trade habit #1 using stacking table | When/Then written; anchor named; tracked |
| 6 | Weekly review; first FMEA re-score | Defect Pareto written; one fix logged |
| 7 | Trade habit #2 | Minimum viable version survives a bad day |
| 8 | Monthly review | One dead metric retired |
| 9 | Cold review by another person or verifier | Check run without builder's explanation |
| 10 | Shortened review under load | Capacity version completed in 5 min |
| 11 | Quarterly refactor | Keep four; date next page |
| 12 | Decide: keep, cut, or replace dashboard | One page for next quarter written |

## Agentic dashboard — 2027+ tie

| Role | Job | Out | Gate |
|---|---|---|---|
| Collector | Pull journal, calendar, receipts, logs | Witnessed numbers | Missing marked, no invention |
| Builder | Update the one-page dashboard | Numbers + trend | One home per fact |
| Falsifier | Try to kill each number | Definition/source check | What would disprove it? |
| Scribe | Weekly ledger | One line + defect counts | Dated |
| Human | Step 0, action, habit trade | Decision | Never delegates Step 0 |
| Cold verifier | Check the numbers blind | Pass/fail | Not the builder |

This is the first application of the [evidence spine and guardrails](./TRIZ%20RSI%20Architecture%20Roadmap.md): personal metrics are the smallest live test of skills, guardrails, and sealed held-out verification before those patterns are built into forked weights.

## Grounding — established methods and current preprints

Established: ASQ CQE Body of Knowledge (risk assessment, FMEA, control charts, MSA), AIAG-VDA FMEA Handbook, Deming/PDCA, GTD, BASB/PARA, Jevons on classification, and the [TRIZ papers](./TRIZ%20Strategy.md).

### Annotated preprints

- **Jevons (1874/1880), [The Principles of Science](https://www.gutenberg.org/files/74864/74864-h.htm)** — Classification is arrangement by resemblances for the purpose in hand. A good classification is not an alphabetical list; it enables the greatest number of general assertions and leads most directly to knowledge. Every dashboard class must pass that test. Also [Elementary Lessons in Logic, Lesson XXXII](http://troyspier.com/assets/files/bibliographies/teaching/jevons_lessons.pdf): appropriateness to purpose is the first requisite.
- **Yi et al. (2026-12-14), [arXiv:2612.21573](https://arxiv.org/abs/2612.21573)** — HabitSim models user consumption as an economic habit stock: past consumption accumulates and shapes current utility, with a concave intra-session reward plus a session-level habit bonus. It recovers cross-session persistence from noisy click/completion logs. The personal lesson: habits are stock, not events — measure the stock and the cue, not only the daily outcome.
- **Kapila (2026-11-20), [arXiv:2611.27795](https://arxiv.org/abs/2611.27795)** — Four-Step Action Loop with Feedback: Sense, Process (perception as inference), Choose (habitual reaction or goal-directed response after a pause), Execute; feedback acts through all four steps via plasticity, habit formation and allostatic load. It places grounding, the pause, reduced stimulus and choice on the loop and derives seven testable propositions. Useful as the mechanism map behind a habit-stack and a defect trigger.
- **Fang et al. (2026-11-02), [arXiv:2611.02983](https://arxiv.org/abs/2611.02983)** — Five-week field study (54 participants, 4,945 main meals) of smartphone supports for pre-meal photo capture targeting prompts/cues, focus on past success, and social support. 63.9% of meals were confirmed captures; adherence held across support, withdrawal and reinstatement, while perceived automaticity improved mainly during initial support. Participants combined spontaneous remembering with deliberate strategies and carried the practice on accumulated records, familiar tools, and chosen relationships. Habit support is a configurable arrangement, not a single feature.
- **Weber & Taneja (2026-09-21), [arXiv:2609.25299](https://arxiv.org/abs/2609.25299)** — On repeated work agents returned disagreeing answers 38–74% of the time and spent 95.3–97.2% of tokens re-deriving plans they already knew. Skill habit formation mines execution history for deterministic candidate skills with declared input regions and four ascending-cost gates; the habit-formed variant reproduced all 456 dispatches, was non-inferior to replaced arms, and used 14–56% fewer tokens, net positive after 7–53 reuses. The guard admitted work it should have deferred on 2.6% of natural paraphrases and 26% near its boundary; a bad habit repeats as reliably as a good one. Direct warning for personal habit stacking — verify the habit before automating it.
- **Sahdra et al. (2026-10-30), [arXiv:2610.41226](https://arxiv.org/abs/2610.41226)** — Evaluates six imputation methods across four missingness mechanisms (10–80%) on seven long-term self-tracking athlete datasets from 231 individuals. No single method dominates: PAIN wins point-wise accuracy while deep methods preserve multivariate and temporal structure under higher missingness. Practical consequence: decide the analytical goal and missingness mechanism before filling a gap, and never silently treat missing as zero.
- **Srinivasan et al. (2026-11-15), [arXiv:2611.19843](https://arxiv.org/abs/2611.19843)** — Sangyadhi audits a decade of HCI digital-health literature on self-tracking, family informatics and clinical AI with four lenses: contextual grounding, distributed responsibility, trust-mediated sharing, collaborative actionability. It surfaces structural omissions in how authority, trust and AI escalation are conceptualized. A reminder that a personal dashboard is a sociotechnical instrument with authority and trust baked in.
- **Zhang et al. (2026-11-30), [arXiv:2611.40844](https://arxiv.org/abs/2611.40844)** — JARVIS-Bench is built from real users' 28–44 days of multimodal self-tracking logs, structured personas and a 100-question implicit-preference survey across eight domains. Across 54 LLMs and 11 model families, memory and model scaling improve personalization, yet frontier models remain far from robust personal intelligence. Evidence that the personal data layer is the hard part, not the model.
- **Park et al. (2026-12-11), [arXiv:2612.19310](https://arxiv.org/abs/2612.19310)** — A metric-centered knowledge graph lands every question on one typed Metric node with one-hop guardrails, dimensions and slice; deterministic arithmetic walks the full derivation cone and governance fires before an answer. Over 1,999 runs across three models it answered 82–90% within 0.5% tolerance vs 67–75% for a prose-skill baseline, with 1–2 tool calls instead of 11–15 and 98–100% of runs without a human turn. Because each fact has one home, a semantic change is a single-site edit versus a median of 16 and up to 96 edit sites in prose, avoiding up to 95 latent contradictions. The architecture for "one home per fact" on a personal dashboard.
- **Pham et al. (2026-12-14), [arXiv:2612.21360](https://arxiv.org/abs/2612.21360)** — PostScore scores incident postmortems on 13 anchored dimensions under Facts, Analysis, Clarity and Transfer, stable across three LLM judge families (r ≥ 0.85) and good agreement on 7/13 dimensions. Within a team, a one-step higher quality composite at quarter q is associated with 34% lower incident rate at quarter q+1, while completion-field proxies return null. Score the weekly defect review for analysis quality, not for whether it was filled in.
- **Kovacevic (2026-06-16), [arXiv:2606.17767](https://arxiv.org/abs/2606.17767)** — Talking to Your Data compares a traditional personal health dashboard with a dual-agent (Observer/Presenter) embodied conversational reflection in a simulated-self study (N=5). Participants rated dashboard exploration as requiring significantly more mental concentration (median 5.0 vs 2.0) while the agent produced more specific action plans (specificity 2.0 vs 1.25). One participant warned the agent could induce passive thought and erode the user's own signal-reading. A dashboard should provoke action, not offload thinking.
- **My Heart Counts investigators (2026-03-02), [medRxiv 10.64898/2026.03.02.26347447](https://www.medrxiv.org/content/10.64898/2026.03.02.26347447v1.full)** — The My Heart Counts "Heart Health" dashboard integrates nine variables (weekly exercise minutes, average sleep over two weeks, diet, mental well-being, blood pressure, LDL cholesterol, fasting glucose, BMI, nicotine exposure) into a single risk view with passive sensor and EHR inputs, targeting N=15,000 and an LLM-coaching crossover trial. A working example of a multi-domain personal health dashboard with explicit variables. Also a warning: a single composite score hides which input moved.
- **Kayongo (2026-04-17), [Quality-Aware Calendar Dashboard](https://hdl.handle.net/11572/482750)** — Thesis developing a calendar-based personal dashboard that aligns planned activities, sensor behavior and self-reports in one temporal view while exposing missing entries, delayed responses and sensor gaps as data-quality indicators. Controlled study (N=130) showed quality-aware visualization improved behavioral reflection, and a six-week field deployment (N=73) detected gaps within 24 hours with reminders improving response rates. The planned-vs-actual calendar view is the core personal dashboard mechanism.
- **Albagli et al. (2026-12-10), [arXiv:2612.17197](https://arxiv.org/abs/2612.17197)** — Membrane Intelligence's Heart QC admits, defers, rejects, abstains from or quarantines candidate knowledge before active memory through six stages: precision validation, contradiction detection, entropy gating, interference analysis, governance scoring and spectral guard, with explicit provenance. Reported hallucination drops from 24% to 0% at sub-millisecond latency in the governance condition. A rule for what enters the weekly ledger at all.
- **Weng et al. (2026-12-17), [arXiv:2612.27806](https://arxiv.org/abs/2612.27806)** — Loghub-3.0 links telemetry to real defects across 40 vulnerabilities and 410 runs; conventional telemetry recorded syntax and resource impact but omitted decision-plane events, and 30 of 40 CVEs lacked a check to log. Twelve unmodified RCA methods showed zero lift. If the data needed for the defect is not logged, no dashboard can recover it.

## Bottom line

Measure five domains, two numbers each, one page, one witness per number, one action per threshold. Trade bad habits one at a time by stacking the minimum viable replacement onto an anchor that already happens. Fix high-severity defects regardless of the count. Review weekly, never skip, shorten if needed. Keep the dashboard under the man, and the man under God.

**"I don't need ME ... I NEED God!"**
