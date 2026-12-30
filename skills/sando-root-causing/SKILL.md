---
name: sando-root-causing
description: "Use before anyone investigates a root cause, diagnoses a problem, debugs a failure, or explains why a metric or bet isn't moving: MECE tree of candidate causes, cheapest falsification first, evidence for each, trace to the first point of failure, fix at the root and shift it left."
---
# sando: root-causing

Run this before investigating anything: a bug, a failure, a stalled bet, a metric that won't move, or an agent behaving badly. Don't propose a fix until step 5.

## Arguments (all optional)
- `symptom`: what was observed, stated as a fact ("weekly store sales are flat 2 weeks after the express lane launched," or "the agent went silent for 45 minutes").
- `expected`: what should have happened instead.
- `since`: when it started, or the last time it was known to be good.

## Steps
1. **Pin down the symptom.** In one line each: what happened, what was expected, when it started, and how big it is. Check these facts yourself with logs, data, or the repo. Never ask for anything a tool can answer.
2. **Build a MECE tree of candidate causes** with `sando-issue-tree`. Cover every layer where the problem could come from, and include causes that seem unlikely:
   - **environment / tooling:** host, config, dependencies, locks, stale builds
   - **code / product:** a bug, a regression, or the feature not doing what was designed
   - **process / instructions:** someone or some agent did the wrong thing, or followed bad guidance
   - **adoption / behavior:** people or agents aren't using it, or a partner is refusing
   - **measurement:** the metric, logging, or query is wrong, so the problem may not be real
   - **external / market:** a confounder or general shift we didn't cause
   For each cause, write what has to be true for it to be the cause.
3. **Rule out the cheapest first.** Order the causes by how fast and cheap they are to check, not by which you suspect most. Give each one a single check that could prove it wrong. Run the checks and cross out each cause that fails, with the evidence: a log line, a query, a repro, or a quote from a user or agent. Measurement goes first when a metric is involved, since it's cheap and invalidates everything else.
4. **Trace to the first point of failure.** For each surviving cause, follow it back to the earliest place the system went wrong. Stop there, not at the symptom. Keep asking "why did that happen" until the answer is something we can change. Separate the root cause from things that merely contributed.
5. **Fix at the root, shifted left.** Put the fix as early and as structurally as possible: the environment, the engine or code, types, a lint, or a test, in that order. Profile prose or "try harder" instructions come last. Say which check would have caught this sooner.
6. **Verify.** Confirm the fix removes the symptom on the real artifact, using the same check that exposed it. If it doesn't, the root cause was wrong. Go back to step 3 with what you just learned.

## Output: a section in `issue-tree.md` (or a standalone doc if there's no package)
- the symptom line
- the tree of causes, each marked in play or ~~crossed out~~ with its evidence
- the root cause, plus what contributed
- the fix and where it lives (environment, code, test, or prose)
- the verification result

## Antipatterns
- Jumping to a fix before the cause tree exists.
- Testing your favorite theory first instead of the cheapest check.
- Calling something the root cause without evidence.
- Stopping at the symptom ("the agent went silent") instead of the first failure ("nothing pinged it after the handoff").
- Fixing it with more instructions when the environment, code, or a test could enforce it.
- Declaring it fixed without re-running the check that exposed the problem.
