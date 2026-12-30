---
name: sando-impact-sizing
description: "sando step 4: size each hypothesis's impact on the metric from real data (test results extrapolated) or chain-ratio forecasting, with documented assumptions; build the walk to goal, pick the top 3 bets anchored on dependency-free runways, and record committed vs not. Output 03-impact-sizing.md."
---
# sando: impact sizing and walk to goal

Owner: **S&O**. Inputs come from **Analytics**, and **Product** supplies the hypotheses.

Impact sizing answers one question: how much does this move the metric? Lift for eng and design (effort, dependencies, capacity) is a separate step, `sando-scoping`.

## How to size
Ground every impact sizing in real data, using one of two methods.

**A. From real data (test result or measured baseline, extrapolated).**
Start from an actual result, such as an ops test or measured lift from a golden cohort. Extrapolate it to the global population or to a sample, apply a haircut, and write the haircut down.
- Example: a manual line-busting ops test at one grocery store lifted weekly sales by 4%. Extrapolate that across all 12 stores with a haircut.
- Haircut: write down the number and why you chose it. Common reasons are that a golden cohort skews toward the best case, that a novelty effect will fade, or that fidelity drops at scale.
- **Re-size after every lifecycle stage** (`sando-product-lifecycle`). That means after the small test, after each expansion of the radius, and after productizing. Extrapolate the latest result to the global population, update the walk to goal, and add a dated note. Never overwrite the original sizing.

**B. Chain-ratio forecasting (to decide whether to invest more).**
Use this for an evergreen product, or when the question is whether it's worth spending more effort on precise sizing or on getting to a lower level of detail. Chain high-level ratios together to get an order of magnitude.
- Example: weekly loyalty SMS offers lifted weekend spend by 3% at two pilot stores. What happens if they roll out to weekday shoppers? Loyalty members are X% of weekday revenue. Lifting weekday member spend by 3% would recover roughly X% × 3% of total sales once extrapolated. If X were 50% (illustrative, not a real number), that's about +1.5% (~$15K/wk on a $1M chain). That's enough to justify running a Stage 1 test.
- A chain ratio tells you whether to look harder. It's not a number to commit to. If it looks big, size it with method A (a test) before committing.

With either method, write down every input and its source, and mark each one as measured or assumed. This is art, not science, but the inputs have to be real data wherever we have it.

## Steps
1. **Size the impact** of each hypothesis using A or B, and record the inputs and sources.
2. **Build the walk to goal.** Show how the initiatives add up to the goal. For example, if the goal is to go from 1 to 10, three initiatives might contribute 5, 3, and 1. If the walk falls short, state the remaining gap.
3. **Pick the top 3 bets.** External dependencies are usually the biggest cause of failure, so anchor heavily on dependency-free runways where we can operate very fast and get signal quickly.
   - First filter: does the bet depend on anyone outside the team, such as a partner, an outside API, another team, or an approval? If it does, it needs much larger sized impact to make the top 3.
   - Among the bets that are dependency-free, rank by sized impact and by how fast we can get signal.
   - Do a quick check on team capabilities. `sando-scoping` then confirms the real lift.
4. **Record commitment.** Mark each hypothesis as committed by the team in the plan, or not committed. Uncommitted ones go to the backlog with their sizing.

## Output: `03-impact-sizing.md`
- A hypothesis table with these columns: hypothesis, sized impact on the metric, method (A for test-based, B for chain ratio), inputs and sources, haircut, external dependencies (none or the list), time to first signal, whether it's in the top 3, whether it's committed, and why.
- The walk to goal: the baseline, each committed initiative's contribution, the goal, and any remaining gap.

## After it ships
Compare actual impact to sized impact (see `sando-measure-and-iterate`). Attribute each miss to one of these:
- **The assumptions were wrong:** an input or haircut we documented didn't hold.
- **Execution was poor:** what shipped wasn't what we planned.
- **An external factor:** something we didn't account for, often a dependency.

This only works if the assumptions were written down at sizing time. Never update them after the fact.

## Rules
- Never record a sized number without its inputs and sources. Never present an illustrative or assumed number as real data.
- Don't commit based on a chain-ratio estimate. Use it to decide where to dig, then prove the bet with a test.
- Anchor on dependency-free runways. A bet with external dependencies needs to be clearly bigger to beat one without them.
- Sizing goes into the plan and is never quietly revised. If it changes, add a dated note saying why.
