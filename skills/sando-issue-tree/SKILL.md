---
name: sando-issue-tree
description: "Use whenever there's a choice to make (choose mode: options, tradeoffs, build/productize) or a question of whether something is important and to whom (prioritize mode: WILL vs COULD, P0-P4 across dimensions the user names or picks from smart defaults). One living layered issue-tree doc. Not for root causes or impact sizing."
---
# sando: layered MECE issue tree

One tree method, two modes. Pick the mode from what the user is asking.

## When to use which mode
| The user is asking... | Mode | Example |
|---|---|---|
| "Which way should we go?" (hypotheses, build or productize options, a tradeoff call) | **Choose** | "How do we recover an $80K/wk grocery sales drop?" |
| "Is this important? How important, and to whom?" (a stack-ranked row, a triage item, a requirement someone wants to skip) | **Prioritize** | "Is 'every agent shares one task board' really P0?" |
| "Why did X break or not move?" | Neither. Use `sando-root-causing`. | |
| "How much does this move the metric?" | Neither. Use `sando-impact-sizing`. Prioritize mode grades criticality to the project, and sizing estimates impact on the metric. Never mix the two. | |

## Choose mode

Use this for any real choice: generating hypotheses (`sando-hypotheses`), deciding how to build or productize a bet (`sando-scoping`), and making tradeoff calls.

### Arguments (all optional)
- `question`: the decision at the root. If you leave it out, restate it from context in one line.
- `constraints`: the hard constraints that have been stated so far.
- `goal`: the metric or outcome it serves. If you leave it out, use `01-goal-and-metric.md` or context.
- `node`: the branch to expand, such as `2.1`. If you leave it out, work at the root.

You won't know every constraint up front. Start with what you have and infer the rest.

### One document, always iterated
Each question has exactly **one** issue-tree doc, `issue-tree.md`, in the package. Update it in place every time. Never start a second tree, and never copy the tree into other docs. Link to it instead.

The doc contains only:
- the root question, goal, and constraints (stated vs. inferred)
- the tree, where every node is marked in play or crossed out
- links from nodes to their sizing (`03-impact-sizing.md#...`) and scoping (`04-scope-*.md#...`)
- short, plain-English notes on why branches were eliminated

Nothing else goes in it: no analysis, no prose sections, no history beyond the notes.

### Steps for each layer
1. **Branch MECE.** Split the node into distinct options or causes that cover it completely and don't overlap. Collectively exhaustive means listing every option that could work under some set of conditions, including ones that look unattractive at first glance (for example, the blunt "remove every competing app"). Leaving an option out is not the same as eliminating it. Options get eliminated in step 3 by checking what has to be true, never by quietly omitting them. Give each option one line.
2. **Say what has to be true.** For each branch, list 1 to 3 conditions that would have to hold for it to work.
3. **Cross out proactively.** Check the conditions against the constraints, both stated and inferred (from the goal, guardrails, standing rules, and context). Keep failed branches in the tree, crossed out, with a short reason marked **(stated)** or **(inferred)**. A redundant branch gets crossed out with "redundant with X".
4. **Mark in play.** Survivors stay in play. Link each one to its sizing or scoping once that exists.
5. **Go deeper on a surviving branch** when picking it doesn't settle the question, for example when "move SMB" still needs a *how*. Repeat steps 1 to 4 under that node, numbered as children (`2` → `2.1`, `2.2` → `2.1.1` …). Any surviving branch can have several children, and several branches can be in play at the same depth.
6. **Ask only for what's missing.** If a cut depends on a constraint nobody stated and you can't infer, ask the user one plain question. Ask nothing else.
7. **In or out.** The user marks survivors in or out. Cross out the ones that are out, with a reason, the same way as step 3.
8. **Lock.** Once the leaves in play are concrete enough to size, scope, or act on, the tree is done for now. Do the reversible items without asking again. Reopen the same doc whenever results come in (`sando-measure-and-iterate`).

### Doc shape: `issue-tree.md`
```
# <root question>
Goal: <metric>  ·  Constraints: <stated> | <inferred>

1. ~~Option A~~ — fails: <condition vs constraint> (stated)
2. Option B — in play · must be true: <conditions> · [sizing](03-impact-sizing.md#b)
   2.1 Sub-option B1 — in play · [scope](04-scope-eng.md#b1)
   2.2 ~~Sub-option B2~~ — redundant with 2.1
   2.3 Sub-option B3 — in play
       2.3.1 ...
3. Option C — in play · must be true: <conditions>

Notes
- 2.2: cut because 2.1 covers the same stores with less work.
```

### Worked example: a complete `issue-tree.md`
This is a fictional worked case for a pretend 12-store grocery chain (*Cedar Market*) recovering an $80K/wk (-8%) sales drop from $1.00M/wk to $920K/wk. Everything is illustrative to show the format.

```
# How do we recover $80K/wk (-8%) in weekly grocery sales ($920K → $1.00M/wk)?
Goal: Weekly same-store sales ($/week)
Constraints: store gross margin % must not drop (stated) | metric must not be gamed (inferred, sando-goal-and-metric) | disfavor external dependencies (inferred, sando-impact-sizing)

1. In-store execution (inventory & checkout friction). In play.
   Must be true: shoppers are entering the store, but leaving with smaller baskets or empty carts.
   1.1 Concentrated in specific stores. In play.
       Must be true: a few stores sit far below the chain average.
       3 of 12 stores account for $32K/wk (40% of the drop). [sizing](03-impact-sizing.md#bet-1-evening-restock)
       1.1.1 Evening stockouts drive their excess drop. In play.
             Must be true: the drop clusters after 5 PM in empty produce & prepared-food cases.
             75% of the 3-store drop ($24K/wk) occurs between 5–8 PM after restocking shifted later.
             1.1.1.1 Move evening restock shift 2 hours earlier in those 3 stores. In play.
                     Tradeoff: -$2K/wk overtime labor vs. +$7K/wk recovered gross margin (net +$5K/wk). [sizing](03-impact-sizing.md#bet-1-evening-restock)
             1.1.1.2 ~~Renegotiate earlier delivery windows with regional distributors~~. Fails: depends on third-party carrier schedules (inferred: external dependency).
       1.1.2 Local store-manager turnover or display resets *(illustrative)*. In play, not sized.
   1.2 Spread across all 12 stores (no store concentration). In play.
       Must be true: every store shows the same weekday evening dip, so the fix has to scale.
       1.2.1 Peak-hour checkout queue abandonment (5–7 PM). In play.
             Ops test: floor clerk manually line-busts with handheld scanner in 1 golden store. Result: +4% weekly sales (~$40K/wk extrapolated). [sizing](03-impact-sizing.md#bet-2-express-checkout)
             1.2.1.1 Express scan-and-go / self-checkout lane during 5–7 PM. In play.
             1.2.1.2 Mobile pre-scan in the loyalty app before reaching the register. In play.
       1.2.2 Weekday loyalty SMS offers. In play.
             Chain ratio: +3% lift in weekend pilot, loyalty members = 50% of weekday revenue *(illustrative)* → ~+$15K/wk. [sizing](03-impact-sizing.md#bet-3-loyalty-sms)
2. Lower foot traffic (macro / new competitor nearby) *(illustrative)*. In play, not sized.
   Must be true: door-counter entries fell proportionally to sales. Needs data: door-counter traffic vs. neighborhood benchmark.
3. POS reporting or price-file bug *(illustrative)*. In play, not sized.
   Must be true: registers dropped transactions or miscategorized departments. Needs data: POS totals vs. bank settlement deposits.
4. ~~Count gift-card reloads as store sales~~. Fails: inflates reported weekly sales without real revenue (inferred: metric must not be gamed).

Notes
- 1.1.1.2: shifting our own restock crew (1.1.1.1) recovers the same 5–8 PM sales with zero external carrier dependency.
- 4: considered because it moves the headline number fast; cut because it games the metric.
- 1.1.1.1 ($24K) + 1.2.1 ($28K after 30% haircut) recover $52K/wk of the $80K gap. 1.2.2 and branch 2 must close the remaining $28K.
```

What it shows an agent:
- Layering: 1 to 1.1 to 1.1.1 to 1.1.1.1. Each surviving branch with an open "how" splits again, and siblings (1.1 and 1.2) stay in play side by side.
- Collectively exhaustive: branches 1 to 4 cover every place a sales drop can come from, including one that's tempting but gets cut (4).
- Every node gets a must-be-true line. Cuts name the constraint they fail and say whether it was stated or inferred.
- Unsized branches stay in play, labeled with the data they need. They aren't dropped.
- Numbers live in sizing, scoping, and lifecycle docs. The tree only links to them.
- Notes are short and plain, and only explain cuts and the remaining gap.


## Prioritize mode

Use this to decide whether something is important, how important, and for whom. It tests a stack-ranked row by breaking it down to concrete consequences and grading them from more than one angle. The core signal is disagreement between angles: something can be P3 for one human and P0 for many agents working together.

### Arguments (all optional)
- `target`: the row, pillar or requirement to test. If you leave it out, use the one the user pointed at.
- `axes`: the dimensions to grade across, if the user names them (for example "human vs many agents, then code vs assets, then dev velocity").
- `depth`: how far to drill. If you leave it out, keep going on the highest-leverage branch until every leaf is concrete.

### Step 1: Pick the dimensions
- **The user named axes:** use them as given and state them in one line.
- **The user didn't:** don't guess silently. Offer 3–5 short options as a multiple-choice question (allowing a free-text answer), with your recommended one marked. Mix the standard defaults with 1–2 built for this case from the repo and context:
  - **By operator:** one human vs many agents working together. This is the default for dev-velocity work.
  - **By cohort or audience:** new vs power users, SMB vs enterprise, player vs builder.
  - **By growth stage:** prototype vs internal playtest vs launch vs scale.
  - **By surface:** the two most different parts of this repo (for example, code vs binary assets, app vs infra/data).
  - **By player or user impact:** what the person using it feels (playable, believable, fast). This is the default for feature layers past Layer 0.
  - **Dynamic:** whatever split is most likely to flip the ranking here, named in a few words.
- **The user writes their own:** check it against the target, then come back with 2–3 concrete ways to apply it (for example, which tiers, and in what order). Start once they pick one.
- Stack at most 3 tiers.

### Step 2: Break it down top to bottom
Keep one continuous tree from the top of the triage down to the deepest leaf:
1. **Root:** the project or milestone goal.
2. **Pillar or layer:** the layer and its concrete objective.
3. **Approach:** a one-line problem and a one-line solution.
4. **Sub-objectives:** the solution's numbered requirements. Each one gets:
   - **WILL HAPPEN** (one line): the guaranteed consequence if it's skipped, with no bad luck or extra actors required.
   - **COULD HAPPEN** (one line): a possible failure if it's skipped.
5. **Go deeper** on the highest-leverage sub-objectives (problem and solution, then child sub-objectives) until the leaves are concrete. Only expand the branch under analysis; don't blow out the whole backlog.

Push on every WILL with "is that 100% guaranteed to happen?" If it isn't, it's a COULD. A WILL names the direct consequence of skipping the item ("two agents edit the same checkout and one loses its work"), never a restatement that it's missing ("there is no shared checkout").

### Step 3: Grade every leaf on every axis
- **P0:** critical blocker, or a severe hit to wall-clock time or reliability.
- **P1:** high-leverage friction or a major rework risk.
- **P2:** a real cost worth fixing soon, but not a stop.
- **P3:** minor friction.
- **P4:** negligible for now.

Don't average the columns.

### Step 4: Check and roll up
- Recompute each parent's grade on each axis as the most urgent of its children, all the way to the root. Use a script, not hand edits, if the repo provides a rollup validator.
- Check WILL wording with a semantic check (a fresh reviewer or classifier), not a word list. Any WILL that reads as a possibility gets demoted to COULD.
- After any demotion or regrade, update the parent problem, solution, WILL and COULD lines, then run it again until it's clean.

### Step 5: Present it
- In a rendered doc or page, show the whole chain as one accordion tree that starts collapsed at root, then layer, then approach, with expand-all and collapse-all controls. Keep the grade columns aligned at every depth.
- In chat, lead with what flipped: which WILLs got demoted, and which parent grades changed once the leaves rolled up.
- Prioritize mode feeds `sando-triage` and the roadmap. Grades never stand in for impact sizing.

## Antipatterns
- More than one tree doc per question, or the tree copied into other docs.
- Analysis or prose in the tree doc beyond the elimination notes.
- Deleting failed branches instead of crossing them out with a reason.
- Not MECE: branches that overlap, or a set that isn't collectively exhaustive because an option was skipped instead of listed and then crossed out on its conditions.
- Presenting inferred constraints as if the user stated them.
- Recommending a branch before the full set at that layer is laid out.
- Going deeper on a branch that's crossed out.
- Asking "want me to...?" about reversible steps after locking.
- Prioritize mode: picking axes silently when the user gave none, averaging the axis columns, or using P0–P4 grades as impact sizing.
