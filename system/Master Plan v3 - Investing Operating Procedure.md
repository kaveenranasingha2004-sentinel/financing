---
type: system-doc
supersedes: "five_layer_system_procedure.md (v2.0)", "Layer 7 - Strategy Amendments v2.md"; amends Layer 3a, Layer 4, Layer 4a, Layer 6, Portfolio Concentration Tracker
version: 3.1
created: 2026-12-19
tags:
  - investing
  - cse
  - system
  - master-plan
---

# Master Plan v3 — Investing Operating Procedure
*One document. Two sleeves: **Sleeve A (value)** is the existing floor/ceiling system, corrected. **Sleeve B (growth/trend)** is new, small, and separately scored. Nothing here is advice; it is my own written rules.*

**Retrofit rule:** applies to every new file now and to each existing file when next opened. No backfill sweep, no forced sales. Existing positions are "legacy entries" reviewed under these rules at their next file update.

---

## 0. Principles
1. Rules are written **before** orders. "No trade" is a valid output and always has a benchmark (§10).
2. Numbers move on **trigger events or the scheduled review (§4.5)** — never because price moved.
3. Every number shows its inputs: hurdle, EPS basis, growth term, haircuts, confidence.
4. Value and trend are different bets. They are kept in separate sleeves with separate ledgers.
5. A premium to ceiling is first a *question* (is the method wrong, or the market?) before it is a verdict.

## 1. One hurdle definition (fixes a Layer 1 / Layer 4 conflict)
- **Valuation hurdle y** = long T-bond yield (2037A). Provisional 12.17% (neutral P/E 8.22×).
- **Cash benchmark** = 12-month T-bill yield, and what I can actually earn after tax on idle cash. Used for the scorecard and the "no trade" comparison, **not** for valuation.
- **Update rule:** a CBSL secondary-market quote is enough. Re-derive files only when y has moved **≥50bp** from the level a file was derived on. A primary 2037A auction confirms when one occurs, but its absence does not freeze the hurdle.
- Confirm current tax rates on dividends/gains before relying on after-tax yields.
- **Check 2026-12-20 (CBSL weekly of 13-Nov-2026, a stored copy, so a month old):** 2037A at 12.52% buying / 12.28% selling (mid ≈ 12.40%), +23bp vs 12.17%, inside the 50bp band, so no re-derivation yet. 364-day T-bill ≈ 9.3-9.4%. Market P/E ≈ 11.3× (SEC figure, Aug-2026); ASPI 22,024 on 13-Nov, up from ≈ 20,185 in mid-October. December readings not yet verified.

## 2. Layer 1 — Macro (10 min daily, 30 min weekly)
Four daily fields: turnover vs YTD average, breadth, **decomposed** foreign flow, RSI on index and on any name with an open order. Weekly: yields, inflation, LKR, oil/Hormuz, tourism. Verify any single table before building on it. Output: y, a one-line tape read, and the market E/Y vs y.

## 3. Layer 2 — Sector and universe
- One sector per research cycle, with a causal chain, a shortlist and a binding anti-list (unchanged).
- **Universe screen (new):** each quarter screen *all* CSE names (not just the research queue) on e/y vs y, ROE, debt, OCF vs PAT, turnover. Promote the best 3 to Tier C/A review. Include sectors not yet covered (banks). The research order must not be an accident of which company came next.

## 4. Layer 3 — Company research

### 4.1 Triage (cuts effort to what can become a trade)
- **Tier A** (full file every interim): any held name, or price ≤ 1.25 × floor.
- **Tier B** (dormant — one-page screen): price > 1.5 × ceiling. Screen = price, market-implied EPS (price × y), e/y vs y, premium to ceiling, OCF vs PAT, three flags. Refresh only on: annual report, y move ≥50bp, price entering Tier A range, a named trigger. **No mechanical rescales.**
- **Tier C** (between): light update per interim.
- Provisional first assignment (confirm against current prices): Tier A = LIOC, JXG, JKH, KHL, AAIC; Tier B candidates = ALUM, SERV, MGT, HAYC, SINS, DCSL, HAYL.

### 4.2 Every file contains
Thesis in one sentence; named trigger events; OCF-vs-PAT line; moat line (claim vs evidence) (Layer 3a); the 3-case EPS table (§5.2); the EPS **confidence label** (§5.3); liquidity line (§6.5).

### 4.3 Earnings quality
Strip one-offs and market-linked items; decompose; check accounting-standard lifespan; use the **current** share count.

### 4.4 Premium test
Any price above ceiling carries a **market-implied EPS** line (price × y) and a one-line explanation from Layer 6 (is the implied EPS reachable from the forward register?). Unexplained premiums are logged, not assumed to be "group premium".
**Price-implied growth (new in v3.1):** also print g_impl = y − payout × (base EPS ÷ price) and set it beside the file's sustainable g (§5.1). If g_impl ≤ g_sust, the price is inside the ceiling's own logic. If g_impl is above g_sust or above the 6% cap, label the name **"priced for growth it cannot self-fund"**, not "overvalued" (the market may be right about growth; the file must say what would have to be true). Scarce-float or control-held names add a structural-premium note (e.g. DCSL float 3.36%).

### 4.5 Scheduled review (fixes "stale because no trigger")
Every Tier A file is re-derived at least every **6 months** and after each annual report, even if no trigger fired. The discipline "price alone never moves a number" stays; the clock now does.

## 5. Layer 4 — Valuation (Sleeve A)

### 5.1 Floor and ceiling
- **Floor multiple** = (1/y) × retention after listed risk haircuts. Floor = **bear EPS** × floor multiple.
- **Ceiling multiple** = payout ÷ (y − g), with **g = clean ROE × retention (1 − payout), capped at 6%** (about inflation less 2 points). Full-payout firms, and declining-EPS, policy-priced or pass-through names (LIOC, CTC), get g = 0, which gives the old 8.22×. Ceiling = **base EPS** × ceiling multiple. Each file prints ROE, payout and g. *(v3.1: replaces the "g ≤ 3% if evidenced" rule, which had no basis in the business's own reinvestment.)*
- Reference at y = 12.17%: payout 100% (g 0) → 8.22×; ROE 15%, payout 60% (g 6%) → 9.7×; ROE 20%, payout 80% (g 4%) → 9.8×; ROE 10%, payout 60% (g 4%) → 7.3×. Reinvested earnings add value only when ROE exceeds y; the cap stops a growth story running the ceiling away. Typical effect: ceilings of roughly 7-10×, a modest rise.
- **Haircuts:** every haircut names its evidence and may not repeat a risk already inside the bear EPS or the 0.75 stress in §6.2 (no double counting between bear EPS, retention and stress).
- Second tranche = floor × 0.90. Round floors and ceilings down.
- Asset-anchored names (JKH, KHL) use P/B with ROE context; holdcos use SOTP with a double-count check.

### 5.2 Three EPS cases
Every file prints **bear / base / bull** sustainable EPS with assumptions.
- Bear = the lower of (latest clean FY, multi-year average ex-windfall).
- Base = multi-year average ex-windfall; **if EPS fell two years running, base = latest clean FY.**
- Bull feeds only "what would raise the ceiling".
- Base-EPS floor is the **upper floor edge**: a research-priority flag only. Buys stay at or below the floor.

### 5.3 EPS confidence label
- Low: fewer than 3 clean years or a single regime. Medium: 3-4 years. High: 5+ years across a cycle.
- **Low** confidence: add ≥10% extra haircut to the floor multiple and halve the tranche size (§6.2).

### 5.4 Falsifiers
Numbers carry written falsifiers (what moves them). Second tranche, rounding and trigger rules unchanged.

## 6. Layer 5 — Decisions (Sleeve A)

### 6.1 Order ticket (written before any order)
Ticker | sleeve | price | floor | ceiling | bear/base EPS | upside | downside (§6.2) | payoff ratio | round-trip cost | tranche size | cluster/weight after trade | falsifier | date. No ticket, no order.

### 6.2 Buy gate — all must pass
1. Price ≤ floor, and no adverse disclosure found (knife check).
2. **Payoff:** upside (ceiling − price) ÷ downside (price − bear value) ≥ 2, where bear value = bear EPS × floor multiple × 0.75.
3. Upside ≥ **3×** estimated round-trip cost, and order ≥ the minimum size (§6.6).
4. Post-trade weight of the name or correlated cluster ≤ **35%** of total invested capital (glide target ≤ 30%; the 50% level stays as the drift alarm). Breach protocol unchanged: keep, never unwind over a breach, no further buys there.
5. Liquidity passes (§6.5).
6. Sizing by payoff: ratio 2–3 → half a tranche; > 3 → full tranche; low EPS confidence → halve again. Max two tranches per name (floor, floor −10%); no third averaging-down.

### 6.3 Sell rules — a closed list
1. **Thesis broken** by a named trigger.
2. **Ceiling reached → sell at least half.** Hold the rest only if a ceiling-raising trigger has been confirmed; re-derive first.
3. **Better opportunity:** a named replacement at/below its floor whose payoff ratio ≥ 1.5× that of the position, after costs.
4. **Life requires the money.**
Price falling alone is not a sell reason.

### 6.4 Forced review (not a sale)
Any position down ≥25% from cost triggers a full thesis re-run within 5 trading days. Outcome is logged: thesis intact (hold/buy per rules) or broken (sell). This replaces the old silence between "no stop-loss" and "do nothing".

### 6.5 Liquidity
Record 20-day average turnover and bid-ask spread. Skip or halve a trade if the order exceeds ~10% of average daily turnover, or the free float is below ~5% (e.g., DCSL 3.36%). Exit liquidity matters at least as much as entry.

### 6.6 Costs and minimum size
**All-in transaction cost = 1.12% per trade (Kaveen, 2026-12-19; matches the LIOC fill, 131.50 → 132.97 avg cost). Round trip ≈ 2.24%.** Used in every order ticket and payoff gate: upside must be ≥ 3× round-trip cost, i.e. ≥ ~6.7% to the ceiling (Sleeve B: ≥ 15% upside already clears it). Because the cost is proportional, order size does not change the percentage, so no minimum-size rule is needed (confirmed: 1.12% is every fee and tax combined; no fixed minimum fee per order). Fewer, larger-conviction trades still beat many small ones, and no churning: a position bought and sold within a quarter must clear the ~2.24% before any gain. *(Confirmed by Kaveen 2026-12-19: 1.12% is per trade.)*

### 6.7 Portfolio rules
Aim for 6–8 names as capital grows. New capital goes first to under-weight, non-clustered names. Named clusters: Hayleys-group, rate-cycle insurers/FCH, Tourism/Hormuz. The cap is checked in research when a clustered name nears its floor (preventive) and at fill logging (backstop).

## 7. Layer 6 — Forward developments and pattern overlay (unchanged)
Forward register (stage weights 25/50/75/100%, low/base/high EPS, falsifier, check date) and pattern register (competing explanation + pre-registered falsifier). It ranks attention and feeds Sleeve B's forward EPS. It may never set or move a Sleeve A floor, second tranche or ceiling.

## 8. Layer 8 — Sleeve B: growth and trend (new)
*Purpose: allow buying stocks that are rising for real business reasons, without abandoning evidence. All numbers below are **starting values**, reviewed after 12 months.*

- **Capital:** ≤ 20% of total invested, counted inside the §6.2 weight/cluster caps. Max 2 positions at first, each ≤ 10% of total invested.
- **Entry — all required:**
  1. **Evidence:** last two interims show YoY EPS growth, OCF vs PAT ≥ 0.7 (or explained), no unresolved audit qualification.
  2. **Forward value:** price ≤ forward-base EPS (Layer 6, stage-weighted, assumptions printed) × the §5.1 ceiling multiple (payout ÷ (y − g)). This is a *forward ceiling*, not the Sleeve A ceiling.
  3. **Trend:** price above its 100-day average and within ~15% of its 52-week high; 20-day average turnover ≥ 0.8× the 100-day.
  4. **Liquidity** passes (§6.5); round-trip cost and minimum size pass (§6.6).
  5. **Payoff:** upside to forward ceiling ÷ downside to the written exit level ≥ 1.5, and upside ≥ 15%.
- **Exit level written at entry:** the lower of the 10-week low or entry −12%. *Deliberate amendment:* Sleeve B has a price-based exit; Sleeve A still has none.
- **Exits:** exit level hit; or thesis broken (EPS growth stalls two interims running, OCF diverges, new audit qualification); or forward ceiling reached → sell half, trail the rest at the 10-week low.
- **Separate ledger** and separate scorecard. Compare against Sleeve A and T-bills. **Retire Sleeve B** if after 12 months and ≥ 5 closed trades its net return trails the T-bill rate.
- **Layer 4a amended:** technical inputs may generate Sleeve B entries/exits only. They still may never create or move a Sleeve A floor.
- **Honest limits:** momentum can buy what is already expensive; at small size, costs and thin trading can erase the edge; results on the CSE are untested here. That is why it is small and separately scored.

## 9. Layer 3a/4a carry-over
OCF-vs-PAT and moat checks stay (one line each). TA stays a cross-check for Sleeve A: volume/momentum sharpen the daily read, support/resistance may corroborate a ceiling and place limit orders inside an already-approved zone, volatility tightens sizing.

## 10. Scorecard and review cadence
- Log money-weighted return **net of costs** vs (i) 12-month T-bill yield and (ii) ASPI price return, for Sleeve A, Sleeve B and total.
- Per decision: expected ceiling/target, expected time, one-line thesis; at exit: outcome and miss reason (calibration log).
- **Method calibration:** if > 70% of the tracked universe sits above its ceiling for two consecutive quarters, review g, y and the EPS basis *before* blaming the market. The Hayleys-premium hypothesis stays open until this test and the §4.4 line are run.
- **Reviews: 2027-06-30 and 2027-12-31.** If total net return trails both T-bills and ASPI after ≥12 months, cut active stock allocation and move the baseline to T-bills or a unit trust.
- Journal failure modes to guard against: narrative buying, social abandonment, delegation without thesis, **chasing price (either direction)**.

## 11. Standing warnings
Cash at a limit order is a position. Two-day horizons are noise plus cost. A floor is never a stop-loss, and a Sleeve B exit level is never a Sleeve A floor. If red or green makes me want to act while the written rules say hold, that is mood, not information.

## 12. Known open items (resolve when each file is next opened)
1. **LIOC:** EPS fell 26.19 → 20.94 → 19.84 but 22.30 was used. At 6.01× the latest-year floor ≈ 119; the 22.30 basis gives ≈ 134; the filed 136 seems to carry the old 6.11×. First tranche 131.50 is above the new floor; payoff ratio ≈ 1.3. Second tranche stays paused; position kept per protocol. Weight ~55% vs 35% cap.
2. **MGT vs LIOC** EPS-basis inconsistency — resolved by §5.2.
3. **JXG** ~30% weight: ~5 points of room under the 35% cap; no second tranche until the pre-registered conditions are met.
4. Confirm the Tier assignments (§4.1), and review Sleeve B starting values after 12 months.

## 13. Change log
- v3.1 (2026-12-20): after the newest files (DCSL, MELS) again sat far above ceiling: ceiling now payout ÷ (y − g) with g = ROE × retention capped at 6% (replaces the 3% rule); price-implied growth line and "priced for growth" label in §4.4; no double-counted haircuts; hurdle re-checked (2037A mid ≈ 12.40%, no re-derivation). Floors, the buy gate, caps and Sleeve B unchanged.
- v3.0 (2026-12-19): consolidated; added single hurdle definition, update rule, scheduled review, EPS confidence label, order ticket, sizing by payoff, closed sell list refinements (partial sell at ceiling, replacement test), forced review, liquidity check, universe screen, Sleeve B; kept all Layer 7 amendments (growth-aware ceiling, 3 EPS cases, payoff gate, 35% cap, triage, scorecard, cost floor).
