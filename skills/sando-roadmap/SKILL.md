---
name: sando-roadmap
description: "sando step 6: align the product roadmap on impact sizing, scoped lift, and available resources, including the implementation and agent dispatch plan. Output 05-roadmap.md."
---
# sando: roadmap

## Steps
1. **Align.** **Product** and **GTM** use the impact sizing (walk to goal), the scoped lift, and the resources available to decide which bets go first and in what order. Mark each bet committed or not committed in `03-impact-sizing.md`.
2. **Start small.** Every roadmap item enters the product lifecycle at stage 1, an ops test in a golden market or other small test (see `sando-product-lifecycle`). The roadmap shows each bet's current stage.
3. **Plan implementation and agent dispatch.** **Eng (planning)** leads this. Each slice gets an owner, an agent or model, and a check-in at least every 5 minutes.
   - Strongly prefer models and tools that run locally or with very little cloud overhead. High-overhead cloud models should be reserved for hard slices.
   - Base the choice on the eng doc's counts of existing files to edit, new files to create, and files to refactor, abstract, or fix for dependency inversions. Send small, contained slices to local or low-overhead agents. Use a high-overhead model only when size or difficulty justifies it.
   - Match each slice to the available agent or local model that fits its scope.

## Output: `05-roadmap.md`
- the bets in order, each with its sized impact from the walk to goal
- the implementation and agent dispatch plan: each slice, its owner, its agent or model, and why
- the backlog: what isn't committed, and where its package lives

## Rules
- The roadmap follows impact, lift, and resources. If you reorder for any other reason, write that reason down.
- Re-cut the roadmap whenever `sando-measure-and-iterate` calls for doubling down or cutting.
