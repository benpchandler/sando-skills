# Impact Sizing & Walk to Goal: Recover $80K/wk in Grocery Sales

**Owner:** S&O (inputs from Analytics + Operations) · **Tree:** [issue-tree.md](issue-tree.md) · **Example:** Fictional 12-store grocery chain (*Cedar Market*)

## Hypothesis sizing table

| Hypothesis | Sized impact | Method | Inputs & sources | Haircut | External deps | Time to signal | Top 3 | Committed | Why |
| --- | ---: | :---: | --- | --- | --- | --- | :---: | :---: | --- |
| <a id="bet-1-evening-restock"></a>**1. Move evening restock shift 2 hours earlier at 3 outlier stores** | **+$24K/wk** | A (hourly POS baseline) | 3 stores = $32K/wk of drop; 75% happens 5–8 PM when produce/deli cases empty (measured); -$2K labor vs. +$7K gross margin | 0% (narrow, measured 3-store cohort) | None (internal staffing) | 1 week | Yes | **Yes** | Fast, measured, margin-accretive (+$5K/wk net) |
| <a id="bet-2-express-checkout"></a>**2. Productize 5–7 PM express checkout across all 12 stores** | **+$28K/wk** | A (ops test extrapolated) | Golden-store handheld line-busting ops test lifted weekly sales **+4%** (~$40K/wk across 12 stores, measured) | **30%** *(assumed: fidelity drop outside golden store + novelty fade)* | None (existing POS lanes) | 2 weeks | Yes | **Yes** | Largest proven test lift; dependency-free runway |
| <a id="bet-3-loyalty-sms"></a>**3. Expand weekend loyalty SMS offers to weekday shoppers** | **~+$15K/wk** *(sizing only)* | B (chain ratio) | +3% lift in 2-store weekend pilot *(measured)*; loyalty members = 50% of weekday revenue *(assumed)* | Not yet tested on weekdays | None (existing SMS tool) | 1 week (ops test) | Yes | **Stage 1 test only** | Chain ratio justifies a golden-store test before committing |
| **4. Renegotiate earlier regional distributor deliveries** | +$24K/wk | B (estimate) | Same 3 stores as Bet 1 | 50% *(assumed compliance)* | High (carrier contracts) | 6+ weeks | No | No | Dominated by Bet 1; heavy external dependency |

## Walk to goal ($920K/wk → $1.00M/wk, +$80K/wk)

| Step | Weekly sales | Contribution | Notes |
| --- | ---: | ---: | --- |
| Baseline | $920K | — | Measured weekly POS baseline |
| Bet 1 — Earlier evening restock at 3 outlier stores (committed) | $944K | +$24K | Measured 5–8 PM stockout recovery; +$5K/wk net margin |
| Bet 2 — 5–7 PM express checkout across 12 stores (committed) | $972K | +$28K | +$40K ops test with 30% scale haircut |
| **Committed subtotal** | **$972K** | **+$52K** | **$28K/wk remaining gap to goal** |
| Bet 3 — Weekday loyalty SMS offers (uncommitted; Stage 1 test) | *TBD* | *(~+$15K chain ratio)* | Run golden-store test first; re-size with Method A before committing |

*Rule: never commit to a Method B chain-ratio number. Run Bet 3's Stage 1 test, extrapolate with a documented haircut, and append a dated re-sizing note here without overwriting this table.*
