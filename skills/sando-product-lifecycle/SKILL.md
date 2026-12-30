---
name: sando-product-lifecycle
description: "sando step 7: take a bet through the product lifecycle: small test (ops test in a golden market/partner/cohort) → build confidence (widen only if needed) → productize → scale, running the scoped measurement plan (quant + qual) and a running affordability check. Output 06-lifecycle-<bet>.md."
---
# sando: product lifecycle

A bet moves from a small, unsustainable test to a scaled product, in this order. After each stage, re-size it with `sando-impact-sizing`.

## Stage 1: Small test (ops test inside a golden market)
Start small. Almost always that means an **ops test run in a golden market, partner, or cohort**. The two go together, because running an ops test outside a golden market is hard. Anchor there, or on some other small, contained test.
- **Ops test:** make it work with duct tape and rainbows before building anything. That can be manual work, scripts, product support, or a person or agent doing it by hand.
- **Golden market, partner, or cohort:** forget the global number. Move one cohort, to prove that pointing resources at the problem has an impact there.
- The test doesn't have to be sustainable, and it can be expensive.
- The measurement plan and what success looks like are set in scoping before the test starts.
- Examples:
  - In one golden grocery store, a floor clerk manually scans queued evening baskets with a handheld before shoppers reach the register. Weekly sales rose about 4%.
  - Move wall-clock time for one type of run.
  - Single-user app: attach DevTools and iterate on the UI live until one user is happy.

## Stage 2: Build confidence, then productize. Don't scale ops.
Widening the test is only a way to get confident enough to productize. It is never a goal of its own. Scaling manual ops is expensive and creates a lot of admin overhead.
- **High confidence after stage 1:** go straight to stage 3. While the product is being built, lock in the win wherever the test proved it, for example by keeping the temporary process running at the highest-impact stores.
  - Example: 3 outlier grocery stores with empty 5 PM produce cases move their restock shift earlier and recover $24K/wk. Keep the adjusted schedule live at those 3 stores while productizing inventory alerts for the rest of the chain.
- **Still unsure whether it generalizes** (other segments, store types, run types, or users): widen the test only as far as you need to answer that question, and stop as soon as you have the answer. Use the lightest version you can, such as a rough product version, to avoid a bigger manual operation.
- If the effect stops holding at a wider radius, diagnose why before going further (`sando-measure-and-iterate`).

## Stage 3: Productize
Build the smallest product that reproduces the behavior the test proved.
- Example: the manual handheld line-busting clerk becomes an express self-checkout lane or mobile scan-and-go checkout during peak hours.
- How it gets built is decided in `sando-scoping` and `sando-roadmap`.
- You're done when the product reproduces the test's effect. If it doesn't, check adoption, refusal, the product itself, or how faithful it is to the test (`sando-measure-and-iterate`).

## Stage 4: Scale
Roll it out globally, keep measuring, and double down or cut.

## Measuring (every stage)
Run the measurement plan that was set in `sando-scoping` (`04-scope-measurement.md`) before the test or build started. Collect quantitative and qualitative signal side by side. If the plan no longer fits, for example because the cohort turned out smaller than expected, update the plan with a dated note before reading results.

## Affordability check (runs throughout)
Affordability isn't a prerequisite for scaling, but when there's a chance to make something cheaper and easier, take it.
- **Deprioritize rule:** at stage 1, and again at each later stage, compare the test's cost per unit against what you'd consider the right price at scale. If the gap is so large that there's no realistic way to close it, deprioritize the bet in favor of a surer one, and backlog it with its sizing.
- Otherwise, note what drives the cost and where it could come down, and keep going.

## Output: `06-lifecycle-<bet>.md`, one per bet
- the current stage, and the result at each stage completed
- the stage 1 test: what's faked, for which cohort, and a link to its measurement plan
- quantitative results with sample size, plus qualitative notes with links
- the confidence call after stage 1 (productize now vs. what still needs testing), and any expansions and whether they held
- the affordability check: cost per unit vs. the right price, and the path to get there, or "no path, deprioritized"
- links to the re-sized impact in `03-impact-sizing.md` after each stage

## Rules
- Never go broad first, and never scale manual ops once you have enough confidence to productize.
- Never report a quantitative result without its design and sample size.
- Never discard qualitative signal because it isn't a number.
- A failed stage is a fast, cheap loss. Diagnose it, then fix or cut.
