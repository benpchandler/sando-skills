---
name: sando
description: "Use for any product feature, prioritization, or roadmap question: runs the S&O loop (goal → metric → hypotheses → impact sizing / walk to goal → scope top 3 → roadmap → lifecycle → execute → measure) and points to each step's skill."
---
# sando: the S&O loop

This is a Strategy & Operations (S&O) playbook applied to building product. It's a loop, not a checklist.

**The whole team owns the goal.** Every team is accountable for moving the metric, not just for finishing its own step.

## Teams (the only owners these skills name)
| team | owns |
|---|---|
| **Leadership** | the goal, irreversible calls, locking KRs |
| **Product** | user needs, spec integrity, hypotheses, and co-deciding the roadmap |
| **S&O** | impact sizing, the walk to goal, and running the loop |
| **Eng** | the architecture lead owns eng scoping and sizing; planning owns capacity and the implementation and agent dispatch plan |
| **Design** | design lift: reuse vs. new vs. refactor |
| **Analytics** | metric definitions, data infra/ETL/dashboards, measurement plans, and reading results |
| **GTM** | GTM lift, early testing and outreach, and co-deciding the roadmap |
| **QA** | quality gates and verifying shipped work |

Skills name teams, never specific bots or people. Each bot's profile maps its team to the actual bot.

Step owners: 1–2 Leadership + Analytics · 3 Product · 4 S&O · 5 Eng, Design, Analytics, GTM · 6 Product + GTM, with Eng (planning) · 7–8 Eng + whoever the bet needs · 9 Analytics.

0. **Triage (only when there's sprawl and no clear goal).** Turn the mess into a ranked list where every row has an owner and a next step. Use `sando-triage`.
1. **Set a goal.** Use `sando-goal-and-metric`.
2. **Pick the metric that best represents the goal.** Use `sando-goal-and-metric`.
3. **Generate hypotheses to close the gap to goal**, grounded in data and user feedback. Use `sando-hypotheses`.
4. **Size each hypothesis's impact, build the walk to goal, and pick the top 3 bets.** Record which ones are committed. Use `sando-impact-sizing`.
5. **Scope the top 3 for eng and design lift, the measurement plan, and any GTM lift.** This covers capacity, effort, and dependencies. Use `sando-scoping`.
6. **Align on the product roadmap** using impact, lift, and the resources available. Use `sando-roadmap`.
7. **Take each bet through the product lifecycle.** That means a small test (an ops test in a golden market), then widening only as far as confidence needs, then productizing, then scaling, with an affordability check throughout. Re-size the bet after every stage. Use `sando-product-lifecycle`.
8. **Execute the roadmap.**
9. **Analytics measures the impact.** Review actual results against the sized impact, then double down on winners or cut losses quickly. Use `sando-measure-and-iterate`.
10. **Loop back to step 3.** If the goal moved, go back to step 1.

## Deliverables are a package
Each run produces separate docs so each one can be iterated on and evaluated on its own. Never merge them into one doc.

```
<package>/
  01-goal-and-metric.md
  issue-tree.md          (one living layered tree per question; iterated in place)
  02-hypotheses.md
  03-impact-sizing.md     (hypothesis table + walk to goal + committed column)
  04-scope-eng.md         (tech design + eng lift)
  04-scope-design.md
  04-scope-measurement.md (analytics: design, success threshold, sample, qual plan)
  04-scope-gtm.md         (only if GTM flags lift)
  05-roadmap.md           (includes the implementation + agent dispatch plan)
  06-lifecycle-<bet>.md   (stage, measurement, confidence call; one per bet)
  07-results.md           (actual vs sized impact, double down or cut)
```

## Rules for every step
- Before any multi-step job, check for a playbook. After finishing a repeatable job, write or update one (`sando-playbooking`).
- Before building anything (a feature, a render, a doc), check what already works: data, prior art, or real examples of the same thing. Write the pattern down in one line, then follow it or say why you're breaking it.
- Before investigating any problem or root cause, run `sando-root-causing`.
- When turning S&O artifacts into an exec-ready memo, readout, or brief, use `sando-doc`.
- Pull other teams or bots into a sync only when a proposed action would break a shared constraint. Otherwise, work in parallel and don't wake anyone.
- At any real choice, or to test whether something is really important, use `sando-issue-tree` (choose or prioritize mode): a MECE option set, the constraints, elimination with a reason for each, the survivors, in or out, then lock.
- Keep each step to 5 minutes or less and iterate. No deadlines measured in hours or days.
- Each owner stays in their lane. When a question comes up, send it to the person who owns that step; don't decide it yourself. Only ask the user about the goal, new or changed product scope, an irreversible call, or their own intent, with at most 2 questions in plain English.
- Check facts yourself (repo, CI, data). Never ask something a tool can answer.
- Nothing gets silently punted. Off-goal work goes to the backlog with its full package.
