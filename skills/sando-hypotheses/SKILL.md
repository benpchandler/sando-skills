---
name: sando-hypotheses
description: "sando step 3: generate hypotheses for closing the gap to goal, grounded in sizing, data, and repeated user feedback, decomposed down to a testable bet with its tradeoff; present to the user in plain language with links to evidence. Output 02-hypotheses.md."
---
# sando: hypotheses

Owner: **Product**. **Analytics** supplies the data, and **S&O** pressure-tests the logic for closing the gap.

This is an art, but a disciplined one. **The decision to test a hypothesis should almost always be grounded in sizing.**

## Steps
1. **Start with the gap to goal.** Write down where we are, where the goal is, and the size of the gap in the metric's units (for example, 100 bps).
2. **Use sizing to decide where to point.** Build the gap as a MECE issue tree first (`sando-issue-tree`), then eliminate branches by sizing. Look in the data for concentrations, meaning a segment, partner, cohort, or surface that accounts for a big share of the gap. Size what fixing it would close and what would still be left.
   - **When there's a concentration**, aim there and go deeper (step 3).
   - **When there's no concentration** and everything sits near the average, that tells you something. No single segment is worth targeting, so think about scaled solutions that change the whole system.
3. **Go deeper.** For each place you're pointing, use more data or talk to the users or partners involved until you reach a specific cause you can test.
4. **Turn it into a testable bet with its tradeoff.** State the expected gain on the metric, the expected cost on other metrics, and whether the net result stays within our constraints (guardrails).
5. **Present it to the user** in clear, non-technical language: "if we do X, then Y, because Z." Link the supporting data or user anecdotes, ideally both.

## Worked example 1: concentrated (fictional grocery chain sales drop)
- **Gap:** recover a weekly sales drop at a pretend 12-store grocery chain from $920K/wk back to $1.00M/wk ($80K/wk, or -8%).
- **Where to point:** 3 of the 12 stores account for **$32K/wk (40%)** of the drop. Bringing them back to chain average closes **$32K/wk**, leaving **$48K/wk** still to find.
- **Deeper:** after talking to those store managers and checking hourly POS data, empty produce and prepared-food cases after 5 PM drive about 75% of their excess drop ($24K/wk) because evening restocking shifted two hours later.
- **Testable bet:** shift one evening restock crew two hours earlier in those 3 stores.
- **Tradeoff:** ~$2K/wk extra overtime labor against ~$7K/wk in recovered gross margin. That's a net +$5K/wk gain, and it stays within the store-margin constraint.
- **Next:** keep hunting for the remaining $56K/wk.

## Worked example 2: not concentrated, so use a scaled solution
- **Where to point:** across the remaining stores, every location saw a similar dip in 5–7 PM basket size. That means there's no single store to fix, so we need a scaled solution.
- **Hypothesis:** if shoppers don't abandon full carts at 5–7 PM checkout queues, weekly sales will recover.
- **Test:** an ops test in one golden store where a floor clerk manually scans queued baskets with a handheld before shoppers reach the register (see `sando-product-lifecycle`).
- **Result:** weekly sales rose by 4% (~$40K/wk extrapolated across the chain) in the test.
- **Size the impact:** extrapolate the test result to all 12 stores with a haircut (for example, 30% for scale fidelity and novelty fade = +$28K/wk). Write down the haircut and why you chose it (see `sando-impact-sizing`).

## Blunt example
To raise the share of sessions started in your product compared with competitors, remove every competing app. It's blunt, but it's a fair thing to ask. Size it and measure its tradeoffs like any other hypothesis.

## Output: `02-hypotheses.md`
A table with one row per hypothesis. Columns: the hypothesis in plain English, whether it's concentrated or scaled, how much of the gap it closes, how much is left, the specific cause, links to data, links to anecdotes, the expected tradeoff, whether it fits the constraints, and whether the evidence is a pattern or a one-off.

## Antipatterns
- Choosing what to test without sizing it.
- Hypotheses not grounded in data or user anecdotes.
- Treating a single complaint or a single occurrence as a pattern. Look for it more than once before deciding it's real.
- Stopping at where to point without going deeper to a specific cause you can test.
- Chasing segment-specific fixes when the data shows no concentration.
- Leaving out the tradeoff, or not checking it against the constraints.
- Presenting to the user in jargon or technical framing.

## Rules
- Never invent data or quotes. If there's no evidence, say so and propose how to get it.
- Full impact sizing and scoping happen in `sando-impact-sizing` and `sando-scoping`.
