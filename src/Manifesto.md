# CAUSAL.ENGINEERING

**An open way to find root causes.** Take a hard problem, break it into a graph of small claims, print
the assumptions, write down in advance what result would kill each claim, and let anyone rerun the
work. Judged by checks, not by reputations. Owned by nobody; forkable by anybody.

- **Start here:** the [Operational Manifesto](#the-operational-manifesto) — what it is, how the loop
  runs, the first moves.
- **Hunting strategies:** [the five visions](#the-five-visions) — five ways to buy surprise per dollar.
- **Do it:** the [52-week curriculum](Journal.md) in applied curiosity — the practice, week by week.
- **The code and the ledger:** [the repository](https://github.com/causal-engineering/causal-engineering.github.io). Fork it and pick a node.

---

## The Five Visions

*Causal Engineering has one objective: maximize the discovery of surprises — new actionable insights and
useful knowledge. We focus on causal drivers because that is what makes the process efficient.*

Take business prospecting for a scalable company. Instead of spamming people, getting permanently blocked, and irritating uninterested prospects with robo-pitches, we design campaigns — freemium models, for instance — to maximize closable leads per $1,000 spent. The point of the campaign is to understand what actually causes someone to use our product, not to assume prospecting is just a numbers game.

### 1. The Orthogonal Opportunist: Exploiting Natural Experiments in Administrative Data

Treat every policy change, geographic boundary, and bureaucratic threshold as a free randomization you didn't have to pay for, then deliberately construct a portfolio of these natural experiments whose identifying assumptions fail in *different* ways—so that no single unobserved confounder can kill the whole portfolio. This is Taguchi thinking applied to causal identification itself: you are not just estimating effects, you are arraying *designs* orthogonally so that the weaknesses of one design (e.g., a regression discontinuity's local external validity) are covered by the strengths of another (e.g., a difference-in-differences' broader scope). The strategic bet is that the world is *littered* with quasi-random variation that no one has bothered to harvest because it's unglamorous, and that the marginal cost of adding the twelfth natural experiment to your array is nearly zero once the data pipeline exists. The risk is real: reviewers may see a "grab bag" of designs rather than a coherent identification strategy, and if your portfolio is *correlated* in its failure modes (e.g., all designs rely on the same parallel-trends assumption), you've built false confidence at scale. Mitigate by pre-registering the *heterogeneity of assumptions* across designs—making the fragility itself the object of study—and by publishing the "assumption coverage matrix" alongside the estimates.

### 2. The Negative-Space Cartographer: Mapping What *Isn't* There

Systematically catalog the *absences* in free data—the products never launched, the trials never run, the regions never treated, the queries never asked—and treat these null spaces as your most information-dense research frontier, because selection into non-existence is itself a causal process that reveals the decision rules of the actors you're studying. This is the prospector's inversion: instead of drilling where everyone else drills (published effects, successful launches, treated units), you drill where the *absence* of a drill-hole is informative, using the pattern of missingness as a signal about costs, beliefs, and constraints. The efficiency argument is that absence-data is almost always free (it's the complement of data someone else already collected), and the surprise-per-dollar is enormous because you are testing hypotheses no one has articulated—"why did this firm *stop* at formulation 47?" is a question with a cheap answer and a potentially huge payoff. The risk is that absence is *unfalsifiable* by default: you cannot distinguish "no one tried because it wouldn't work" from "no one tried because of a historical accident," and you may spend your budget building elegant theories of nothing. Defend against this by triangulating absences against *revealed* constraints (patent cliffs, regulatory calendars, procurement records) so that each null-space claim is anchored to at least one observable decision cost.

### 3. The Fractional-Factorial Field Lab: Running 2^(k-p) Designs on Cheap Interventions

Embrace the Taguchi insight that you can estimate *main effects* of many factors with a *fraction* of the runs, and apply it not to manufacturing but to behavioral or operational interventions in the field—running 8 or 16 armed mini-experiments where a naive team would run 64, accepting aliasing between high-order interactions in exchange for testing eight hypotheses per dollar instead of one. The vision is a "screening factory": cheap, fast, low-power experiments whose *purpose* is not to confirm but to *rank* which factors deserve the expensive follow-up, with the explicit understanding that Resolution III designs will confound main effects with two-way interactions and that this is an acceptable price for breadth. The strategic payoff is that most intervention effects are main-effects-dominated, so the aliasing cost is small relative to the discovery yield, and the *free* infrastructure (existing survey panels, app telemetry, call-center logs) absorbs most of the cost. The risk is the classic one: if the true structure is interaction-heavy (e.g., the intervention only works in combination), your fractional design will *systematically mislead* you into killing a factor that matters, and you'll never know it. Insure against this by reserving 20% of budget for *foldover* runs on the top-ranked factors, converting your screening array into a confirmatory one exactly where the stakes justify it.

### 4. The Adversarial Replication Exchange: Paying for Disconfirmation, Not Confirmation

Restructure your research budget so that a fixed fraction (say 30–40%) is spent *only* on attempts to falsify your own prior findings using free or cheap external data, and make the *surprise*—the failure to replicate—the primary deliverable rather than a embarrassment to be buried. The philosophical bet is Popperian and economic at once: the marginal dollar spent trying to kill a result buys more information than the marginal dollar spent extending it, because confirmation has diminishing returns while disconfirmation has *option value*—it tells you which of your beliefs are load-bearing before you build on them. This is efficient because replication attempts on *already-collected* public data (or on data you can obtain through FOIA, open science repositories, or scraping) cost a fraction of original data collection, and the "orthogonal array" here is over *threats to validity*: you deliberately array your replications so that each targets a different failure mode (measurement, selection, specification, publication). The risk is institutional and reputational: funders and collaborators may read a portfolio of failed replications as a portfolio of *your* failures, and the strategy can be gamed into nihilism where nothing is ever believed. Guard against this by pre-committing to a decision rule—"we will treat a finding as load-bearing only if it survives at least two of four adversarial probes"—so that disconfirmation buys *calibrated confidence*, not reflexive skepticism.

### 5. The Surprise-Weighted Portfolio: Budgeting for Maximum Entropy Reduction

Treat your research portfolio as an *information portfolio* and explicitly optimize for expected entropy reduction per dollar rather than for expected effect size or expected publication, which means deliberately over-weighting hypotheses that are (a) cheap to test, (b) currently near 50/50 in your prior, and (c) *mutually orthogonal* in what they would teach you if resolved. This is the deepest Taguchi analogy: just as orthogonal arrays maximize the information extracted per run by making columns independent, a surprise-weighted portfolio maximizes *learning* per dollar by making your hypotheses independent in *information space*—so that resolving one doesn't make the next redundant. The efficiency comes from the free-data augmentation: many of the highest-uncertainty, cheapest-to-test hypotheses live in data you already have but haven't interrogated (the unused columns of a survey, the untapped logs, the second-order interactions you never checked), so the marginal cost approaches the cost of *attention* rather than the cost of *collection*. The risk is that entropy-reduction is a *process* objective, not a *substantive* one—you can maximize surprise per dollar and end up with a portfolio of true-but-trivial findings, having optimized for the thrill of learning rather than for learning *what matters*. Defend against this by imposing a substantive constraint on the portfolio (e.g., "every hypothesis must connect to a decision someone will actually make") and by periodically re-weighting toward *consequential* uncertainty, so that the entropy you reduce is the entropy that stands between you and action.

## The Operational Manifesto

*Owned by nobody. Forkable by anybody. Checked by everybody.*

> *"He that is first in his own cause seemeth just; but his neighbour cometh and searcheth him."*
> — [Proverbs 18:17](https://www.biblegateway.com/passage/?search=Proverbs%2018%3A17&version=KJV)

> *"Prove all things; hold fast that which is good."*
> — [1 Thessalonians 5:21](https://www.biblegateway.com/passage/?search=1%20Thessalonians%205%3A21&version=KJV)

---

### 1. One objective

**Maximize the discovery of surprises** — new actionable insights and useful knowledge — per dollar
and per hour. We go after causal drivers because that is what makes the whole process efficient. A
cause found is a lever. A correlation found is a rumour.

Everything below serves that sentence.

---

### 2. The enemy is fear

**Fear is the cheapest way to raise money and the surest way to stop a question.** A frightened man
does not ask what causes the thing. He asks who will save him from it, and he signs.

**The stampede has four steps.**

1. Name a terror.
2. Claim to be the only people competent to manage it.
3. Ask for the money, or for the rule.
4. Leave the cause unexamined, so that the terror renews and the invoice renews with it.

**Most research is conclusion-for-hire inside that machine.** It makes a product APPEAR to solve the
problem, or it lays a comfortable band-aid on a problem that can then be milked for ever. The
half-truth goes to the marketers and the half that sells goes to the public. The system is not
failing. It is delivering exactly what it is paid to deliver.

**We do not answer fear with counter-fear, and we do not get lost in the weeds.** Trading claim and
counterclaim with obfuscators and swallowers of conventional wisdom is how a decade disappears. The
answer to a stampede is a typed question, a cheap experiment, and a result a stranger can rerun.

---

### 3. Two details that show the pattern

*These are illustrations. Neither of them is the project.*

**Selling.** Treat prospecting as a numbers game and you spam strangers, get blocked, and learn
nothing. Ask what actually CAUSES someone to use the product, design the campaign to find out, and
you buy closable leads per $1,000 instead of noise per $1,000.

**Machine intelligence.** The closed-weight labs, Anthropic the loudest of them, sell fear of the
very thing they sell, and use it to stampede policy toward rules only closed labs can afford. Open-
weight models such as Kimi and DeepSeek can be run, inspected and measured by anyone. The typed
question: *on work we choose, which model solves the most tasks per dollar and per watt?* It is
answered by running it, not by arguing about it. Cost per solved task, energy per solved task,
failures per thousand, on hardware we can see.

**The pattern is the point.** It is the same in science funding, in medicine, in policy and in
selling: somebody profits while the cause stays unexamined, and the cure for the fear is always the
same. Go and find the cause.

---

### 4. What this is, and what it is not

**Is:** a protocol and a public ledger for breaking a hard problem into a dependency graph of causal
claims — each with its assumptions printed, its status visible, and the test that would kill it
written down in advance — worked on by anyone and judged by mechanical gates instead of reputations.

**Is not an institution.** No owner, no board, no bank account, no membership, no credential, no
meetings. "Organization" belongs in quotation marks. It is a way of working that fits in a git repo.

**Is not a debating society.** We do not win arguments. We run the next test.

**Is not a proof about nature, and not a product.** Section 5 says what a machine
can check and what it cannot. Nothing is for sale.

---

### 5. What we take from the Lean people

**A problem the size of the Riemann Hypothesis cannot be held in one head or trusted on one
reputation.** The Lean 4 community's answer is not a cleverer mathematician. It is a way of
organising the attack:

1. **State the target as a typed statement** before anyone argues about it.
2. **Write a blueprint**: the target decomposed into a dependency graph, every node stated, every
   edge explicit, the whole thing public.
3. **Mark every hole.** An unproved step is written `sorry`. The count of `sorry` is the honest
   progress report.
4. **Let a small trusted kernel check every step.** Nobody's name is an argument.
5. **Print the axioms.** For any result you can list exactly what it rests on.
6. **Treat conditional results as finished work.** "Assuming X, then Y" is real and usable.
7. **Let strangers contribute one lemma**, checked exactly as a famous person's would be.

| Lean 4 | Causal.Engineering |
|---|---|
| Target theorem, typed | Target question, typed: outcome, population, intervention, comparison, window, units |
| Blueprint | Causal claim graph: every node one claim, every edge "depends on" |
| Lemma | Claim: one sentence, one estimand, one kill condition |
| `sorry` | `UNKNOWN`: a named hole, never papered over |
| Kernel | The gates: checks that do not care who you are |
| `#print axioms` | `ASSUMPTIONS.md`: every finding prints what it rests on |
| Conditional theorem | "IF A3 and A7 hold, THEN the effect is at least *x*" |
| Counterexample | Refutation: kept for ever, linked to the node it killed |
| Mathlib | The commons: reusable checked data, protocols, estimators, graph fragments |

**Nature has no kernel.** A machine can certify that a conclusion follows from its assumptions:
whether an effect is even computable from the data on hand, whether the arithmetic holds, whether the
analysis reruns from raw. No machine can certify the assumptions. Those are attacked, by experiment
and by someone who wants them to be false.

**The kernel checks the argument. Nature checks the assumptions. We refuse to confuse them.**

---

### 6. Words we use

- **Cause.** X causes Y if *intervening* on X changes Y. A correlation is a lead, not a finding.
- **Root cause.** Engineering, not metaphysics: a minimal set of things whose removal prevents the
  outcome — a cut set, in fault-tree terms — at which we stop because the next "why" is no longer
  something anyone can act on.
- **The root of the root may not matter.** A fire needs fuel, heat and oxygen, and a fireman does not
  settle what lit the match before he takes one away. We chase causes as far as the cheapest cut,
  and not one step further.
- **Surprise.** A result that changes what someone will actually do.
- **Fear.** A signal that somebody benefits from your not asking the causal question.
- **UNKNOWN.** A hole with a name. The most valuable entries in the ledger.

---

### 7. Five ways to hunt

The [Five Visions](Manifesto.md) are our hunting strategies ... we are predators stalking the root cause. Here is the work each one of those strategies does for us.

| Vision | What it does in this protocol |
|---|---|
| **Orthogonal Opportunist** | Harvests natural experiments whose assumptions fail in *different* ways, and publishes the assumption coverage matrix |
| **Negative-Space Cartographer** | Maps what was never tried, never funded, never asked. The trial nobody ran is data about who pays for trials |
| **Fractional-Factorial Field Lab** | Screens many factors cheaply, to rank which deserve the expensive test |
| **Adversarial Replication Exchange** | Spends a fixed share of every budget trying to kill our own findings |
| **Surprise-Weighted Portfolio** | Funds what is cheap, near fifty-fifty, independent, and tied to a decision someone will actually make |

---

### 8. Twelve commitments, in order of leverage

1. **State the target before the work.** Typed, bounded, with "done" defined.
2. **Decompose until every node is one claim.** If a node needs the word "and", it is two nodes.
3. **Mark every hole.** The count of open UNKNOWNs on the path to a cut is the progress number. It is
   allowed to go up; that is called learning.
4. **Print the assumptions.** No finding travels without the list of what it rests on.
5. **Design to discriminate, not to confirm.** An experiment earns its budget only if rival
   explanations predict different results.
6. **Register the kill condition first.** No kill condition, no node.
7. **The neighbour searches.** Every claim is replicated by someone who would like it to be false.
8. **Rerun from raw, or it did not happen.** A paper without a methods section is a press release.
9. **Keep the corpses.** Refuted nodes stay in the graph, in black. They are the map of where not to
   dig again.
10. **Put the money and the fear in the metadata.** Every claim records who paid, who profits, and
    who is frightened by it. That is a prior, written down.
11. **No authority.** No title, institution or reputation changes a node's colour.
12. **Stop at the cut.** When a cut survives its adversaries, publish it with its cheapest test, and
    go and cut it. Find the root cause and cave its melon in.

---

### 9. The loop

| Step | Artifact | Gate it must pass |
|---|---|---|
| **T0 Target** | `TARGET.md` | Typed and falsifiable; tied to a decision someone will make |
| **T1 Harvest** | `claims.jsonl` | Every claim traced to a primary source, with the span quoted |
| **T2 Graph** | the blueprint | Every edge explicit; every hole marked UNKNOWN |
| **T3 Contradict** | `contradictions.md` | Every pair of claims that cannot both be true is listed |
| **T4 Identify** | identification report | Is the effect computable from obtainable data under this graph? |
| **T5 Design** | pre-registered protocol | Kill condition stated; ranked by surprise per dollar |
| **T6 Run** | data, code, result | Reproduces from raw on someone else's machine |
| **T7 Adversary** | hostile replication | Survives, or dies in public |
| **T8 Update** | node colours, `ASSUMPTIONS.md`, UNKNOWN count | `make check` passes |

**Node colours.** White: conjectured. Blue: stated, with a kill condition. Yellow: identified.
Orange: tested once. Green: replicated by an adversary. Black: refuted, and kept.

---

### 10. The scoreboard

**We count:** surprises per $1,000; open UNKNOWNs on the critical path; nodes turned green; nodes
turned black; cost per node; days from claim to hostile replication.

**We refuse to count:** papers, citations, impact factors, grant dollars, press mentions, p-values
standing alone, and the word "promising".

**We refuse to sell fear.** We do not say *breakthrough*, *miracle*, *existential*, *crisis* or
*studies show*. We say: here is the claim, here is what it rests on, here is what would kill it, and
here is what it costs.

---

### 11. Nobody owns it

**There is nothing to capture.** The protocol and the ledger are plain Markdown and JSONL in git.
Anyone forks. Forks compete on gates passed, not on followers. There is no treasury, so there is no
treasurer to lobby. Disputes are settled by experiments, not votes. No meetings.

---

### 12. Agents

**Agents do the tireless, checkable work**: extract claims with their source spans, propose edges,
hunt contradictions, rerun code, draft protocols.

**An agent's output is a conjecture.** It enters white and stays white until it passes a gate. An
agent that cites a paper it has not opened has written a press release.

**Prefer weights you can inspect and costs you can measure.** Open-weight models first. Every node
logs what it cost, and a node that costs more than it returns is pruned.

---

### 13. How this dies

| Failure | What it looks like | Tripwire |
|---|---|---|
| **The weeds** | Rebutting obfuscators instead of running the next test | A week of argument with no experiment designed |
| **Graph theatre** | A beautiful graph in which nothing ever dies | 90 days with no node turned black |
| **Club** | The same five names on every node | A quarter in which outsiders close no node |
| **Unfalsifiable root** | A "root cause" with no kill condition | Automatic demotion to white |
| **Slop flood** | Agent claims outnumber source-verified ones | Any claim without a quoted source span |
| **Our own fear-mongering** | We start selling a terror of our own | Any page that frightens without a typed question |
| **Manifesto without a node** | This page, admired | 30 days old and no target typed: delete the page |

---

### 14. The bets, each with its risk

| Bet | The risk | The defence | What would kill it |
|---|---|---|---|
| Fear and conclusion-for-hire drive most funded research | We see it everywhere because we went looking | Sample claims at random, not by grievance | A fair sample of load-bearing claims survives hostile replication |
| Hard problems decompose into checkable claims | Some things are not proofs | Conditional findings are still findings | A year of honest work and the first graph cannot be typed |
| A cheap cut usually exists | Some outcomes are mostly chance | Stop at the cut, and say so when there is none | Discriminating tests keep finding that chance dominates |
| Strangers will do unglamorous checking | Checking earns no career | Small nodes, credit in the ledger | Nobody but the first author closes a node in year one |
| Agents cut the cost of checking more than they add slop | They write faster than we check | White until gated | The slop tripwire fires twice |
| Open beats owned | Nothing to pay a laboratory with | The protocol tells an existing bench what is worth its time | An owned effort passes more gates per dollar |
| Open weights do more per dollar and per watt | We want it to be true | Measure it on our own work, in the open | A closed model wins the same measurement, repeatedly |
| Fear, not evidence, steers policy toward closed labs | We see it everywhere because we went looking | Ask who profits each time a rule is proposed, and write it in the metadata | A sample of rules that no vendor profits from |

---

### 15. First moves

1. Pick one target small enough to finish and tied to a decision somebody will actually make.
2. `TARGET.md`, typed.
3. The first graph, holes marked.
4. `make check` with three gates: source span present, kill condition present, no green child of a
   white parent.
5. Publish the UNKNOWN count. Then make it go up.

**The cheapest first target is already on the desk:** cost and energy per solved task, open-weight
against closed, on our own work, from our own traces. It needs no laboratory and no permission.

One visible artifact a week. A plan is a starting roadmap, never the deliverable.

---

### Sources, and how far to trust this page

Citations marked **checked** were confirmed to exist against Crossref on 2026-12-04; what they are
said to show is from memory. The rest is **recalled**.

| Used for | Source | Status |
|---|---|---|
| Conclusion-for-hire: sponsorship and favourable conclusions | Lundh et al., Cochrane review MR000033, doi:10.1002/14651858.MR000033 | checked |
| Landmark findings that did not replicate | Begley & Ellis 2012, doi:10.1038/483531a; Errington et al. 2021, doi:10.7554/eLife.71601 | checked |
| Design to discriminate | Platt 1964, *Science*, doi:10.1126/science.146.3642.347 | checked |
| Lean 4 blueprints, `sorry`, kernel, axiom printing | Lean and Mathlib community practice | recalled |

---

> *"It is the glory of God to conceal a thing: but the honour of kings is to search out a matter."*
> — [Proverbs 25:2](https://www.biblegateway.com/passage/?search=Proverbs%2025%3A2&version=KJV)

**Name the fear. Type the question. Find the cause.**

Fork it, pick a node, and try to kill it.
