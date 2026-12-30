---
name: sando-doc
description: "Write crisp, scannable, exec-ready memos, readouts, and one-pagers from S&O artifacts or raw findings using locked Markdown and HTML templates (1 font, Google Docs charcoal/grey + muted green palette, takeaway title, TL;DR box, 1-2 page body + appendix)."
---
# sando: executive doc writing

Turn S&O packages or raw findings into crisp, scannable, exec-ready documents. Start from the locked template — never freehand new layouts, fonts, or color palettes.

## Templates (start here)
- **Markdown (repo, wiki, PR, or chat handoff):** copy and fill [references/exec-doc.md](references/exec-doc.md).
- **Standalone HTML / print-to-PDF:** copy and fill [references/exec-doc.html](references/exec-doc.html). Do not edit the `:root` palette, typography tokens, or print rules.

## Structure: one fixed top half + one body shape
Every doc shares the same above-the-fold header, then picks **one** body shape (delete the other two from the template).

### Fixed top half (required)
1. **Takeaway title:** state the call or finding, never a topic label (*"Recover $52K/wk in grocery sales via restock timing and express lanes"*, not *"Q3 Sales Update"*).
2. **Metadata line:** `Owner · Status (Draft | Review | Locked) · Date · Ask`.
3. **TL;DR box (3–5 lines max):** **Call**, **Why** (1–2 load-bearing numbers), **Next step + owner**. An executive who stops after 20 seconds gets 100% of the message.

### Body (pick one; target 1 page, hard cap 2 pages)
- **Decision memo:** Context (≤3 lines) → Options & tradeoffs table → Recommendation → Risks & mitigations → Next steps.
- **Readout / update:** Metric vs. goal scorecard → What moved & why → What's off-track & fix → Decisions needed.
- **Brief / one-pager:** Problem → Evidence → Bet / plan → Success metric & guardrails.

### Appendix (optional, below a divider)
Raw tables, sizing math, queries, and backing links (`01-goal-and-metric.md`, `03-impact-sizing.md`, `04-scope-*.md`, `issue-tree.md`). Keep the main body ≤2 pages.

## Visual restraint (HTML / styled docs)
- **Typography:** 1 sans-serif font family, tabular numerals in tables, monospace only for code/IDs. Max 4 type sizes (Title, H2, Body, Meta). No H4+ nesting.
- **Palette (Google Docs charcoal/grey + muted green):** primary ink `#202124`, secondary `#5F6368`, borders `#DADCE0`, soft fills `#F8F9FA`, single structural accent `#137333` (deep forest green) for links, TL;DR left bar, and section kickers.
- **Status indicators:** tiny muted pills (`On Track` / `At Risk` / `Blocked`) inside status table cells only — never full-row fills or colored section banners.
- **Zero decoration:** single reading column (~720px), generous whitespace, no gradients, no drop shadows, no emojis, no decorative icons, print-clean page breaks.

## Writing rules
- **BLUF / Pyramid Principle:** every section heading or lead sentence states the takeaway, not a category label (*"Option B cuts lift in half with zero external dependencies"*, not *"Option B Analysis"*).
- **3-line paragraph cap:** break anything longer into bullets with **bold lead-ins** (`**No external dependencies:** ...`) or a table.
- **Tables over prose** for 3+ parallel items: max 5 columns, short cells, right-aligned numbers, bold the winning or summary row.
- **Plain, concrete English:** active voice, exact numbers with baselines, units, and dates (`50 bps`, `3 of 12`, `Dec 30`). Cut filler (*"in order to"*, *"it is worth noting"*, *"leverage"*, *"robust"*, *"holistic"*).
- **Link, don't paste:** link to backing S&O docs, PRs, or queries instead of pasting raw math or logs inline.
- **Never invent numbers:** mark assumptions explicitly (`assumed`) and cite sources for every measured number.

## Pre-ship strip test (mandatory final pass)
Before delivering the doc, check all 5:
1. **20-second scan:** reading only Title, TL;DR, headings, and bold lead-ins makes the call unmistakable.
2. **Cut 20%:** delete every sentence that neither changes the decision nor proves a claim.
3. **Token check:** 1 font family, charcoal/grey + muted green only, zero emojis/gradients/shadows.
4. **Accountability:** every number has a source or `assumed` tag; every action has an owner and next step.
5. **Length:** main body fits in 1–2 pages; detail pushed to Appendix.

## Antipatterns
- Topic-only titles or burying the recommendation at the bottom.
- Walls of prose longer than 3 lines per paragraph.
- Rainbow callouts, multiple accent colors, gradients, shadows, or emoji headings.
- Overriding the template CSS or inventing bespoke card layouts.
- Mixing status green with structural banners so everything looks "On Track."
- Pasting raw sizing math or logs into the main body instead of linking or moving them to the Appendix.
