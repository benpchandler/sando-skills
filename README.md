# sando-skills

**Operator-grade Strategy & Operations (S&O) rebuilt as 13 portable agent skills for AI-speed product loops.**

Most AI product skills generate bloated PRDs and generic strategy prose. `sando` encodes concrete operator mechanics: MECE issue trees that cross out eliminated options in place, impact sizing with documented haircuts, dependency-free top-3 bets, golden-cohort ops tests (never scaling manual ops), `n=1` measurement designs, cheapest-falsification-first root-causing, and locked-token executive memos.

Steps are sized for **5-minute AI-speed iteration loops**, not two-week sprint ceremonies. Works with **Claude Code, Codex, Pi, Cursor, Antigravity**, or any agent that reads `SKILL.md`.

![The S&O Product Loop](assets/sando-loop.svg)

---

## Start with one skill

You don't need to adopt the full 10-step loop on day one. Three skills deliver immediate value standalone:

- **[`sando-root-causing`](skills/sando-root-causing/SKILL.md)** — Run before debugging any bug, stalled metric, or agent failure: MECE cause tree, check measurement first, cheapest falsification before favorite theories, trace to first point of failure, shift the fix left.
- **[`sando-issue-tree`](skills/sando-issue-tree/SKILL.md)** — One living MECE tree per question in two modes: **Choose** (cross out failed options with `(stated)` / `(inferred)` constraint reasons) and **Prioritize** (separate guaranteed `WILL HAPPEN` from `COULD HAPPEN` across un-averaged axes).
- **[`sando-doc`](skills/sando-doc/SKILL.md)** — Turn raw findings or S&O packages into crisp 1–2 page executive memos using locked [Markdown](skills/sando-doc/references/exec-doc.md) and [HTML](skills/sando-doc/references/exec-doc.html) templates (1 font, charcoal/grey + muted green palette, takeaway title, TL;DR box, 5-point strip test).

---

## Install

### Cursor / Claude Code Plugin Marketplace

This repo includes `.cursor-plugin/` and `.claude-plugin/` marketplace manifests. Add `benpchandler/sando-skills` as a plugin marketplace in Cursor or Claude Code and install the `sando` plugin.

### Using the `skills` CLI

```sh
npx skills add benpchandler/sando-skills
```

### Clone & symlink (zero dependencies)

```sh
git clone https://github.com/benpchandler/sando-skills.git ~/sando-skills

# Claude Code
for s in ~/sando-skills/skills/sando*; do ln -sfn "$s" ~/.claude/skills/"$(basename "$s")"; done

# Codex / shared agents (~/.agents/skills)
for s in ~/sando-skills/skills/sando*; do ln -sfn "$s" ~/.agents/skills/"$(basename "$s")"; done

# Pi
for s in ~/sando-skills/skills/sando*; do ln -sfn "$s" ~/.pi/agent/skills/"$(basename "$s")"; done

# Antigravity (global)
for s in ~/sando-skills/skills/sando*; do ln -sfn "$s" ~/.gemini/config/skills/"$(basename "$s")"; done
```

---

## All 13 skills

### The S&O Loop

| Step | Skill | Purpose | Output |
| --- | --- | --- | --- |
| Orchestrator | [`sando`](skills/sando/SKILL.md) | Routes any product, prioritization, or roadmap question through the loop | Package directory |
| Step 0 | [`sando-triage`](skills/sando-triage/SKILL.md) | Turn a brain dump into 5–10 ranked, tracked tasks with owner and check | Tracked task list |
| Steps 1–2 | [`sando-goal-and-metric`](skills/sando-goal-and-metric/SKILL.md) | One-sentence goal, one on-demand metric, guardrails, KR backlog gate | `01-goal-and-metric.md` |
| Step 3 | [`sando-hypotheses`](skills/sando-hypotheses/SKILL.md) | Data-grounded hypotheses decomposed to testable bets + tradeoffs | `02-hypotheses.md` |
| Step 4 | [`sando-impact-sizing`](skills/sando-impact-sizing/SKILL.md) | Extrapolated test data or chain ratios, haircuts, walk to goal, top 3 bets | `03-impact-sizing.md` |
| Step 5 | [`sando-scoping`](skills/sando-scoping/SKILL.md) | Eng lift (S/M/L rubric), design lift, GTM lift, measurement plan (`n=1` to A/B) | `04-scope-*.md` |
| Step 6 | [`sando-roadmap`](skills/sando-roadmap/SKILL.md) | Align roadmap on impact, lift, and capacity + agent dispatch plan | `05-roadmap.md` |
| Steps 7–8 | [`sando-product-lifecycle`](skills/sando-product-lifecycle/SKILL.md) | Golden-cohort ops test → confidence → productize → scale + affordability check | `06-lifecycle-<bet>.md` |
| Step 9 | [`sando-measure-and-iterate`](skills/sando-measure-and-iterate/SKILL.md) | Daily read, isolate effect, actual vs. sized review, double down or cut | `07-results.md` |

### Cross-Cutting Skills (call at any step, or standalone)

| Skill | Purpose |
| --- | --- |
| [`sando-issue-tree`](skills/sando-issue-tree/SKILL.md) | Layered MECE issue tree (`choose` and `prioritize` modes; `WILL` vs. `COULD`) |
| [`sando-root-causing`](skills/sando-root-causing/SKILL.md) | MECE cause tree, cheapest falsification first, trace to first failure, shift fixes left |
| [`sando-playbooking`](skills/sando-playbooking/SKILL.md) | Check for a playbook before starting; capture what actually worked after finishing |
| [`sando-doc`](skills/sando-doc/SKILL.md) | Exec-ready memos, readouts, and one-pagers with locked Markdown + HTML templates |

---

## Worked examples

### 1. Full S&O loop — fictional grocery chain ([`examples/grocery-sales-drop/`](examples/grocery-sales-drop/))
End-to-end package for a pretend 12-store grocery chain (*Cedar Market*) recovering an $80K/wk (-8%) sales drop:

- [`01-goal-and-metric.md`](examples/grocery-sales-drop/01-goal-and-metric.md) — goal, on-demand metric, guardrails, and off-goal backlog
- [`issue-tree.md`](examples/grocery-sales-drop/issue-tree.md) — layered MECE tree with crossed-out cuts (`(stated)` and `(inferred)`)
- [`03-impact-sizing.md`](examples/grocery-sales-drop/03-impact-sizing.md) — Method A vs. Method B sizing, documented haircuts, and walk to goal
- [`exec-memo.html`](examples/grocery-sales-drop/exec-memo.html) — executive decision memo rendered from `sando-doc`

<p align="center">
  <img src="assets/exec-memo-preview.png" alt="Rendered sando-doc executive memo example" width="680">
</p>

### 2. Engineering root-causing — before vs. after ([`examples/agent-root-cause/`](examples/agent-root-cause/root-cause.md))
Shows why coding agents waste turns patching symptoms (`sleep()` + retries) vs. running `sando-root-causing` (MECE cause tree, cheapest falsification first, tracing `||` port coercion to the first failure, and shifting a structural test left).

---

## Vendoring into your own harness

Every skill under `skills/` is self-contained with zero external runtime dependencies or repo-specific paths. You can vendor `skills/sando*` at a pinned commit into your own agent harness or monorepo and refresh from upstream as needed.

## License

[MIT](LICENSE)
