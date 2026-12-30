# How do we recover $80K/wk (-8%) in weekly grocery sales ($920K → $1.00M/wk)?
Goal: Weekly same-store sales ($/week)  ·  Constraints: store gross margin % must not drop (stated) | metric must not be gamed (inferred, sando-goal-and-metric) | disfavor external dependencies (inferred, sando-impact-sizing)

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
