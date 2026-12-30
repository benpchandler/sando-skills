---
name: sando-scoping
description: "sando step 5: scope the top 3 bets for eng lift (tech design, file counts, capacity, dependencies), design lift (reuse vs new vs refactor), and any GTM lift. Outputs 04-scope-*.md."
---
# sando: scoping the top 3

Impact is already sized in `sando-impact-sizing`. This step sizes the **lift**: what it takes to land each bet, and whether the team has the capacity to do it. Each owner (eng, design, GTM, measurement) scopes in their own lane and writes their own doc. **Product** supplies the user need and the acceptance check, never the architecture.

## Eng: `04-scope-eng.md` (**Eng**: architecture lead sizes; planning confirms capacity)
**Sizing (the output):** one T-shirt size per bet (S, M, or L), plus whether the team has the capability and capacity for it. Every size links to its section of `04-scope-eng.md`. A size without that link doesn't count.

**The scoping doc (`04-scope-eng.md`):** the required artifact behind each size. It keeps the reasoning so it can be checked, challenged, and improved later. For each bet it answers:
- What does it take to land this with high-quality code and architecture?
- How many existing files need edits?
- How many new files need to be created?
- How many files should be refactored or abstracted, or have dependency inversions to fix, so the work lands cleanly without piling on debt?
- What are the external dependencies (partners, APIs, other teams, approvals)? Flag every one, since they're disfavored.
- What are the risks and quality gates?
- What's the smallest version that proves the bet?

The roadmap and the impact-vs-lift tradeoff use the size and the capability/capacity call. The doc is what makes those defensible.

**Sizing rubric.** Score each dimension. The bet's size is the **largest** score on any dimension.

| dimension | S | M | L |
|---|---|---|---|
| existing files edited | 1–3 | 4–10 | 11+ |
| new files created | 0–1 | 2–5 | 6+ |
| files to refactor, abstract, or fix for dependency inversion | 0 | 1–3 | 4+ |
| subsystems or module boundaries crossed | 1 | 2 | 3+ |
| new schema, public API, service, or migration | none | one, contained | more than one, or any breaking change |
| external dependencies | none | none | any (and bump one size, see below) |
| unknowns | none, it's a known pattern | one open question | needs a spike first |

Modifiers:
- **External dependency:** add one size (S becomes M, M becomes L). If it's already L, flag it as disfavored.
- **Capability gap** (the team or our agents haven't done this kind of work before): add one size.
- **Bigger than L:** don't call it XL. Split it into smaller bets, each of which proves something on its own, and size each one.
- In the doc, write the score for each dimension next to the final size, so anyone can see which dimension drove it.

These thresholds are starting points, not calibrated. Whenever actuals come in (see **Improving sizing** below), compare them with the rubric. If one size keeps landing in the next bucket up, move the thresholds and add a dated note.

**Improving sizing:** once the bet ships, add the actual effort and actual file counts next to the estimates in the same doc, plus one line on what the sizing missed. Never rewrite the original estimate.

## Design: `04-scope-design.md` (**Design**)
The design lift for each bet: can we, and SHOULD we, reuse existing components, build something new, or refactor something? Include rough effort.

## GTM: `04-scope-gtm.md` (**GTM**, only if GTM flags lift)
Early testing, outreach, a golden partner or cohort, and messaging, plus rough effort.

## Measurement: `04-scope-measurement.md` (**Analytics**)
For each bet, decide how its impact will be measured before the test or build starts. Pick the design that fits, write down what success looks like (the metric threshold and any guardrails), the sample size and how long it has to run to detect the expected change, and how qualitative signal will be collected. Also list any infra, ETL, or dashboard work needed so the read is available on demand. The plan is done before anything runs. The lifecycle stages just execute it.

**Quantitative designs, and when to use each:**
- **Randomized holdout (A/B):** randomly split units (users, accounts, runs) into test and control. Use it when you have enough units and they don't affect each other. This is the cleanest read.
- **Matched control or diff-in-diff:** compare the golden market against similar markets that aren't treated, measuring the change over the same period. Use it when you can't randomize, which is usually the case for golden-market ops tests.
- **Switchback:** alternate treatment on and off across time windows in the same market. Use it when units affect each other (marketplace or network effects) or when there are too few units to split.
- **Pre/post with a comparison series:** compare before and after, alongside a series the change didn't touch, so you can see general market shifts. Use it when the cohort is tiny or there's only one unit.
- **Single user:** see the single-user (n=1) designs below.

**Single-user products (n=1).** With only one user, most in-app changes can only be read as a before/after comparison. Flags are expensive here, since every one is extra code that has to be integrated and removed later, so **no flag is the default**. Pick the lightest design that gives a credible answer:
- **Default: before/after, normalized and logged.** Report share metrics (for example, sessions started in this app divided by all sessions across competing tools). Compare the same weekdays before and after, run alongside a comparison series (total sessions across tools), and log every leak described below. Call the result directional.
- **Agent-run randomization, when a change touches agent workflows:** agents count as users, and agent runs are where single-user developer tools have real volume. Randomize at the run or task level when that comes nearly free, such as a config or prompt choice per run rather than a code flag.
- **Switchback (on/off by day or session), only for bets that are high-stakes or ambiguous**, where a directional before/after reading would lead to the wrong call. Use one flag, scoped to that bet, with an expiry date written into the measurement plan. Remove the flag right after the read, and record its removal in `04-scope-eng.md`. Never leave a flag in place after its read.
- **One change at a time:** don't stack changes inside one measurement window, because with n=1 there's no way to separate their effects.
- **Log every leak:** each time the user falls back to an outside tool, log where and why (a one-tap reason or a short note). Those reasons feed the hypothesis pipeline.
- **Expect novelty:** the user is also the builder, so early lift is likely to fade. Run long enough to see past it, and say so in the read.

For each design, note the sample size and how long you need to run to see a change of the size you expect.

**Qualitative signal counts.** Talk to users and partners. Watch the test happen and read their comments and complaints. Quantitative data tells you *whether* the number moved, and qualitative tells you *why*, which is often the fastest way to fix a stalled stage. When a qualitative signal repeats across several people, treat it as evidence, and link the notes or quotes. When the quant is noisy or the sample is small, lean on qualitative more heavily, and say so.

## Rules
- When there are several ways to build or productize a bet, lay them out and eliminate with `sando-issue-tree`.
- All four docs are rough sizing, not full specs, and each stands on its own.
- If the lift makes a bet a bad trade against its sized impact, flag it back to `sando-impact-sizing`. Don't quietly shrink it or expand it.
