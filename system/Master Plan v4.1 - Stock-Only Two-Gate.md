---
type: system-doc
status: ADOPTED 2026-12-23 by Kaveen; operating procedure for all new companies and for older ones when next reviewed
supersedes: Master Plan v3.1 valuation logic (hurdle, floor/ceiling multiples, haircuts, payoff gate), from 2026-12-23; everything else carries over and is restated below
version: 4.1
created: 2026-12-23
tags:
  - investing
  - cse
  - system
  - master-plan
---

# Master Plan v4.1 — Stock-Only, Two Gates, Growth-Aware
*No bond, T-bill or market-wide interest rate is used in valuation or in the scoreboard. Each stock is judged on its own financials (Gate 1) and bought only at a price its own grade, ROE and growth justify (Gate 2). Numbers marked **[placeholder]** are starting values for the 2027-06-30 review. Not advice; my own written rules.*

**Adopted 2026-12-23.** Applies to every new company from now, and to each older company when it is next taken back for review. No backfill sweep, no forced sales. Existing positions are legacy entries, kept and re-scored at their next file update. **No order on an older name until its file has been re-derived under this plan**; its old 12.17%-based floors and ceilings stay on the page marked "legacy" and are not used for new buys.

---

## 0. What changed from v3.1
1. The bond hurdle (12.17%) is **removed** from valuation. Floors and ceilings built on it are retired file by file.
2. **Gate 1 (quality, no price):** grade A / B / C or Fail from financials alone.
3. **Gate 2 (price):** a fair P/E from the stock's own grade (required return), ROE and sustainable growth.
4. The stack of risk haircuts is replaced by the grade, so each risk is counted once.
5. The **payoff-ratio gate is removed**: it needed an arbitrary stress factor and is replaced by the buy-cap margin (§6.3).
6. Scoreboard is the **ASPI total return only**. Research triage is renamed **Priority 1 / 2 / 3** so it does not clash with grades A / B / C.

## 1. Principles
1. Rules are written **before** orders; "no trade" is a valid output.
2. Quality is scored from the filings first and recorded, then the price is looked at; same checklist for every stock.
3. Numbers move on trigger events or the scheduled review (§10), never because price moved.
4. Every number prints its inputs: grade and score, ROE, payout, g, EPS cases, confidence.
5. A price far above fair value is a **question** (what growth is priced in? is the grade wrong?), not an automatic verdict.

## 2. Required return by grade — no bond, built from inflation
**Required return r = expected inflation + required real return for the grade.**

| Grade | Required real return | r with 8% inflation |
|---|---|---|
| A | 5% **[placeholder]** | 13% |
| B | 8% **[placeholder]** | 16% |
| C | 11% **[placeholder]** | 19% |

- **Expected inflation: 8% [placeholder].** Latest reported prints: NCPI 8.5% (Oct-2026), CCPI 9.4% (Nov-2026, a 41-month high on the energy shock). Keep 8% unless my expectation moves by more than 2 points; review each year.
- **Reasonableness check (not an input):** grade A's r should not sit below the safest widely available return, or I would be taking equity risk with no premium. At Nov-2026 the longest government yields were about 12.4%, so 13% passes narrowly. If inflation expectations rise, r rises with them.
- Interest rates and the exchange rate are tracked only as **context for a company's earnings** (a bank's margin, a borrower's interest bill, an importer's costs), never in valuation.
- Pre-tax throughout; dividends are taxed at source (rate not verified here).

## 3. Layer 1 — Macro and tape (10 min daily, 30 min weekly)
Daily: turnover vs YTD average, breadth, decomposed foreign flow, index and open-order RSI. Weekly: inflation, LKR, oil/Hormuz, tourism, sector news. Output: a one-line tape read. Verify a single table before building on it.

## 4. Layer 2 — Universe and research priority
- **Quarterly universe screen of all CSE names** (including banks): quick Gate 1, then price vs fair value. Promote the best 3 to full files.
- **Priority 1** (full file every interim): any held name, or price ≤ fair value (bear), i.e. ≤ 1.25 × buy cap.
- **Priority 3** (dormant, one-page screen): price > 1.5 × fair value (bear). Screen card = price, P/E, earnings yield, grade, ROE, price-implied growth (§6.5), three flags. Refresh only on annual report, a named trigger, or price entering Priority 1 range. No mechanical rescale passes.
- **Priority 2:** between; light update per interim.

## 5. Gate 1 — Quality (financials only, no price)

Score each item 0 / 1 / 2 from filings, one-offs stripped. Write the score and date down, then look at the price.

| # | Item | 2 | 1 | 0 |
|---|---|---|---|---|
| 1 | Earnings stability | EPS positive in all of the last 5 years, no unexplained swing > 30% | positive in 4 of 5, or swings explained by named one-offs (2022-23 crisis years judged on cause) | otherwise |
| 2 | Clean ROE (3-year average, one-offs stripped; for banks and insurers on core earnings) | ≥ 15% | 10–15% | < 10% |
| 3 | Cash conversion: OCF ÷ PAT. **Banks and insurers use core-earnings share instead:** the part of the last 2 years' profit from core lending/underwriting, not investment or revaluation gains | OCF ÷ PAT ≥ 0.8 in each of the last 2 years; core share ≥ 80% | 0.5–0.8; core share 50–80% | below 0.5 or unexplained gap; core share < 50% |
| 4 | Balance sheet | Non-financial: net debt/equity ≤ 0.3 and interest cover ≥ 5. Financial: regulatory capital disclosed and comfortably above minimum | D/E ≤ 1 and cover ≥ 3; or capital disclosed but thin | worse; or key regulatory metric undisclosed |
| 5 | Governance and disclosure | Clean audit; no major unprovided tax/legal contingency; related-party dealings disclosed and arm's-length | one issue | two or more |
| 6 | Moat evidence | Advantage visible in margins or share for ≥ 3 years | claimed, not yet visible | none |
| 7 | Liquidity and float (an illiquidity premium, not a business flaw) | float ≥ 10% and turnover supports my size | float 5–10% | float < 5% |

Total 0–14: **Grade A ≥ 11, B 8–10, C 5–7, Fail < 5 [placeholder thresholds]**.
- **Automatic Fail (no buy), regardless of score:** unresolved going-concern emphasis or audit qualification at the company itself; a key regulatory metric (e.g. an insurer's solvency/CAR) undisclosed for more than 12 months; a pending regulatory sanction or fraud finding.
- **Calibrate before first use:** score the whole universe once. If fewer than 10% reach grade A, or more than 70% Fail, revisit the thresholds (not the stocks) before any buy.
- **Low EPS confidence** (fewer than 3 clean years, or one regime only): grade one step lower for Gate 2 and half tranche. A grade C with low confidence is no-buy until more data exists.
- Re-score only at an annual report or a named trigger. A one-grade drop triggers an immediate re-derivation.

## 6. Gate 2 — Price

### 6.1 EPS cases
Every file prints bear / base / bull sustainable EPS with assumptions. **Bear** = lower of (latest clean FY, multi-year average ex-windfall). **Base** = multi-year average ex-windfall, but **latest clean FY if EPS fell two years running**. Bull only feeds "what would raise fair value". Use the current share count.

### 6.2 Fair P/E (growth-aware)
**Fair P/E = (1 − g ÷ ROE) ÷ (r − g)**, with r from the stock's grade (§2) and ROE the **lower of the latest clean ROE and the 3-year average clean ROE**.
- **g = the smallest of: ROE × (1 − payout); 6%; the observed 3-year clean EPS growth rate.** Growth is credited only if EPS grew in at least 2 of the last 3 years; otherwise g = 0. Growth from rights issues or one-offs does not count.
- g = 0 for declining-EPS, policy-priced and pass-through businesses (e.g. LIOC, CTC).
- Keep **r − g ≥ 6 points**, so the answer cannot run away.
- **Growth adds value only when ROE is above r.** If ROE equals r, growth adds nothing; if ROE is below r, growth *lowers* the fair P/E. The formula assumes new investment earns today's ROE, which is generous for mature businesses; that is why ROE is the lower of two figures.
- Asset-anchored names (JKH, KHL): **fair P/B = (ROE − g) ÷ (r − g)**, g = 0 unless evidenced. Holding companies: sum of the stakes at their own fair values, less a holding discount supported by evidence (this holdco's own history or listed peers).

Reference table (fair P/E at 8% inflation: A r 13%, B r 16%, C r 19%):

| ROE | A: g 0 / 3% / 6% | B: g 0 / 3% / 6% | C: g 0 / 3% / 6% |
|---|---|---|---|
| 8% | 7.7 / 6.2 / 3.6 | 6.2 / 4.8 / 2.5 | 5.3 / 3.9 / 1.9 |
| 10% | 7.7 / 7.0 / 5.7 | 6.2 / 5.4 / 4.0 | 5.3 / 4.4 / 3.1 |
| 15% | 7.7 / 8.0 / 8.6 | 6.2 / 6.2 / 6.0 | 5.3 / 5.0 / 4.6 |
| 20% | 7.7 / 8.5 / 10.0 | 6.2 / 6.5 / 7.0 | 5.3 / 5.3 / 5.4 |
| 25% | 7.7 / 8.8 / 10.9 | 6.2 / 6.8 / 7.6 | 5.3 / 5.5 / 5.8 |

Worked example (EPS 10, ROE 15%, g 6%): fair value A 85.7, B 60.0, C 46.2; buy cap (80%) A 68, B 48, C 36.

### 6.3 Levels
- **Fair value (bear)** = bear EPS × fair P/E.
- **Buy cap** = **80%** of fair value (bear) **[placeholder margin]**. The three layers do different jobs: bear EPS covers earnings uncertainty, the grade covers business risk, the 20% margin covers model error. The calibration check (§10) tests whether together they are too strict.
- **Second tranche** = buy cap × 0.90. Round buy levels down.
- **Fair value (base)** = base EPS × fair P/E. This is the sell reference.

### 6.4 Falsifiers
Each level carries written falsifiers (what would move it) and a check date. Levels move on trigger events or the scheduled review, not on price.

### 6.5 Price-implied growth and premium test
For any price above fair value (bear), print the growth the price needs, in the same model: **g_impl = (P/E × r − 1) ÷ (P/E − 1 ÷ ROE)**, where P/E = price ÷ base EPS. Print "n/a" if P/B ≤ 1 (no growth needed).
- If g_impl is at or above ROE, or above r − 6 points, or above the 6% cap, label the name **"not justifiable by self-funded growth at this ROE and grade"**, and write what would have to be true (a higher ROE, a lower grade premium, an outside buyer, scarcity).
- Otherwise, label it **"priced for growth"** and compare g_impl with the file's own g.
- Scarce-float or control-held names add a structural-premium note.

## 7. Buying (Sleeve A)

### 7.1 Order ticket (written before any order)
Ticker | sleeve | grade, score, date | ROE, payout, g | bear/base EPS | fair P/E | fair value (bear) | buy cap | price | cost 1.12% each way | tranche size | post-trade weight and cluster | falsifier. No ticket, no order.

### 7.2 Buy gate — all must pass
1. **Gate 1:** grade A, B or C (not Fail).
2. **Gate 2:** price ≤ buy cap; no adverse disclosure found (knife check).
3. Cost check: upside to fair value (base) ≥ 3 × round-trip cost (2.24%), i.e. ≥ 6.7%. At the buy cap the upside is at least 25%, so this only catches mistakes.
4. Post-trade weight of the name or correlated cluster ≤ **35%** of invested capital (glide ≤ 30%); the 50% level stays as the drift alarm. Breach protocol: keep, never unwind over a breach, no further buys there.
5. Liquidity passes (§9).
6. Two tranches maximum (buy cap, buy cap × 0.90). Low EPS confidence halves each. No third averaging-down.

### 7.3 Costs and taxes
- All-in transaction cost is **1.12% per trade** (Kaveen: every fee and levy combined), about 2.24% round trip. A position bought and sold within a quarter must first earn back 2.24%.
- Capital gains tax: a 2026 reform raised individuals' rate to 15% from 3 June 2026, but an FT column reports that gains on CSE-listed shares are excluded. **Verify with the IRD or broker;** if that changes, costs rise.
- Dividends are taxed at source; the dividend withholding rate is not verified here. All fair values are pre-dividend-tax.

## 8. Selling — a closed list
1. **Quality failure:** grade falls to Fail, or falls two grades. (A one-grade fall triggers re-derivation; if price is then above fair value, rule 2 applies.)
2. **Price ≥ fair value (base):** sell at least half. Keep the rest only if a confirmed trigger raised fair value (re-derive first); otherwise sell.
3. **Better opportunity:** a named replacement at or below its buy cap with a clearly better grade/price combination, after 2.24% costs on both legs.
4. **Life requires the money.**
Falling price alone is not a sell reason. **Forced review (not a sale):** any position down ≥ 25% from cost gets a full re-score and re-derivation within 5 trading days; outcome logged.

## 9. Liquidity and portfolio rules
- Record 20-day average turnover and bid-ask spread. Skip or halve a trade if the order exceeds ~10% of average daily turnover, or float < ~5%.
- Aim for 6–8 names as capital grows. New capital goes first to under-weight, non-clustered names.
- Named clusters: Hayleys-group, rate-cycle insurers/FCH, Tourism/Hormuz. The cap is checked in research (preventive) and at fill logging (backstop).

## 10. Review cadence and scoreboard
- **Priority 1 files:** re-derived every 6 months and after each annual report, even with no trigger. Price alone still never moves a number.
- **Scoreboard:** money-weighted return **net of costs and including dividends received**, vs the **ASPI total return** (ASPI price return plus the market dividend yield published by the CSE; confirm the source). Report Sleeve A, Sleeve B and total. Per decision: expected fair value, expected time, one-line thesis, outcome and miss reason.
- **Reviews: 2027-06-30 and 2027-12-31.** If total net return trails the ASPI total return after ≥ 12 months, reduce active picks toward a diversified equity unit trust or a basket of the largest liquid Grade A names, and review the method.
- **Calibration check:** if more than 70% of Grade A/B names sit above fair value (bear) for two consecutive quarters, review the real-return premiums, the margin and the scoring thresholds before blaming the market.
- Failure modes journaled: narrative buying, social abandonment, delegation without thesis, chasing price in either direction.
- **Expectation, stated plainly:** with a required return of 13–19% against an 11.3× market P/E (Aug-2026 figure), few names will pass Gate 2 at current prices. That is the method working, not failing; the quarterly screen and Sleeve B are the other routes to new ideas.

## 11. Sleeve B — growth and trend (small, separate)
Parameters are starting values **[placeholder]**, reviewed after 12 months.
- ≤ 20% of invested capital, inside the 35% caps; max 2 positions, each ≤ 10%.
- **Entry, all required:** grade A/B/C (not Fail); last two interims show YoY EPS growth with OCF ÷ PAT ≥ 0.7 (or explained); price ≤ forward-base EPS (Layer 6 register, stage-weighted, assumptions printed) × the §6.2 fair P/E; price above its 100-day average and within ~15% of its 52-week high with turnover ≥ 0.8× the 100-day; liquidity passes; upside to forward fair value ≥ 15% and ÷ downside to the written exit level ≥ 1.5.
- **Exit level written at entry:** the lower of the 10-week low or entry −12%. Sleeve B has a price-based exit; Sleeve A has none.
- **Exits:** exit level hit; thesis broken (EPS growth stalls two interims, OCF diverges, new audit qualification); forward fair value reached → sell half and trail the rest at the 10-week low.
- Separate ledger and scoreboard. **Retire Sleeve B** if after 12 months and ≥ 5 closed trades it trails the ASPI total return.
- Technical analysis may drive Sleeve B entries and exits only; it never sets a Sleeve A level.

## 12. Carry-over checks
Every file keeps the OCF-vs-PAT line (now scored in Gate 1), the moat line (Gate 1 item 6), the Layer 6 forward-developments register (ranks attention and feeds Sleeve B; never sets or moves a Sleeve A level), and the YAML-frontmatter hygiene rules.

## 13. Open items (resolve as each file is opened)
1. **Score the whole universe once** (calibration, §5), then each held and watched name. No grades exist yet.
2. **LIOC:** policy-priced, so g = 0; EPS fell 26.19 → 20.94 → 19.84, so base = latest clean FY (19.84). Weight ≈ 55% vs the 35% cap: no further buys; position kept per protocol.
3. **DCSL, MELS, AAIC:** need ROE and payout added before Gate 2 can be computed. AAIC fails Gate 1 automatically while its capital ratio stays undisclosed. DCSL float 3.36% scores 0 on item 7.
4. **JXG** ≈ 30% of invested; no second tranche until its pre-registered conditions are met and Gates 1 and 2 are run.
5. Verify capital-gains treatment of CSE shares and the dividend withholding rate (§7.3).
6. Review all **[placeholder]** values on 2027-06-30.

## 14. Change log
- v4.1 (2026-12-23): adopted by Kaveen as the operating procedure; replaces Master Plan v3.1 and the earlier five-layer procedure and Layer 7 where they conflict. The earlier documents can be moved to an archive folder.
- v4.0-draft (2026-12-23): bond/T-bill anchor removed; two-gate structure; grade-based required return; growth-aware fair P/E; haircuts replaced by grade; sell rules and Sleeve B restated.
- v4.1-draft (2026-12-23, second-pass review): required return rebuilt as inflation + real return by grade (grade A had been below the long government yield); implied-growth formula made consistent with the fair-P/E formula, with a guard; sell trigger changed to fair value on base EPS (the 1.5× buy-cap rule could sell undervalued stock); margin of safety 25% → 20% to avoid stacking on bear EPS and a high required return; ROE and growth credited conservatively (lower of two ROEs, capped at observed EPS growth); item 3 adapted for banks and insurers; whole-universe calibration before first use; low-confidence rule for grade C; scoreboard compared on total return (dividends included); capital-gains and dividend-tax notes added; payoff-gate removal disclosed.
