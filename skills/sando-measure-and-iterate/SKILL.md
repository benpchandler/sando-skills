---
name: sando-measure-and-iterate
description: "sando step 9: analytics measures each test or shipped feature daily (or 2x/day), isolates its effect from confounders and market shifts, diagnoses non-movement, reviews actual vs sized impact, then double down, cut, or restart the loop. Output 07-results.md."
---
# sando: measure and iterate

## Steps
1. **Measure.** **Analytics** measures each test's or shipped feature's impact on the metric and guardrails every day. If the sample is big enough, measure twice a day.
2. **Isolate the effect.** Once a hypothesis is being tested or has been productized, it's essential to separate its effect from confounding factors and general market shifts. Compare against a holdout or control, a pre-period, or an unexposed cohort. A metric moving doesn't mean our change moved it, and a flat metric doesn't mean our change did nothing. Use the measurement design picked in `sando-product-lifecycle`. Pair every quantitative read with qualitative signal (user, partner, or staff conversations and direct observation). The quantitative read shows whether it moved, and the qualitative signal often shows why.
3. **Compare actual impact with sized impact,** using the walk to goal in `03-impact-sizing.md`. Attribute every miss to one of these:
   - **wrong assumptions:** name the documented assumption that didn't hold
   - **poor execution:** what shipped wasn't what was planned
   - **an external factor or market shift:** something we didn't account for
4. **If it isn't moving, find out why before cutting it.** Run `sando-root-causing`, starting with this chain:
   - **adoption:** is anyone using it? (Example: users never open the new flow.)
   - **partner refusal:** is a partner refusing or skipping it? (Example: a partner skips the required step.)
   - **product failure:** does it work at all? (Example: the feature is broken or easy to bypass.)
   - **fidelity:** does the product actually do what the ops test did?
   - **wrong hypothesis:** the behavior happens and the metric still doesn't move
5. **Make the call.**
   - **Winning:** double down. Widen the radius, add resources, and push toward affordability and product.
   - **Not moving, with a fixable cause** (adoption, refusal, product, fidelity): **restart the loop on the cause.** Write hypotheses for why it isn't moving, dig into the data and talk to users, refine the solution, then resize and rescope (`sando-hypotheses` → `sando-impact-sizing` → `sando-scoping`).
   - **Not moving because the hypothesis is wrong:** cut it fast. Write a one-line lesson and go back to `sando-hypotheses`.
   - **Too early to tell:** state the sample you still need and when you'll have it.
6. **Feed back.** Update the walk to goal and the roadmap with what actually happened.

## Output: `07-results.md`
For each bet: actual vs. sized impact, sample size, how the effect was isolated (holdout, control, or pre-period), the reason for any miss, the diagnosis if it isn't moving, the call, and the lesson.

## Rules
- Never report a number without its sample size, how it was measured, and how the effect was isolated.
- No sunk-cost polishing. Diagnose first, then fix the real cause or cut it.
