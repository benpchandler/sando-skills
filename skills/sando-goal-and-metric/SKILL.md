---
name: sando-goal-and-metric
description: "sando step 1–2: set the goal and pick the one metric that best represents it; anything off-goal goes to the backlog fully packaged, never silently punted. Output 01-goal-and-metric.md."
---
# sando: goal and metric

## Steps
1. **Goal.** Write the outcome in one sentence. **Leadership** owns the goal. If it isn't written down, check the repo's trajectory or KR doc first, and only ask if it isn't there.
2. **Metric.** Pick the single metric that best represents the goal. It must:
   - be easy to explain to a busy executive in one sentence
   - be grounded in a SQL query or other data you can pull quickly on demand
   - be measurable now or soon, and move on a short timescale
   - be hard to game
   - show a change without needing a huge sample
   Analytics owns measuring it.
3. **Make it available on demand.** **Analytics** has an important job here: setting up whatever infra, ETL, dashboards, and saved queries are needed so anyone can pull the metric when they need it. If that isn't in place yet, building it is the first piece of work.
4. **Guardrails.** Name 1 or 2 metrics that must not get worse while you push the main one.
5. **KR gate: backlog it, don't silently punt.** Every hypothesis and feature later in the loop has to tie to this metric. Anything that doesn't is never silently dropped. It goes to the backlog with its full package: spec, tech design, sizing, and scoping, whatever exists so far, plus one line on why it's off-goal right now. That way it's easy to pick up later.

## Antipatterns
- composite metrics
- metrics you can't explain to a busy executive
- noisy metrics
- metrics where a change would only show up with a huge sample
- metrics nobody can pull on demand

## Output: `01-goal-and-metric.md`
- the goal (one sentence)
- the metric: a plain-English definition, the query or source it comes from, the current value (or "not measured yet"), the target, and the data owner
- the status of the infra that makes it available on demand
- the guardrail metrics
- the backlog: what's off-goal and where its package lives

## Rules
- Never invent a metric value or baseline. If the goal or metric is only a proposal, mark it unlocked and ask the user to lock it.
- Example: a product's North Star might be the percent of sessions started in the product compared with competing tools, measured by Analytics.
