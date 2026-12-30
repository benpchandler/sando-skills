# Goal & Metric: Recover Cedar Market's Weekly Sales Drop

**Owner:** Leadership + Analytics · **Status:** Locked · **Example:** Fictional 12-store grocery chain (*Cedar Market*)

## Goal
Recover Cedar Market's weekly same-store sales from **$920K/wk** back to **$1.00M/wk** (**+$80K/wk**, or +8.7%) without lowering store gross margin percentage.

## Primary metric
- **Definition:** Total net grocery sales across all 12 stores per calendar week, excluding gift-card loads (`SUM(net_register_sales)`).
- **Source:** Saved daily query `analytics.pos_sales_weekly` *(illustrative)*.
- **Baseline:** `$920K/wk` (down from `$1.00M/wk` prior quarter)
- **Target:** `$1.00M/wk` (**+$80K/wk**)
- **Data owner:** Analytics

## On-demand data readiness
- Store-by-hour POS transaction totals and department sales are live and queryable on demand.
- Missing cut: door-counter foot traffic benchmarked against neighborhood retail foot traffic (needed to size branch `2` in [issue-tree.md](issue-tree.md)).

## Guardrails
1. **Store gross margin %** must not drop below baseline (stated hard constraint).
2. **Metric integrity:** no accounting reclassifications (such as counting gift-card reloads as merchandise sales) to inflate the headline number.

## Backlog (off-goal right now)
- *Redesign the weekly print flyer layout* — improves brand look, not sized to move weekly store sales right now; packaged and parked in backlog.
