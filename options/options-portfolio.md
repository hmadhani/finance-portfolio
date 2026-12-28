# Options Paper Portfolio — $50K (Lt. Cmdr. Data)

IMPORTANT: This is a paper/model options portfolio for learning and evaluation
only, tracked with public, delayed market data (no personal financial context).
It does not constitute investment advice or a recommendation to buy or sell any
security or option. Options involve significant risk and are not suitable for
all investors; see the OCC's "Characteristics and Risks of Standardized Options".

Rules: `options/investor-profile.md` · Teaching: `options/learning-ledger.md` ·
Machine state: `options/data/positions.json`

## Header

| Field | Value |
|---|---|
| Inception | 2026-10-01 (BXM/PUT/VIX base levels set 2026-10-02: BXM 2564.68, PUT 3681.24, VIX 15.65) |
| Cycle # | 60 |
| NAV | $49,204.06 (degraded — marks carried from 2026-11-19) |
| Cash | $49,351.06 |
| Collateral / max loss reserved | $4,254.61 |
| Capital at risk (sum of max losses) | $4,254.61 (8.7% NAV) |
| Net delta (share-equivalents) | +21.48 |
| Net theta ($/day) | +31.48 |
| Net vega ($/IV point) | +11.67 |
| Return since inception | -1.59% |
| BXM since inception | -3.77% (as of 2026-11-19; BXM unavailable 11-20 through 12-24) |
| PUT since inception | -3.10% (as of 2026-11-19; PUT unavailable 11-20 through 12-24) |
| Regime | UNKNOWN since 2026-11-20 (Cboe 403 on every call through 2026-12-28) — treated as stress; last known 11-19: VIX 25.59 / VIX3M 24.87, backwardation, VIX 1y pct 95.2 |

## Open Positions

| ID | Symbol | Strategy | Opened | Expiry | Qty | Entry $/sh | Mark $/sh | P&L $ | % of basis | Max loss $ | DTE | Triggers |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-11-10-GLD-IC-1 | GLD | iron_condor | 2026-11-10 | 2026-12-18 | 1 | -2.87 | -5.375 | -250.50 | -87.3% | 1213.00 | −6 | EXPIRED 2026-12-18; not settled (no settlement price, Cboe 403 through 12-24); mark carried from 11-19, NOT live |
| 2026-11-11-IWM-PCAL-1 | IWM | put_calendar | 2026-11-11 | 2026-12-18 / 2027-01-15 | 5 | 1.6725 | 1.995 | +161.25 | +19.3% | 1249.86 | −6 front / 22 back | Front short leg EXPIRED 2026-12-18, not settled; back leg 2027-01-15 still open; mark carried from 11-19, NOT live |
| 2026-11-13-SPY-IC-1 | SPY | iron_condor | 2026-11-13 | 2026-12-18 | 1 | -3.0625 | -2.985 | +7.75 | +2.5% | 893.75 | −6 | EXPIRED 2026-12-18; not settled (no settlement price, Cboe 403 through 12-24); mark carried from 11-19, NOT live |
| 2026-11-16-QQQ-IC-1 | QQQ | iron_condor | 2026-11-16 | 2026-12-18 | 1 | -3.02 | -3.085 | -6.50 | -2.2% | 898.00 | −6 | EXPIRED 2026-12-18; not settled (no settlement price, Cboe 403 through 12-24); mark carried from 11-19, NOT live |

## Closed Positions

| ID | Symbol | Strategy | Opened | Closed | Realized P&L $ | Exit reason | Ledger entry |
|---|---|---|---|---|---|---|---|
| 2026-10-05-QQQ-BCDS-1 | QQQ | bull_call_debit_spread | 2026-10-05 | 2026-10-14 | -731.35 | stop_loss (-67.1%) | [2026-10-14 CLOSE](learning-ledger.md#2026-10-14--close-qqq-bull-call-debit-spread-cycle-10) |
| 2026-10-02-SPY-BCDS-1 | SPY | bull_call_debit_spread | 2026-10-02 | 2026-10-16 | -226.60 | 21_dte (-23.4% of debit) | [2026-10-16 CLOSE](learning-ledger.md#2026-10-16--close-spy-bull-call-debit-spread-cycle-12) |
| 2026-10-19-SPY-BPCS-1 | SPY | bull_put_credit_spread | 2026-10-19 | 2026-10-30 | -162.20 | 21_dte (-71% of credit) | [2026-10-30 CLOSE](learning-ledger.md#2026-10-30--close-spy-bull-put-credit-spread-cycle-22) |
| 2026-10-30-SPY-BPCS-1 | SPY | bull_put_credit_spread | 2026-10-30 | 2026-11-09 | -6.85 | 21_dte (-4.4% of credit) | [2026-11-09 CLOSE](learning-ledger.md#2026-11-09--close-spy-bull-put-credit-spread-cycle-27) |
| 2026-11-02-QQQ-BPCS-1 | QQQ | bull_put_credit_spread | 2026-11-02 | 2026-11-13 | -71.10 | 21_dte (-51% of credit) | [2026-11-13 CLOSE](learning-ledger.md#2026-11-13--close-qqq-bull-put-credit-spread-cycle-31) |

## NAV History

Append-only. One row per cycle.

| Date | Cycle # | NAV | BXM | PUT | VIX |
|---|---|---|---|---|---|
| 2026-10-01 | 1 (degraded — no marks; no positions open) | $50,000.00 | — | — | — |
| 2026-10-02 | 2 | $50,001.86 | 2564.68 | 3681.24 | 15.65 |
| 2026-10-05 | 3 | $50,139.45 | 2571.02 | 3690.31 | 15.57 |
| 2026-10-06 | 4 | $50,664.36 | 2575.32 | 3696.35 | 15.23 |
| 2026-10-07 | 5 | $50,320.77 | 2574.62 | 3695.47 | 15.35 |
| 2026-10-08 | 6 | $50,134.19 | 2574.71 | 3695.88 | 15.48 |
| 2026-10-09 | 7 | $50,072.11 | 2578.12 | 3699.27 | 14.88 |
| 2026-10-12 | 8 | $50,019.36 | 2578.99 | 3701.72 | 15.14 |
| 2026-10-13 | 9 | $49,765.78 | 2579.27 | 3702.09 | 15.44 |
| 2026-10-14 | 10 | $49,269.90 | 2578.09 | 3701.46 | 16.19 |
| 2026-10-15 | 11 | $49,241.36 | 2579.69 | 3703.08 | 16.75 |
| 2026-10-16 | 12 | $49,131.52 | 2579.50 | 3703.48 | n/a (Cboe 429) |
| 2026-10-19 | 13 | $49,144.59 | 2568.19 | 3711.99 | 17.55 |
| 2026-10-20 | 14 | $49,150.51 | 2568.35 | 3712.74 | 17.73 |
| 2026-10-21 | 15 | $49,183.43 | 2573.81 | 3720.49 | 16.69 |
| 2026-10-22 | 16 | $49,102.35 | 2560.22 | 3701.16 | 18.31 |
| 2026-10-23 | 17 | $49,085.27 | 2557.29 | 3695.78 | 19.16 |
| 2026-10-26 | 18 | $49,140.03 | 2563.82 | 3706.32 | 18.32 |
| 2026-10-27 | 19 | $49,206.95 | 2574.27 | 3720.74 | 17.54 |
| 2026-10-28 | 20 | $49,229.87 | 2576.85 | 3724.35 | 17.30 |
| 2026-10-29 | 21 | $49,234.79 | 2577.04 | 3724.99 | 16.37 |
| 2026-10-30 | 22 | $49,049.31 | 2549.24 | 3685.55 | 20.17 |
| 2026-11-02 | 23 | $49,083.14 | 2558.80 | 3699.26 | 18.91 |
| 2026-11-03 | 24 | $49,039.01 | 2548.36 | 3683.64 | 20.34 |
| 2026-11-04 | 25 | $49,135.38 | 2574.36 | 3720.84 | 17.50 |
| 2026-11-06 | 26 | $48,856.63 | 2506.22 | 3623.43 | 24.22 |
| 2026-11-09 | 27 | $49,059.71 | 2543.41 | 3675.92 | 20.52 |
| 2026-11-10 | 28 | $49,032.58 | 2530.32 | 3657.25 | 20.95 |
| 2026-11-11 | 29 | $49,153.18 | 2566.80 | 3708.38 | 17.66 |
| 2026-11-12 | 30 | $49,122.27 | 2572.34 | 3717.23 | 17.59 |
| 2026-11-13 | 31 | $49,103.46 | 2541.88 | 3673.26 | 20.12 |
| 2026-11-16 | 32 | $49,163.17 | 2529.02 | 3656.35 | 20.9 |
| 2026-11-17 | 33 | $49,169.70 | 2477.8 | 3581.33 | 25.74 |
| 2026-11-18 | 34 | $49,131.23 | 2476.95 | 3581.23 | 24.63 |
| 2026-11-19 | 35 | $48,987.76 | 2467.9 | 3567.2 | 25.59 |
| 2026-11-20 | 36 (degraded — Cboe 403, marks carried) | $48,993.29 | — | — | — |
| 2026-11-23 | 37 (degraded — Cboe 403, marks carried) | $49,009.89 | — | — | — |
| 2026-11-24 | 38 (degraded — Cboe 403, marks carried) | $49,015.43 | — | — | — |
| 2026-11-25 | 39 (degraded — Cboe 403, marks carried) | $49,020.97 | — | — | — |
| 2026-11-27 | 40 (degraded — Cboe 403, marks carried) | $49,032.04 | — | — | — |
| 2026-11-30 | 41 (degraded — Cboe 403, marks carried) | $49,048.66 | — | — | — |
| 2026-12-01 | 42 (degraded — Cboe 403, marks carried) | $49,054.20 | — | — | — |
| 2026-12-02 | 43 (degraded — Cboe 403, marks carried) | $49,059.74 | — | — | — |
| 2026-12-03 | 44 (degraded — Cboe 403, marks carried) | $49,065.28 | — | — | — |
| 2026-12-04 | 45 (degraded — Cboe 403, marks carried) | $49,070.82 | — | — | — |
| 2026-12-07 | 46 (degraded — Cboe 403, marks carried) | $49,087.45 | — | — | — |
| 2026-12-08 | 47 (degraded — Cboe 403, marks carried) | $49,093.00 | — | — | — |
| 2026-12-09 | 48 (degraded — Cboe 403, marks carried; 1 day interest) | $49,098.55 | — | — | — |
| 2026-12-10 | 49 (degraded — Cboe 403, marks carried; 1 day interest) | $49,104.10 | — | — | — |
| 2026-12-11 | 50 (degraded — Cboe 403, marks carried; 1 day interest) | $49,109.65 | — | — | — |
| 2026-12-14 | 51 (degraded — Cboe 403, marks carried; 3 days interest) | $49,126.29 | — | — | — |
| 2026-12-15 | 52 (degraded — Cboe 403, marks carried; 1 day interest) | $49,131.84 | — | — | — |
| 2026-12-16 | 53 (degraded — Cboe 403, marks carried; 1 day interest) | $49,137.39 | — | — | — |
| 2026-12-17 | 54 (degraded — Cboe 403, marks carried; 1 day interest) | $49,142.94 | — | — | — |
| 2026-12-18 | 55 (degraded — Cboe 403, marks carried; 1 day interest) | $49,148.49 | — | — | — |
| 2026-12-21 | 56 (degraded — Cboe 403, marks carried; 4 positions expired 12-18 and unsettled; 3 days interest) | $49,165.15 | — | — | — |
| 2026-12-22 | 57 (degraded — Cboe 403, marks carried; 4 positions expired 12-18 and unsettled; 1 day interest) | $49,170.71 | — | — | — |
| 2026-12-23 | 58 (degraded — Cboe 403, marks carried; 4 positions expired 12-18 and unsettled; 1 day interest) | $49,176.27 | — | — | — |
| 2026-12-24 | 59 (degraded — Cboe 403, marks carried; 4 positions expired 12-18 and unsettled; 1 day interest) | $49,181.83 | — | — | — |
| 2026-12-28 | 60 (degraded — Cboe 403 on regime and mark, marks carried; 4 positions expired 12-18 and unsettled; 4 days interest) | $49,204.06 | — | — | — |

## Daily Decision Log

Reverse-chronological. One heading per cycle: `### YYYY-MM-DD — Cycle #N: <summary>`.

### 2026-12-28 — Cycle #60: DEGRADED (25th straight cycle) — Cboe HTTP 403 on every call; four positions expired 12-18 still unsettled; IWM back leg now past its 21-DTE exit point (unpriced); held with carried marks; no new trades

- `regime` exited 1 (vix, vix3m, bxm, put all HTTP 403; retried once, same result) → degraded mode. `mark` exited 0; all four positions returned `error: HTTPError: HTTP Error 403: Forbidden`, so no triggers were emitted. Nothing opened (STEP 4 skipped); no `scan`, `price-spread`, or `record-iv`.
- Date-based check (from positions.json, no quote needed): the GLD, SPY and QQQ iron condors and the IWM short front leg expired 2026-12-18 and are still unsettled. The IWM back leg (5 long 270 puts, 2027-01-15) is 18 calendar days from expiry, so the 21-DTE exit applies today. It needs a live quote to close, so it is HELD and logged as a GAP, not closed.
- GAP — expired, not settled: settling at intrinsic needs the 12-18 closing prices, which no `options_data.py` command can supply while Cboe is blocked. positions.json unchanged.
- HOLD with carried marks from 2026-11-19 (NOT live): GLD -5.375, IWM 1.995, SPY -2.985, QQQ -3.085; total position value -$147.00. Each $1/sh move in all four marks moves NAV by $800, so NAV is a range until settled.
- News check: not run. No position can be acted on without a price, and no hard risk event is known.
- Interest accrued $22.23 (4 calendar days, Thu 12-24 → Mon 12-28, at 4.5% on $45,074.22 unreserved cash). NAV $49,204.06 = cash $49,351.06 + carried position value -$147.00. Return since inception -1.59%.
- Net delta/theta/vega in the Header are carried from the last live marks (cycle #34), not recomputed.
- Ledger: one PASS entry written.

### 2026-12-24 — Cycle #59: DEGRADED (24th straight cycle) — Cboe HTTP 403 on every call; four positions expired 12-18 still unsettled; held with carried marks; no new trades

- `regime` exited 1 (vix, vix3m, bxm, put all HTTP 403) → degraded mode. `mark` exited 0; all four positions returned `error: HTTPError: HTTP Error 403: Forbidden`, so no triggers were emitted. Nothing opened (STEP 4 skipped); no `scan`, `price-spread`, or `record-iv`. Half session today (1pm ET close).
- Cause unchanged: `cdn.cboe.com` redirects to `cdn-api.cboe.com`, which returned 403 again today. NEEDS A HUMAN: choose a permitted data source for `scripts/optlib/chain.py`, and supply or approve a source for the 2026-12-18 closing prices.
- GAP — GLD, SPY and QQQ iron condors: HOLD, expired 12-18, not settled (no closing prices available from `options_data.py`). positions.json unchanged.
- GAP — IWM put calendar: HOLD. Short front leg expired 12-18, not settled. Back leg (5 long IWM 270 puts, 2027-01-15, 22 DTE) is open and unpriced. No trigger today; it reaches 21 DTE on 2026-12-25, a market holiday, so the first session on which the time exit applies is Monday 2026-12-28 (18 DTE). Closing it then still needs live quotes.
- Carried marks from 2026-11-19 (NOT live): GLD -5.375, IWM 1.995, SPY -2.985, QQQ -3.085; total position value -$147.00. NAV is an estimate until settlement. Header Greeks are also carried and still include the expired legs.
- News check (WebSearch): reports describe US stocks, small caps included, closing higher on 12-23 and trading higher again today after a US-China trade truce extension. Direction only; no index level is recorded here. A rise in small caps works against the long IWM puts, but it is not a hard risk event, so no news-based close (and none could be priced).
- Interest accrued $5.56 (1 day at 4.5% on $45,068.66 unreserved cash). NAV $49,181.83 = cash $49,328.83 + carried position value -$147.00. Return since inception -1.64%.
- Ledger: one PASS entry written.

### 2026-12-23 — Cycle #58: DEGRADED (23rd straight cycle) — Cboe HTTP 403 on every call; four positions expired 12-18 still unsettled; held with carried marks; no new trades

- `regime` exited 1 (vix, vix3m, bxm, put all HTTP 403) → degraded mode. `mark` exited 0; all four positions returned `error: HTTPError: HTTP Error 403: Forbidden`, so no triggers were emitted. Nothing opened (STEP 4 skipped); no `scan`, `price-spread`, or `record-iv`.
- Cause unchanged: `cdn.cboe.com` redirects to `cdn-api.cboe.com`, which returned 403 again today. NEEDS A HUMAN: choose a permitted data source for `scripts/optlib/chain.py`, and supply or approve a source for the 2026-12-18 closing prices.
- GAP — GLD, SPY and QQQ iron condors: HOLD, expired 12-18, not settled (no closing prices available from `options_data.py`). positions.json unchanged.
- GAP — IWM put calendar: HOLD. Short front leg expired 12-18, not settled. Back leg (5 long IWM 270 puts, 2027-01-15, 23 DTE) is open and unpriced. It reaches 21 DTE on 2026-12-25, a market holiday, so tomorrow (12-24) is the last session before that date.
- Carried marks from 2026-11-19 (NOT live): GLD -5.375, IWM 1.995, SPY -2.985, QQQ -3.085; total position value -$147.00. NAV is an estimate until settlement. Header Greeks are also carried and still include the expired legs.
- News check (WebSearch): reports describe a broad US decline on 12-22, led by chip stocks, with small caps also lower. Today's reports conflicted, so no index level is recorded here. No clear hard risk event for the long IWM puts, so no news-based close (and none could be priced).
- Interest accrued $5.56 (1 day at 4.5% on $45,063.10 unreserved cash). NAV $49,176.27 = cash $49,323.27 + carried position value -$147.00. Return since inception -1.65%.
- Ledger: one PASS entry written.

### 2026-12-22 — Cycle #57: DEGRADED (22nd straight cycle) — Cboe HTTP 403 on every call; four positions expired 12-18 still unsettled; held with carried marks; no new trades

- `regime` exited 1 (vix, vix3m, bxm, put all HTTP 403) → degraded mode. `mark` exited 0; all four positions returned `error: HTTPError: HTTP Error 403: Forbidden`, so no triggers were emitted. Nothing opened (STEP 4 skipped); no `scan`, `price-spread`, or `record-iv`.
- Diagnosis: the SPY option-chain URL on `cdn.cboe.com` answers 307 → `cdn-api.cboe.com`, and that host returns 403 with a Cloudflare "Attention Required!" block page. The refusal comes from Cboe's side, not from this sandbox's network proxy, so waiting is unlikely to fix it. I did not try to get around the block. NEEDS A HUMAN: choose a permitted data source for `scripts/optlib/chain.py` (URLs at lines 13-15), and supply or approve a source for the 2026-12-18 closing prices.
- GAP — GLD, SPY and QQQ iron condors: HOLD, expired 12-18, not settled. No `options_data.py` command can supply the 12-18 closes. positions.json unchanged.
- GAP — IWM put calendar: HOLD. Short front leg expired 12-18, not settled. The back leg (5 long IWM 270 puts, 2027-01-15, 24 DTE) is still open and unpriced. It reaches 21 DTE on 2026-12-25, a market holiday; the next session is Monday 12-28.
- Carried marks from 2026-11-19 (NOT live): GLD -5.375, IWM 1.995, SPY -2.985, QQQ -3.085; total position value -$147.00. NAV is an estimate until settlement. Header Greeks are also carried from the last live marks and still include the expired legs.
- News check (WebSearch, market news for 2026-12-22): results were for 2025-12-22, plus one 2026-12-14 item. No clear hard risk event found for the open IWM leg, so no news-based close.
- Interest accrued $5.56 (1 day at 4.5% on $45,057.54 unreserved cash). NAV $49,170.71 = cash $49,317.71 + carried position value -$147.00. Return since inception -1.66%.
- Ledger: one PASS entry written.

### 2026-12-21 — Cycle #56: DEGRADED (21st straight cycle) — Cboe HTTP 403 on every call; all four positions expired 12-18 and are unsettled; held with carried marks; no new trades

- `regime` exited 1 (vix, vix3m, bxm, put all HTTP 403) → degraded mode. `mark` exited 0; all four positions returned `error: HTTPError: HTTP Error 403: Forbidden`, so no triggers were emitted. Nothing opened (STEP 4 skipped); no `scan`, `price-spread`, or `record-iv`.
- GAP — expired, not settled: the GLD, SPY and QQQ iron condors and the IWM calendar's short front leg expired Friday 2026-12-18. Settling at intrinsic needs the 12-18 closing price of each underlying, and no `options_data.py` command can supply it while Cboe is blocked. I did not take prices from any other source (rule: prices come only from this script). positions.json is unchanged. The expired legs are still carried as open. The IWM back leg (2027-01-15) is still open. The first cycle with working data must settle these before anything else.
- HOLD with carried marks from 2026-11-19 (NOT live): GLD -5.375, IWM 1.995, SPY -2.985, QQQ -3.085. Position value total -$147.00. Sensitivity: each $1/sh change in all four marks moves NAV by $800 (GLD $100, IWM $500, SPY $100, QQQ $100), so NAV is a range until settled.
- News check: not run. All four positions are expired and no action is possible without a price.
- Interest accrued $16.66 (3 days, Fri 12-18 to Mon 12-21, at 4.5% on $45,040.88 unreserved cash). NAV $49,165.15 = cash $49,312.15 + carried position value -$147.00. Return since inception -1.67%.
- Net delta/theta/vega in the Header are carried from the last live marks (2026-11-19), not recomputed.
- Ledger: one PASS entry written.

### 2026-12-18 — Cycle #55: DEGRADED (20th straight cycle) — Cboe HTTP 403 on every call; all four positions expire today at the close; held with carried marks; no new trades

- `regime` exited 1 (all fields HTTP 403) → degraded mode. `mark` exited 0 but all four positions returned `error: HTTPError: HTTP Error 403: Forbidden`; no triggers emitted. Nothing opened; no `scan`, no `record-iv`. No close attempted (no live quotes).
- Expiry is today 2026-12-18 (IWM front leg only; IWM back leg 2027-01-15). The run is at ~12pm ET, before the close, so the final settlement price does not exist yet and I have no sourced spot to compute intrinsic value. GAP: settlement at intrinsic is deferred to the next cycle with working data; positions.json is unchanged. Not invented.
- HOLD with carried marks from 2026-11-19 (NOT live): GLD -5.375, IWM 1.995, SPY -2.985, QQQ -3.085.
- Interest accrued $5.55. NAV $49,148.49 = cash $49,295.49 + carried position values −$147.00. Return since inception −1.70%.
- Ledger: one PASS entry written.

### 2026-12-17 — Cycle #54: DEGRADED (19th straight cycle) — Cboe HTTP 403 on every call; all four positions (expiry 12-18, 1 DTE) held with carried marks; no new trades

- `regime` exited 1 (all fields HTTP 403) → degraded mode. `mark` exited 0 but all four positions returned `error: HTTPError: HTTP Error 403: Forbidden`; no triggers emitted. Nothing opened; no `scan`, no `record-iv`. No close attempted (close quotes unavailable).
- `21_dte` overdue since 11-27; expiry is tomorrow 2026-12-18 and settles at intrinsic if the feed stays dark.
- HOLD all four with carried marks from 2026-11-19 (NOT live): GLD -5.375, IWM 1.995, SPY -2.985, QQQ -3.085. GAP: stop_loss/profit_target not evaluable. News check not run.
- Interest accrued $5.55. NAV $49,142.94 = cash $49,289.94 + carried position values −$147.00. Return since inception −1.71%.
- Ledger: one PASS entry written.

### 2026-12-16 — Cycle #53: DEGRADED (18th straight cycle) — Cboe HTTP 403 on every call; 21_dte overdue on all four positions (2 DTE, expiry 12-18), closes unpriceable; all held with carried marks; no new trades

- `regime` exited 1 (vix, vix3m, bxm, put all HTTP 403) → degraded mode. `mark` exited 0 but all four positions returned `error: HTTPError: HTTP Error 403: Forbidden`, so no triggers were emitted. Nothing opened (STEP 4 skipped); no `scan`, no `record-iv`.
- Date-based triggers: `21_dte` overdue since 11-27; expiry 2026-12-18 is 2 calendar days away. Closes need live quotes, so no close; held. Expiration settles at intrinsic on 12-18 if the feed stays dark.
- HOLD all four with carried marks from 2026-11-19: GLD -5.375, IWM 1.995, SPY -2.985, QQQ -3.085 (NOT live). GAP: stop_loss/profit_target not evaluable. News check not run this cycle.
- Interest accrued $5.55 (1 day at 4.5% on $44,996.49 unreserved cash). NAV $49,137.39 = cash $49,284.39 + carried position values −$147.00. Return since inception −1.73%.
- Ledger: one PASS entry written.

### 2026-12-15 — Cycle #52: DEGRADED (17th straight cycle) — Cboe HTTP 403 on every call; 21_dte overdue on all four positions (3 DTE, expiry 12-18), closes unpriceable; all held with carried marks; no new trades

- `regime` exited 1 (vix, vix3m, bxm, put all HTTP 403) → degraded mode. `mark` exited 0 but all four positions returned `error: HTTPError: HTTP Error 403: Forbidden`. Nothing opened (STEP 4 skipped); no `scan`, no `record-iv`.
- Date-based triggers: `21_dte` overdue since 11-27 on all four; expiry 2026-12-18 is 3 calendar days away. Closes need live quotes (same 403 at chain load in every prior attempt), so no close; held. Expiration settles at intrinsic on 12-18 if the feed stays dark.
- HOLD all four with carried marks from 2026-11-19: GLD -5.375, IWM 1.995, SPY -2.985, QQQ -3.085 (NOT live). GAP: stop_loss/profit_target not evaluable. News check not run this cycle.
- Interest accrued $5.55 (1 day at 4.5% on $44,996.49 unreserved cash). NAV $49,131.84 = cash $49,278.84 + carried position values −$147.00. Return since inception −1.74%.
- Ledger: one PASS entry written.

### 2026-12-14 — Cycle #51: DEGRADED (16th straight cycle) — Cboe HTTP 403 on every call; 21_dte overdue on all four positions (4 DTE, expiry 12-18), closes unpriceable; all held with carried marks; no new trades

- `regime` exited 1 (vix, vix3m, bxm, put all HTTP 403 Forbidden) → degraded mode. `mark` exited 0 but all four positions (GLD, IWM, SPY, QQQ) returned `error: HTTPError: HTTP Error 403: Forbidden`, so no live triggers. Nothing opened (STEP 4 skipped); no `scan`, no `record-iv`.
- Date-based triggers: `21_dte` overdue since 11-27 on all four; expiry 2026-12-18 is 4 calendar days (4 trading sessions) away. A closing `price-spread` attempt failed with the same HTTP 403 at chain load, so no close, no fill; held. Expiration settles at intrinsic on 12-18 if the feed stays dark.
- HOLD all four with carried marks from 2026-11-19: GLD -5.375, IWM 1.995, SPY -2.985, QQQ -3.085 (NOT live). GAP: stop_loss/profit_target not evaluable (16th cycle). Net Greeks carried from Cycle #34, not recomputed. News check not run this cycle (no usable result in prior cycles; no hard risk event known).
- Interest accrued $16.64 (3 days, Fri→Mon, at 4.5% on $44,996.49 unreserved cash). NAV $49,126.29 = cash $49,273.29 + carried position values −$147.00. Return since inception −1.75%.
- Ledger: one PASS entry written.

### 2026-12-11 — Cycle #50: DEGRADED (15th straight cycle) — Cboe HTTP 403 on every call; 21_dte overdue on all four positions (7 DTE, expiry 12-18), closes unpriceable; all held with carried marks; no new trades

- `regime` exited 1 (vix, vix3m, bxm, put all HTTP 403 Forbidden; term structure, stress and VIX percentile depend on them) → degraded mode. Retried `regime` once more: same 403. `mark` exited 0 but every position returned `error: HTTPError: HTTP Error 403: Forbidden` (GLD, IWM, SPY, QQQ). No `scan`, no `record-iv`, nothing opened (STEP 4 skipped).
- Date-based triggers (no quote needed): `21_dte` overdue since 11-27 on all four; expiry 2026-12-18 is 7 calendar days away (IWM front leg 7 DTE; back leg 2027-01-15, 35 DTE).
- Close attempts: `price-spread --asof 2026-12-11` for the GLD condor and the IWM put calendar each exited 1 with HTTP 403 at chain load. SPY and QQQ closing legs were not separately retried this cycle (same host, same failure seen all day). No close, no fill; all four held, retry next cycle.
- News check (WebSearch, "stock market news December 11 2026 S&P 500 Nasdaq gold"): no dated coverage of today's session; results were 2025 and January 2026 items. No hard risk event identified for these four positions → no news-based close.
- HOLD all four with carried marks from 2026-11-19: GLD -5.375, IWM 1.995, SPY -2.985, QQQ -3.085 (P&L carried, NOT live).
- GAP: `stop_loss` / `profit_target` not evaluable for the 15th cycle in a row. For reference only (not triggers), the carried P&L sits inside every threshold on paper: GLD condor -$250.50 vs a 2× credit stop at -$574; IWM calendar +$161.25 vs a 50%-of-debit stop at -$418.13 and a 100% target at +$836.25; SPY condor +$7.75 vs a stop at -$612.50; QQQ condor -$6.50 vs a stop at -$604. BXM/PUT/VIX unavailable (—); stress unknown → treated as stress. Net Greeks carried from Cycle #34 (delta +21.48, theta +$31.48/day, vega +$11.67/IV pt), not recomputed.
- Interest accrued $5.55 (1 day at 4.5% on $44,996.49 unreserved cash = $49,251.10 − $4,254.61). NAV $49,109.65 = cash $49,256.65 + carried position values −$147.00 (GLD −$537.50 + IWM +$997.50 + SPY −$298.50 + QQQ −$308.50). Return since inception −1.78%.
- Ledger: one PASS entry written for today's decision to hold through the outage (concepts: calendar days vs trading days; gap risk).

### 2026-12-10 — Cycle #49: DEGRADED (14th straight cycle) — Cboe HTTP 403 on every call; 21_dte overdue on all four positions (8 DTE, expiry 12-18), closes unpriceable; all held with carried marks; no new trades

- `regime` exited 1 (vix, vix3m, bxm, put all HTTP 403) → degraded mode. `mark` exited 0 but every position returned `error: HTTPError: HTTP Error 403: Forbidden` (GLD, IWM, SPY, QQQ). No `scan`, no `record-iv`, nothing opened (STEP 4 skipped).
- Date-based triggers (no quote needed): `21_dte` overdue since 11-27 on all four; expiry 2026-12-18 is 8 calendar days away (IWM front leg 8 DTE; back leg 2027-01-15).
- Close attempts: `price-spread` for all four closing legs (GLD condor, IWM put calendar, SPY condor, QQQ condor) each exited 1 at chain load (HTTP 403). No close, no fill; all four held, retry next cycle.
- News check (WebSearch, market news for 2026-12-10): no dated coverage of today found and no hard risk event identified for these four positions. No news-based close.
- HOLD all four with carried marks from 2026-11-19: GLD -5.375, IWM 1.995, SPY -2.985, QQQ -3.085 (P&L carried, NOT live).
- GAP: `stop_loss` / `profit_target` not evaluable for the 14th cycle in a row. BXM/PUT/VIX unavailable (—); stress unknown → treated as stress. Net Greeks carried from Cycle #34 (delta +21.48, theta +$31.48/day, vega +$11.67/IV pt), not recomputed.
- Interest accrued $5.55 (1 day at 4.5% on $44,990.94 unreserved cash = $49,245.55 − $4,254.61). NAV $49,104.10 = cash $49,251.10 + carried position values −$147.00 (GLD −$537.50 + IWM +$997.50 + SPY −$298.50 + QQQ −$308.50). Return since inception −1.79%.
- Ledger: one PASS entry written for today's decision to hold through the data outage (concepts: stale marks, pin risk).

### 2026-12-09 — Cycle #48: DEGRADED (13th straight cycle) — Cboe HTTP 403 on every call; 21_dte OVERDUE on all four positions (9 DTE, expiry 12-18), closes unpriceable; all held with carried marks; no new trades

- `regime` exited 1 (vix, vix3m, bxm, put all HTTP 403 Forbidden) → degraded mode. `mark` exited 0 but every position returned `error: HTTPError: HTTP Error 403: Forbidden` (GLD, IWM, SPY, QQQ). No `scan`, no `record-iv`, nothing opened (STEP 4 skipped).
- Date-based triggers (no quote needed): `21_dte` overdue since 11-27 on all four; expiry 2026-12-18 is 9 calendar days away (IWM front leg 9 DTE; back leg 2027-01-15).
- Close attempts: `price-spread --asof 2026-12-09` for all four closing legs (GLD condor, IWM put calendar, SPY condor, QQQ condor) each exited 1 at chain load. No close, no fill; per the no-quote rule all four held and retried next cycle.
- News check (WebSearch, market news for 2026-12-09): no dated coverage of today found and no hard risk event identified for these four positions. No news-based close.
- HOLD all four with carried marks from 2026-11-19: GLD -5.375, IWM 1.995, SPY -2.985, QQQ -3.085 (P&L carried, NOT live).
- GAP: `stop_loss` / `profit_target` not evaluable for the 13th cycle in a row. BXM/PUT/VIX unavailable (—); stress unknown → treated as stress. Net Greeks carried from Cycle #34 (delta +21.48, theta +$31.48/day, vega +$11.67/IV pt), not recomputed.
- Interest accrued $5.55 (1 day at 4.5% on $44,985.39 unreserved cash = $49,240.00 − $4,254.61). NAV $49,098.55 = cash $49,245.55 + carried position values −$147.00 (GLD −$537.50 + IWM +$997.50 + SPY −$298.50 + QQQ −$308.50). Return since inception −1.80%.
- Ledger: one PASS entry written for today's decision to hold through the data outage (concepts: option chain, mid price).

### 2026-12-08 — Cycle #47: DEGRADED (12th straight cycle) — Cboe HTTP 403 on every call; 21_dte OVERDUE on all four positions (10 DTE, expiry 12-18), closes unpriceable; all held with carried marks; no new trades

- `regime` exited 1 (vix, vix3m, bxm, put all HTTP 403 Forbidden) → degraded mode. `mark` exited 0 but every position returned `error: HTTPError: HTTP Error 403: Forbidden` (GLD, IWM, SPY, QQQ). No `scan`, no `record-iv`, nothing opened (STEP 4 skipped).
- Date-based triggers (no quote needed): `21_dte` overdue since 11-27 on all four; expiry 2026-12-18 is 10 calendar days away (IWM front leg 10 DTE; back leg 2027-01-15).
- Close retries: `price-spread --asof 2026-12-08` for all four closing legs (GLD condor, IWM put calendar, SPY condor, QQQ condor) each exited 1 with HTTP 403 at chain load. No close, no fill; per the no-quote rule all four held and retried next cycle.
- News check (WebSearch, market news for 2026-12-08): no hard risk event identified for these four positions; the Fed decision is due Wednesday, which is a volatility event to watch, not a clear trigger. No news-based close.
- HOLD all four with carried marks from 2026-11-19: GLD -5.375, IWM 1.995, SPY -2.985, QQQ -3.085 (P&L carried, NOT live).
- GAP: `stop_loss` / `profit_target` not evaluable for the 12th cycle in a row. BXM/PUT/VIX unavailable (—); stress unknown → treated as stress. Net Greeks carried from Cycle #46 (delta +21.48, theta +$31.48/day, vega +$11.67/IV pt), not recomputed.
- Interest accrued $5.55 (1 day at 4.5% on $44,979.84 unreserved cash = $49,234.45 − $4,254.61). NAV $49,093.00 = cash $49,240.00 + carried position values −$147.00 (GLD −$537.50 + IWM +$997.50 + SPY −$298.50 + QQQ −$308.50). Return since inception −1.81%.
- Ledger: one PASS entry written for today's decision to hold through the data outage.

### 2026-12-07 — Cycle #46: DEGRADED (11th straight cycle) — Cboe HTTP 403 on every call; 21_dte OVERDUE on all four positions (11 DTE), closes still unpriceable; all held with carried marks; no new trades

- `regime` exited 1 (vix, vix3m, bxm, put all HTTP 403 Forbidden) → degraded mode. `mark` exited 0 but every position returned `error: HTTPError: HTTP Error 403: Forbidden` (GLD, IWM, SPY, QQQ). No triggers could be evaluated, so no `scan`, no `record-iv`, nothing opened. BXM/PUT/VIX unavailable (—); stress unknown → treated as stress.
- 21_dte overdue since 11-27 on all four (now 11 DTE; IWM front leg 11 DTE). Retried a close: `python3 scripts/options_data.py --asof 2026-12-07 price-spread --symbol GLD --legs "BUY 1 P 345 2026-12-18;SELL 1 P 335 2026-12-18;BUY 1 C 395 2026-12-18;SELL 1 C 410 2026-12-18" --qty 1` failed (exit 1, HTTPError 403 in `load_chain`; no quote). Per the no-quote rule nothing is closed; all four held, retried next cycle. 11 calendar days remain to the 2026-12-18 expiry; without a data-path fix these will have to settle at intrinsic at expiration, which needs an underlying price the script cannot fetch.
- GAP: `stop_loss` / `profit_target` not evaluable for the 11th cycle in a row. News check (WebSearch "stock market today December 7 2026 S&P 500 Nasdaq gold"): no dated 12-07-2026 market report found; the only 2026 items were from early December with unconfirmed or inconsistent figures, so none were used. No clear hard risk event → no news-based close (a close could not be priced anyway).
- HOLD all four with carried marks from 2026-11-19: GLD -5.375, IWM 1.995, SPY -2.985, QQQ -3.085 (P&L carried, NOT live).
- Interest accrued $16.63 (3 calendar days since 12-04 at 4.5% on $44,963.21 unreserved cash, $5.54/day). NAV $49,087.45 = cash $49,234.45 + carried position values -$147.00 (GLD -$537.50 + IWM +$997.50 + SPY -$298.50 + QQQ -$308.50). Net Greeks carried from Cycle #34. No ledger entry (nothing closed, assigned, or opened).

### 2026-12-04 — Cycle #45: DEGRADED (10th straight cycle) — Cboe HTTP 403 on every call; 21_dte OVERDUE on all four positions (14 DTE), closes still unpriceable; all held with carried marks; no new trades

- `regime` exited 1 (vix, vix3m, bxm, put all HTTP 403 Forbidden) → degraded mode. `mark` exited 0 but every position returned `error: HTTPError: HTTP Error 403: Forbidden` (GLD, IWM, SPY, QQQ). No `scan`, no `record-iv`, nothing opened. BXM/PUT/VIX unavailable (—); stress unknown → treated as stress.
- 21_dte overdue since 11-27 on all four (now 14 DTE; IWM front leg 14 DTE). Retried a close: `python3 scripts/options_data.py price-spread --symbol GLD --legs "BUY 1 P 345 2026-12-18, SELL 1 P 335 2026-12-18, BUY 1 C 395 2026-12-18, SELL 1 C 410 2026-12-18" --qty 1` failed (urllib HTTPError 403 Forbidden; no quote). Per the no-quote rule nothing is closed; all four held, retried next cycle. 10 trading days remain to the 12-18 expiry; if the data path is not fixed, settlement at intrinsic will need an underlying price the script cannot fetch.
- GAP: `stop_loss` / `profit_target` not evaluable for the 10th cycle in a row. News check (WebSearch "stock market today December 4 2026 S&P 500 Nasdaq gold"): only 2025-dated results plus one inconsistent, unverifiable 12-01-2026 item; no dated 12-04-2026 market report found. No clear hard risk event → no news-based close (a close could not be priced anyway).
- HOLD all four with carried marks from 2026-11-19: GLD -5.375, IWM 1.995, SPY -2.985, QQQ -3.085 (P&L carried, NOT live).
- Interest accrued $5.54 (1 day at 4.5% on $44,957.67 unreserved cash). NAV $49,070.82 = cash $49,217.82 + carried position values -$147.00 (GLD -$537.50 + IWM +$997.50 + SPY -$298.50 + QQQ -$308.50). Net Greeks carried from Cycle #34. No ledger entry (nothing closed, assigned, or opened).

### 2026-12-03 — Cycle #44: DEGRADED (9th straight cycle) — Cboe HTTP 403 on every call; 21_dte OVERDUE on all four positions (15 DTE), closes still unpriceable; all held with carried marks; no new trades

- `regime` exited 1 (vix, vix3m, bxm, put all HTTP 403 Forbidden) → degraded mode. `mark` exited 0 but every position returned `error: HTTPError: HTTP Error 403: Forbidden` (GLD, IWM, SPY, QQQ). No `scan`, no `record-iv`, nothing opened. BXM/PUT/VIX unavailable (—); stress unknown → treated as stress.
- 21_dte overdue since 11-27 on all four (now 15 DTE; IWM front leg 15 DTE). Retried a close: `python3 scripts/options_data.py price-spread --symbol SPY --legs "BUY 1 P 711 2026-12-18, SELL 1 P 701 2026-12-18, BUY 1 C 778 2026-12-18, SELL 1 C 790 2026-12-18" --qty 1` failed (urllib HTTPError 403 Forbidden; no quote). Per the no-quote rule nothing is closed; all four held, retried next cycle. 11 trading days remain to the 12-18 expiry; if the data path is not fixed, settlement at intrinsic will need an underlying price the script cannot fetch.
- GAP: `stop_loss` / `profit_target` not evaluable for the 9th cycle in a row. News check (WebSearch "stock market today December 3 2026 S&P 500 Nasdaq gold"): only 2025-dated results returned; no dated 12-03-2026 market report found. No clear hard risk event → no news-based close (a close could not be priced anyway).
- HOLD all four with carried marks from 2026-11-19: GLD -5.375, IWM 1.995, SPY -2.985, QQQ -3.085 (P&L carried, NOT live).
- Interest accrued $5.54 (1 day at 4.5% on $44,952.13 unreserved cash). NAV $49,065.28 = cash $49,212.28 + carried position values -$147.00 (GLD -$537.50 + IWM +$997.50 + SPY -$298.50 + QQQ -$308.50). Net Greeks carried from Cycle #34. No ledger entry (nothing closed, assigned, or opened).

### 2026-12-02 — Cycle #43: DEGRADED (8th straight cycle) — Cboe HTTP 403 on every call; 21_dte OVERDUE on all four positions (16 DTE), closes still unpriceable; all held with carried marks; no new trades

- `regime` exited 1 (vix, vix3m, bxm, put all HTTP 403 Forbidden) → degraded mode. `mark` exited 0 but every position returned `error: HTTPError: HTTP Error 403: Forbidden` (GLD, IWM, SPY, QQQ). No `scan`, no `record-iv`, nothing opened. BXM/PUT/VIX unavailable (—); stress unknown → treated as stress.
- 21_dte overdue since 11-27 on all four (now 16 DTE; IWM front leg 16 DTE). Retried a close: `python3 scripts/options_data.py price-spread --symbol QQQ --legs "BUY 1 P 620 2026-12-18, SELL 1 P 609.78 2026-12-18, BUY 1 C 719 2026-12-18, SELL 1 C 731 2026-12-18" --qty 1` failed (exit 1, HTTPError 403 after the redirect in scripts/optlib/chain.py `load_chain`; no quote). Per the no-quote rule nothing is closed; all four held, retried next cycle. 12 trading days remain to the 12-18 expiry; without a data-path fix these will have to settle at intrinsic at expiration, which needs an underlying price the script cannot fetch.
- GAP: `stop_loss` / `profit_target` not evaluable for the 8th cycle in a row. News check (WebSearch "stock market today December 2 2026 S&P 500 Nasdaq gold"): no dated 12-02-2026 market report found (one undated item had the S&P 500 near record territory and gold miners up sharply — unconfirmed date, not used). No clear hard risk event → no news-based close (a close could not be priced anyway).
- HOLD all four with carried marks from 2026-11-19: GLD -5.375, IWM 1.995, SPY -2.985, QQQ -3.085 (P&L carried, NOT live).
- Interest accrued $5.54 (1 day at 4.5% on $44,946.59 unreserved cash). NAV $49,059.74 = cash $49,206.74 + carried position values -$147.00 (GLD -$537.50 + IWM +$997.50 + SPY -$298.50 + QQQ -$308.50). Net Greeks carried from Cycle #34. No ledger entry (nothing closed, assigned, or opened).

### 2026-12-01 — Cycle #42: DEGRADED (7th straight cycle) — Cboe HTTP 403 on every call; 21_dte OVERDUE on all four positions (17 DTE), closes still unpriceable; all held with carried marks; no new trades

- `regime` exited 1 (vix, vix3m, bxm, put all HTTP 403 Forbidden) → degraded mode. `mark` exited 0 but every position returned `error: HTTPError: HTTP Error 403: Forbidden` (GLD, IWM, SPY, QQQ). No `scan`, no `record-iv`, nothing opened. BXM/PUT/VIX unavailable (—); stress unknown → treated as stress.
- 21_dte overdue since 11-27 on all four (now 17 DTE; IWM front leg 17 DTE). Retried a close: `python3 scripts/options_data.py price-spread --symbol IWM --legs "BUY 1 P 270 2026-12-18, SELL 1 P 270 2027-01-15" --qty 5` failed (HTTPError 403 after the redirect in scripts/optlib/chain.py `load_chain`; no quote). Per the no-quote rule nothing is closed; all four held, retried next cycle. Only 13 trading days remain to the 12-18 expiry — if Cboe stays blocked through then, these will have to settle at intrinsic at expiration, which needs an underlying price the script cannot currently fetch. A human fix to the data path is now urgent.
- GAP: `stop_loss` / `profit_target` not evaluable for the 7th cycle in a row. News check (WebSearch "stock market today December 1 2026 S&P 500 gold"): no dated 12-01-2026 market report found; no clear hard risk event → no news-based close (a close could not be priced anyway).
- HOLD all four with carried marks from 2026-11-19: GLD -5.375, IWM 1.995, SPY -2.985, QQQ -3.085 (P&L carried, NOT live).
- Interest accrued $5.54 (1 day at 4.5% on $44,941.05 unreserved cash). NAV $49,054.20 = cash $49,201.20 + carried position values -$147.00 (GLD -$537.50 + IWM +$997.50 + SPY -$298.50 + QQQ -$308.50). Net Greeks carried from Cycle #34. No ledger entry (nothing closed, assigned, or opened).

### 2026-11-30 — Cycle #41: DEGRADED (6th straight cycle) — Cboe HTTP 403 on every call; 21_dte OVERDUE on all four positions (18 DTE) but closes still unpriceable; all held with carried marks; no new trades

- `regime` exited 1 (vix, vix3m, bxm, put all HTTP 403 Forbidden) → degraded mode. `mark` exited 0 but every position returned `error: HTTPError: HTTP Error 403: Forbidden` (GLD, IWM, SPY, QQQ). No `scan`, no `record-iv`, nothing opened. BXM/PUT/VIX unavailable (—); stress unknown → treated as stress.
- 21_dte has been due since 11-27 on all four (now 18 DTE; IWM front leg 18 DTE). Retried the close of the largest exposure: `python3 scripts/options_data.py price-spread --symbol GLD --legs "BUY 1 P 345 2026-12-18, SELL 1 P 335 2026-12-18, BUY 1 C 395 2026-12-18, SELL 1 C 410 2026-12-18" --qty 1` failed (HTTPError 403 after the cdn.cboe.com → cdn-api.cboe.com redirect; chain could not load). Per the no-quote rule nothing is closed; all four held, retried next cycle. Gamma risk keeps growing as expiry approaches — the fix to scripts/optlib/chain.py is now urgent.
- GAP: `stop_loss` / `profit_target` not evaluable for the 6th cycle in a row. News check (WebSearch): no 11-30 gold or index quote found; latest dated 2026 reports (11-12 to 11-17) had gold ~$3,880, down ~10.7% YTD, near one-year lows; MSCI World down 11 of 15 November sessions. No clear hard risk event → no news-based close (and a close could not be priced anyway).
- HOLD all four with carried marks from 2026-11-19: GLD -5.375, IWM 1.995, SPY -2.985, QQQ -3.085 (P&L carried, NOT live).
- Interest accrued $16.62 (3 days, Fri→Mon, at 4.5% on $44,924.43 unreserved cash). NAV $49,048.66 = cash $49,195.66 + carried position values -$147.00 (GLD -$537.50 + IWM +$997.50 + SPY -$298.50 + QQQ -$308.50). Net Greeks carried from Cycle #34. No ledger entry (nothing closed, assigned, or opened).

### 2026-11-27 — Cycle #40: DEGRADED (5th straight cycle) — Cboe HTTP 403 on every call; 21_dte now due on ALL FOUR positions but closes cannot be priced; all held with carried marks; no new trades

- `regime` exited 1 (vix, vix3m, bxm, put all HTTP 403 Forbidden) → degraded mode. `mark` exited 0 but every position returned `error: HTTPError: HTTP Error 403: Forbidden` (GLD, IWM, SPY, QQQ), so no `triggers` were emitted. No `scan`, no `record-iv`, nothing opened. BXM/PUT/VIX unavailable for the NAV row (—); stress unknown → treated as stress.
- 21_dte is DUE today by the calendar on all four positions (expiry 2026-12-18 = 21 DTE; IWM front leg 21 DTE). Attempted the SPY condor close: `python3 scripts/options_data.py price-spread --symbol SPY --legs "BUY 1 P 711 2026-12-18, SELL 1 P 701 2026-12-18, BUY 1 C 778 2026-12-18, SELL 1 C 790 2026-12-18" --qty 1` failed (HTTPError 403, chain could not load — no quote). Per the no-quote rule, nothing is closed; all four held and the 21-DTE closes are retried next cycle. Gamma risk grows every day these stay open past 21 DTE — the largest open exposure is GLD (max loss $1,213; short 345 put was ITM on 11-19).
- Diagnostic: `curl` shows `cdn.cboe.com/api/global/delayed_quotes/...` now answers 307 → `cdn-api.cboe.com/...`, which is where the script's 403 comes from. The data path (scripts/optlib/chain.py) needs a human fix; this cycle did not change code.
- GAP: `stop_loss` / `profit_target` not evaluable for the 5th cycle in a row. News check (WebSearch): no 11-27 gold or US index quote found (latest dated 2026 reports are 11-12/11-13); no clear hard risk event → no news-based close (a close could not be priced anyway).
- HOLD all four with carried marks from 2026-11-19: GLD -5.375, IWM 1.995, SPY -2.985, QQQ -3.085 (P&L carried, NOT live).
- Interest accrued $11.07 (2 days, Wed→Fri over the Thanksgiving holiday, at 4.5% on $44,913.36 unreserved cash). NAV $49,032.04 = cash $49,179.04 + carried position values -$147.00 (GLD -$537.50 + IWM +$997.50 + SPY -$298.50 + QQQ -$308.50). Net Greeks carried from Cycle #34. No ledger entry (nothing closed, assigned, or opened).

### 2026-11-25 — Cycle #39: DEGRADED (4th straight cycle) — Cboe HTTP 403 on every call; all four positions held with carried marks; no new trades

- `regime` exited 1 (vix, vix3m, bxm, put all HTTP 403 Forbidden) → degraded mode. `mark` exited 0 but every position returned `error: HTTPError: HTTP Error 403: Forbidden` (GLD, IWM, SPY, QQQ). No `scan`, no `record-iv`, nothing opened. BXM/PUT/VIX unavailable for the NAV row (—); stress unknown → treated as stress.
- Date-based triggers checked from the calendar: all four positions expire 2026-12-18 (23 DTE; IWM front leg 23 DTE). No `21_dte`/`expiration`/`assignment` today. 11-26 is a market holiday (Thanksgiving), so the next cycle is 2026-11-27, when `21_dte` fires on ALL FOUR positions (21 DTE). If Cboe is still 403 then, the closes cannot be priced with `price-spread` (exit 2 rule) → held and retried — gap. The 403 is now 4 trading days old; the data path likely needs attention before 11-27.
- GAP: `stop_loss` / `profit_target` could not be evaluated for the 4th cycle in a row. Highest risk remains GLD (-$250.50 on 11-19 vs 2x-credit stop at -$574; short 345 put was ITM). News check (WebSearch): no 11-25 gold or US index quote found; latest 2026 reports (11-12 to 11-17) had gold near one-year lows on a strong dollar / Fed-hike bets. No clear hard risk event → no news-based close (and a close could not be priced anyway).
- HOLD all four with carried marks from 2026-11-19: GLD -5.375, IWM 1.995, SPY -2.985, QQQ -3.085 (P&L carried, NOT live).
- Interest accrued $5.54 (1 day at 4.5% on $44,907.82 unreserved cash). NAV $49,020.97 = cash $49,167.97 + carried position values -$147.00 (GLD -$537.50 + IWM +$997.50 + SPY -$298.50 + QQQ -$308.50). Net Greeks carried from Cycle #34. No ledger entry (nothing closed, assigned, or opened).

### 2026-11-24 — Cycle #38: DEGRADED (3rd straight cycle) — Cboe HTTP 403 on every call; all four positions held with carried marks; no new trades

- `regime` exited 1 (vix, vix3m, bxm, put all HTTP 403 Forbidden) → degraded mode. `mark` exited 0 but every position returned `error: HTTPError: HTTP Error 403: Forbidden` (GLD, IWM, SPY, QQQ). No `scan`, no `record-iv`, nothing opened. BXM/PUT/VIX unavailable for the NAV row (—); stress unknown → treated as stress.
- Date-based triggers checked from the calendar: all four positions expire 2026-12-18 (24 DTE; IWM front leg 24 DTE). `21_dte` fires 2026-11-27 (Fri after Thanksgiving; 11-26 is a market holiday, so 11-27 is the NEXT trading day after tomorrow's cycle on 11-25). No `21_dte`/`expiration`/`assignment` today. If Cboe is still down on 11-27, the 21-DTE closes cannot be priced with `price-spread` (exit 2 rule) and will be held and retried — gap.
- GAP: `stop_loss` / `profit_target` could not be evaluated for the 3rd cycle in a row. Highest risk remains GLD (-$250.50 on 11-19 vs 2x-credit stop at -$574; short 345 put was ITM). News check (WebSearch): no gold or US index quote for 11-24 found; latest reports (11-17/11-18) had gold falling sharply with a strong dollar. No clear hard risk event → no news-based close (and a close could not be priced anyway).
- HOLD all four with carried marks from 2026-11-19: GLD -5.375, IWM 1.995, SPY -2.985, QQQ -3.085 (P&L carried, NOT live).
- Interest accrued $5.54 (1 day at 4.5% on $44,902.28 unreserved cash). NAV $49,015.43 = cash $49,162.43 + carried position values -$147.00 (GLD -$537.50 + IWM +$997.50 + SPY -$298.50 + QQQ -$308.50). Net Greeks carried from Cycle #34. No ledger entry (nothing closed, assigned, or opened).

### 2026-11-23 — Cycle #37: DEGRADED (2nd straight cycle) — Cboe HTTP 403 on every call; all four positions held with carried marks; no new trades

- `regime` exited 1 (vix, vix3m, bxm, put all HTTP 403 Forbidden) → degraded mode. `mark` exited 0 but every position returned `error: HTTPError: HTTP Error 403: Forbidden` (GLD, IWM, SPY, QQQ). No `scan`, no `record-iv`, nothing opened. BXM/PUT/VIX not available for the NAV row (—); stress unknown → treated as stress.
- Date-based triggers checked from the calendar: all four positions expire 2026-12-18 (25 DTE; IWM front leg 25 DTE). `21_dte` fires on 2026-11-27 (Fri after Thanksgiving, a trading day) — no `21_dte`/`expiration`/`assignment` today. If Cboe is still down on 11-27, the 21-DTE closes cannot be priced with `price-spread` and will have to wait (gap).
- GAP: `stop_loss` / `profit_target` could not be evaluated for the 2nd cycle in a row. Highest risk is GLD (-$250.50 on 11-19 vs 2x-credit stop at -$574; short 345 put was ITM). News check (WebSearch): gold reported near a one-year low in mid-November; no gold quote for 11-23 found and no clear hard risk event → no news-based close (a close could not be priced anyway).
- HOLD all four with carried marks from 2026-11-19: GLD -5.375, IWM 1.995, SPY -2.985, QQQ -3.085 (P&L carried). Equity news check: no 11-23 index data found; latest found was a tech-led selloff on 11-16 — no hard risk event identified.
- Interest accrued $16.60 (3 days, Fri→Mon, at 4.5% on $44,885.68 unreserved cash). NAV $49,009.89 = cash $49,156.89 + carried position values -$147.00 (GLD -$537.50 + IWM +$997.50 + SPY -$298.50 + QQQ -$308.50). Net Greeks carried from Cycle #34.

### 2026-11-20 — Cycle #36: DEGRADED — Cboe returned HTTP 403 on every call; all four positions held with carried marks; no new trades

- `regime` exited 1 (vix, vix3m, bxm, put all HTTP 403 Forbidden), so degraded mode: `mark` ran but every position returned `error` (HTTP 403 on each chain). No quotes, no `scan`, no `record-iv`, nothing opened. BXM/PUT/VIX not available for the NAV row (left as —); stress status unknown (last known: VIX 25.59 backwardation = stress).
- Date-based triggers checked from the calendar: all four positions expire 2026-12-18 (28 DTE; IWM front leg 28 DTE) so 21 DTE fires 2026-11-27 — no `21_dte`/`expiration`/`assignment` today. `stop_loss` could not be evaluated: GLD was -$250.50 on 11-19 (2x-credit stop = -$574), a real gap to retry next cycle.
- HOLD all four with carried marks from 2026-11-19: GLD -5.375, IWM 1.995, SPY -2.985, QQQ -3.085 (P&L carried). No news-based close (WebSearch not used; no hard risk event known).
- Interest accrued $5.53 (1 day at 4.5% on $44,869.09 unreserved cash). NAV $48,993.29 = cash $49,140.29 + carried position values -$147.00 (GLD -$537.50 + IWM +$997.50 + SPY -$298.50 + QQQ -$308.50). Net Greeks carried from Cycle #34.

### 2026-11-19 — Cycle #35: stress persists (VIX 25.59, backwardation); GLD condor deeper red (-$250.50) but no trigger; all four held; PASS

- Regime: VIX 25.59, VIX3M 24.87 (backwardation = stress), VIX 1y percentile 95.2. `regime` errors: none. BXM 2467.90, PUT 3567.20. `scan` (30 symbols): SPY 727.96 (iv30 20.456%, +/-42.69, IV rank 100, n=33 thin). Stress: per-position cap 1.5% NAV, no new single-stock short premium.
- HOLD 2026-11-10-GLD-IC-1: GLD 336.77, short 345 put ITM; mark -5.375 vs -2.87, P&L -$250.50 (-87.3% of credit), 29 DTE. No trigger (2x-credit stop = -$574 not reached; max loss $1,213). Watch closely.
- HOLD 2026-11-11-IWM-PCAL-1: mark 1.995 vs 1.6725, P&L +$161.25 (+19.3%), 29 DTE (front), no triggers.
- HOLD 2026-11-13-SPY-IC-1: mark -2.985 vs -3.0625, P&L +$7.75 (+2.5%), 29 DTE, no triggers.
- HOLD 2026-11-16-QQQ-IC-1: mark -3.085 vs -3.02, P&L -$6.50 (-2.2%), 29 DTE, no triggers.
- PASS on new trades: stress regime with four positions open, three of them index/ETF condors/calendars already stacked on the same Dec-18 expiry; a fifth would add correlated risk. See ledger PASS entry. New positions this week: 1 of 5.
- Interest accrued $5.53 (1 day at 4.5% on $44,869.09 unreserved cash). NAV $48,987.76 = cash $49,134.76 + GLD -$537.50 + IWM +$997.50 + SPY -$298.50 + QQQ -$308.50 (at mid). Net Greeks NOT recomputed this cycle (carried from Cycle #34: delta +21.48, theta +$31.48/day, vega +$11.67/IV pt) — gap noted, no `price-spread` re-run. IV recorded (30 symbols).

### 2026-11-18 — Cycle #34: stress regime persists (VIX 24.63, backwardation); GLD condor's short put now in the money but no trigger; all four held; PASS

- Regime: VIX 24.63, VIX3M 24.59 (backwardation = stress), VIX 1y percentile 92.9. `regime` errors: none. BXM 2476.95, PUT 3581.23. `scan` (30 symbols): SPY 730.605 (iv30 19.809%, +/-41.49, IV rank 97.5, n=32 thin). Stress: new single-stock short premium barred, per-position cap 1.5% NAV.
- HOLD 2026-11-10-GLD-IC-1: GLD fell to 343.89, so the short 345 put is ITM; mark -4.43 vs -2.87, P&L -$156.00 (-54.4% of credit), 30 DTE. No trigger (2x-credit stop = -$574 not reached; max loss $1,213). Watch closely.
- HOLD 2026-11-11-IWM-PCAL-1: mark 2.035 vs 1.6725, P&L +$181.25 (+21.7%), 30 DTE (front), no triggers.
- HOLD 2026-11-13-SPY-IC-1: mark -2.825 vs -3.0625, P&L +$23.75 (+7.8%), 30 DTE, no triggers.
- HOLD 2026-11-16-QQQ-IC-1: mark -2.90 vs -3.02, P&L +$12.00 (+4.0%), 30 DTE, no triggers.
- PASS on new trades: stress regime and four positions already cover the sensible ETF ideas; a new condor would stack correlated risk. New positions this week: 1 of 5.
- Interest accrued $5.53 (1 day at 4.5% on $44,869.09 unreserved cash). NAV $49,131.23 = cash $49,129.23 + GLD -$443.00 + IWM +$1,017.50 + SPY -$282.50 + QQQ -$290.00 (at mid). Net Greeks summed from `price-spread` runs (GLD +13.22/+2.89/-7.64; IWM +6.75/+16.85/+58.55; SPY +1.73/+4.81/-21.94; QQQ -0.22/+6.93/-17.3): delta +21.48, theta +$31.48/day, vega +$11.67 per IV point. IV recorded (30 symbols).

### 2026-11-17 — Cycle #33: stress regime (VIX 25.74, backwardation); all four positions held (no triggers); PASS

- Regime: VIX 25.74, VIX3M 24.8 (backwardation = stress), VIX 1y percentile 95.6. `regime` errors: none. BXM 2477.8, PUT 3581.33. `scan` (30 symbols, no errors): SPY 730.9 (iv30 20.1%, +/-42.12, IV rank 100, n=31), QQQ 651.7047 (30.749%, +/-57.45), IWM 269.13, GLD 355.155 (24.457%, +/-24.9). Stress halves the per-position cap (1.5% NAV) and bars new single-stock short premium.
- HOLD 2026-11-10-GLD-IC-1: mark -3.09 vs -2.87, P&L -$22.00, 31 DTE, no triggers.
- HOLD 2026-11-11-IWM-PCAL-1: mark 1.915 vs 1.6725, P&L +$121.25 (+14.5%), 31 DTE (front), no triggers.
- HOLD 2026-11-13-SPY-IC-1: mark -2.93 vs -3.0625, P&L +$13.25 (+4.3%), 31 DTE, no triggers.
- HOLD 2026-11-16-QQQ-IC-1: mark -3.095 vs -3.02, P&L -$7.50 (-2.5%), 31 DTE, no triggers. QQQ fell to 651.70 (from 667.78); short put 620 is about 32 below.
- PASS on new trades: stress regime, and three short-premium index/gold condors already express the same view; a fifth position would add to correlated risk with VIX at a 95.6th percentile. See ledger PASS. New positions this week: 1 of 5 (QQQ, 2026-11-16).
- Interest accrued $5.53 (1 day at 4.5% on $44,863.56 unreserved cash). NAV $49,169.70 = cash $49,123.70 + GLD -$309.00 + IWM +$957.50 + SPY -$293.00 + QQQ -$309.50 (all at mid). Net Greeks summed from `price-spread` runs of each position: delta +17.17, theta +$33.62/day, vega +$2.11 per IV point (GLD +7.09/+5.81/-15.52; IWM +8.9/+16.35/+58.05; SPY +0.76/+5.16/-24.06; QQQ +0.42/+6.3/-16.36). IV recorded (30 symbols). Capital at risk $4,254.61 (8.7% NAV).
- Note: the HEAD commit "Cycle #51 (HEAVY)" edits a different file (`portfolio.md`) and is unrelated to this options portfolio.

### 2026-11-16 — Cycle #32: all three positions held (no triggers); opened QQQ iron condor

- Regime: VIX 20.9, VIX3M 21.67 (contango, no stress), VIX 1y percentile 86.1 (rich). `regime` errors: none. BXM 2529.02, PUT 3656.35. `scan` (30 symbols, no errors): SPY 746.28 (IV rank 69.0), QQQ 667.78 (iv30 27.131%, expected move +/-51.94, IV rank 88.2), IWM 274.83 (65.6), GLD 353.48 (95.9), XLK 84.6.
- HOLD 2026-11-10-GLD-IC-1: mark -3.13 vs -2.87, P&L -$26.00, 32 DTE, no triggers.
- HOLD 2026-11-11-IWM-PCAL-1: mark 1.90 vs 1.6725, P&L +$113.75 (+13.6%), 32 DTE, no triggers.
- HOLD 2026-11-13-SPY-IC-1: mark -2.85 vs -3.0625, P&L +$21.25 (+6.9%), 32 DTE, no triggers.
- OPEN 2026-11-16-QQQ-IC-1: QQQ 620/609.78 put + 719/731 call iron condor, Dec-18, credit $3.02/sh ($302), max loss $898 + $5.20 fees (under 3% cap ~$1,475), POP 65.6%. 1 of 5 new positions this week. Capital at risk $4,254.61 (8.7% NAV). Note: QQQ and SPY condors are highly correlated (one bet on a calm US market). See ledger OPEN.
- Interest accrued $16.81 (3 days at 4.5% on $45,445.35 unreserved cash). Open cash +$299.40 (credit $302 less $2.60 entry fees). NAV $49,163.17 = cash $49,118.17 + GLD -$313 + IWM +$950 + SPY -$285 + QQQ -$307 (all at mid). Net Greeks from `price-spread` (GLD +8.34/+5.07/-14.6; IWM -6.1/+13.3/+57.95; SPY -4.83/+6.91/-30.92; QQQ -2.35/+7.4/-19.42). IV recorded (30 symbols).

### 2026-11-13 — Cycle #31: closed QQQ spread at 21 DTE; opened SPY iron condor

- Regime: VIX 20.12, VIX3M 21.09 (contango, no stress), VIX 1y percentile 82.9 (rich). `regime` errors: none. BXM 2541.88, PUT 3673.26. `scan` (30 symbols, no errors): SPY 750.19 (iv30 15.505%, +/-33.35, IV rank 55.5), QQQ 673.385 (26.087%, rank 78.4), IWM 276.01 (rank 43.2), GLD 355.375 (rank 86.2).
- CLOSE 2026-11-02-QQQ-BPCS-1: 21_dte trigger. Closing debit $2.0775/sh vs $1.3925 credit; realized -$71.10 (incl. $2.60 fees). See ledger CLOSE.
- HOLD 2026-11-10-GLD-IC-1: mark -3.03 vs -2.87, P&L -$16.00, 35 DTE, no triggers.
- HOLD 2026-11-11-IWM-PCAL-1: mark 1.83 vs 1.6725, P&L +$78.75 (+9.4%), 35 DTE, no triggers.
- OPEN 2026-11-13-SPY-IC-1: SPY 711/701 put + 778/790 call iron condor, Dec-18, credit $3.0625/sh ($306.25), max loss $893.75 + $5.20 fees (under 3% cap ~$1,473), POP 63.6%. 3 of 5 new positions this week. Capital at risk $3,356.61 (6.8% NAV). See ledger OPEN.
- Interest accrued $5.59 (1 day at 4.5% on $45,378.16 unreserved cash). NAV $49,103.46 = cash $48,801.96 + GLD -$303.00 + IWM +$915.00 + SPY -$310.50 (all at mid, from the final `mark` run). Net Greeks from `price-spread` (GLD +6.63/+5.03/-16.11; IWM -8.1/+11.3/+56.8; SPY -6.46/+6.51/-34.01). IV recorded (30 symbols).

### 2026-11-12 — Cycle #30: all three positions held (no triggers); PASS

- Regime: VIX 17.59, VIX3M 19.33 (contango, no stress), VIX 1y percentile 57.9 (in between). `regime` errors: none. BXM 2572.34, PUT 3717.23. `scan` (30 symbols, no errors): SPY 760.35 (iv30 13.657%, IV rank 26.5), QQQ 691.71 (23.31%, rank 52.3), IWM 280.905 (rank 8.6), GLD 354.43 (24.129%, rank 100), NVDA/AVGO rank 100 (single stocks).
- HOLD 2026-11-02-QQQ-BPCS-1: mark -1.115 vs -1.3925, P&L +$27.75 (+19.9%), 22 DTE, no triggers (21 DTE fires 2026-11-13, next cycle).
- HOLD 2026-11-10-GLD-IC-1: mark -3.205 vs -2.87, P&L -$33.50 (-11.7%), 36 DTE, no triggers (GLD fell to 354.29; short put 345 is 9 below, stop at 2x credit = -$574).
- HOLD 2026-11-11-IWM-PCAL-1: mark 1.705 vs 1.6725, P&L +$16.25 (+1.9%), 36 DTE (front), no triggers.
- PASS on new trades: the book already holds a bullish index spread, a gold condor and an IWM calendar; the only rich IV (GLD) is already held and the rest of the rich names are single stocks with unchecked earnings. See ledger PASS. New positions this week: 2 of 5.
- Interest accrued $5.59 (1 day at 4.5% on $45,372.57 unreserved cash). NAV $49,122.27 = cash $48,701.77 + QQQ -$111.50 + GLD -$320.50 + IWM +$852.50 (all at mid). Net Greeks from `price-spread` (QQQ delta +3.89, theta +3.27, vega -6.61; GLD +6.64, +4.62, -15.5; IWM -18.1, +8.1, +59.45). IV recorded (30 symbols).

### 2026-11-11 — Cycle #29: QQQ and GLD held (both green); opened IWM put calendar

- Regime: VIX 17.66, VIX3M 19.62 (contango, no stress), VIX 1y percentile 58.7 (fear fell sharply on a broad rally). `regime` errors: none. BXM 2566.80, PUT 3708.38. `scan`: SPY 758.59 (iv30 13.842%, ±30.1, IV rank 29.4), QQQ 691.96 (22.628%, ±44.89, rank 45.9), IWM 282.60 (18.135%, ±14.69, rank 21.8), DIA 521.12 (13.489%, rank 19.0), GLD 367.09 (22.162%, ±23.32, rank 75.3), TLT 80.55 (rank 6.3); IV history 27 days.
- HOLD 2026-11-02-QQQ-BPCS-1: mark -1.07 vs -1.3925 entry, P&L +$32.25 (+23.2% of credit), 23 DTE, no triggers (50% target = +$69.63; 21 DTE on 2026-11-13).
- HOLD 2026-11-10-GLD-IC-1: mark -2.635 vs -2.87 entry, P&L +$23.50 (+8.2%), 37 DTE, no triggers.
- OPEN 2026-11-11-IWM-PCAL-1: IWM 270 put calendar, 5 contracts — SELL 2026-12-18 270P @2.7575, BUY 2027-01-15 270P @4.43, debit $1.6725/sh ($836.25). `price-spread` max loss $1,249.86 + $13.00 fees = $1,262.86, under the 3% cap ($1,474.60); qty 5 = floor($1,474.60 / $253.07), where $253.07 = $250.47 max loss + $2.60 fees per contract from the qty-1 run. POP 40.4%, breakevens 259.61 / 283.30 at front expiry. IWM IV rank 21.8 (cheap) → buy premium. ETF, no earnings check. Capital at risk now $3,323.61 (6.8% NAV, cap 25%). New positions this week: 2 of 5. See ledger OPEN.
- Interest accrued $5.85 (1 day at 4.5% on $47,459.33 unreserved cash). Open cash -$842.75 (debit $836.25 + $6.50 entry fees). NAV $49,153.18 = cash $48,696.18 + QQQ -$107.00 + GLD -$263.50 + IWM calendar +$827.50 (all at mid). Net Greeks from `price-spread` at today's quotes: QQQ (delta +3.84, theta +3.09, vega -6.68), GLD (delta -1.8, theta +6.03, vega -21.11), IWM (delta -19.15, theta +7.30, vega +58.85). IV recorded (30 symbols).
- Note: a second `mark` run after adding IWM showed QQQ -1.075 / GLD -2.62 (quotes ticked); NAV uses the first `mark` run of the cycle for QQQ/GLD. The HEAD commit "Cycle #47 (HEAVY)" edits a different portfolio file and is unrelated.

### 2026-11-10 — Cycle #28: QQQ spread held; opened GLD iron condor

- Regime: VIX 20.95, VIX3M 21.6 (contango, no stress), VIX 1y percentile 84.5 (rich). `regime` errors: none. BXM 2530.32, PUT 3657.25. `scan`: SPY 746.9 (iv30 16.306%, rank 68.0), QQQ 672.31 (25.125%, rank 69.3), GLD 370.46 (22.483%, ±23.88, rank 83.9); IV history is thin (26 days).
- HOLD 2026-11-02-QQQ-BPCS-1: mark -2.01 vs -1.3925 entry, P&L -$61.75 (-44.3% of credit), 24 DTE, no triggers (2x-credit stop = -$278.50).
- OPEN 2026-11-10-GLD-IC-1: GLD 345/335 put spread + 395/410 call spread, 2026-12-18, credit $2.87/sh, max loss $1,213 (+$5.20 fees, under the 3% cap of ~$1,471), POP 66.9%. See ledger OPEN. GLD is an ETF, so no earnings check applies.
- Interest accrued $5.97 (1 day at 4.5% on $48,381.96 unreserved cash). Open cash +$284.40 (credit $287 less $2.60 entry fees). NAV $49,032.58 = cash $49,533.08 + QQQ spread at mid -$201.00 + GLD condor at mid -$299.50. Net Greeks: QQQ spread (delta +5.68, theta +2.34, vega -6.25) + GLD condor (delta -4.6, theta +6.09, vega -21.43), from `price-spread`. IV recorded (30 symbols).
- Note: the HEAD commit "Cycle #46 (HEAVY)" edits a different file (`portfolio.md`) and is unrelated to this options portfolio.

### 2026-11-09 — Cycle #27: SPY put spread closed at 21 DTE (-$6.85); QQQ spread held; PASS

- Regime: VIX 20.52, VIX3M 21.45 (contango, stress ended), VIX 1y percentile 82.1 (rich). `regime` errors: none. BXM 2543.41, PUT 3675.92. `scan`: SPY 751.46 (iv30 16.194%, expected 30-day move ±34.89, IV rank 66.3), QQQ 678.07 (iv30 25.162%, ±48.91, rank 69.7); IV history only 25 days (thin). No cycle was logged for 2026-11-05.
- CLOSE 2026-10-30-SPY-BPCS-1: `21_dte` fired. SPY rebounded to 751.63, so the spread is back near break-even (mark -0.985 vs -0.96 entry). Closed via `price-spread` at fills 4.00 / 2.9975 (debit 1.0025/sh). Realized -$6.85 after $2.60 fees. See ledger CLOSE.
- HOLD 2026-11-02-QQQ-BPCS-1: mark -1.83 vs -1.3925 entry, P&L -$43.75 (-31.4% of credit), 25 DTE, no triggers (2x-credit stop = -$278.50).
- PASS on new trades: the open QQQ spread is already a bullish US-index bet; see ledger PASS.
- Interest accrued $17.63 (3 days at 4.5% on $47,661.88 unreserved cash). Close cash -$101.55. NAV $49,059.71 (cash $49,242.71 + QQQ spread at mid -$183.00). Net Greeks from `price-spread` of the QQQ spread. IV recorded (30 symbols).

### 2026-11-06 — Cycle #26: sell-off, VIX 24.22 backwardation (stress); both put spreads held (red, no trigger); PASS

- Regime: VIX 24.22, VIX3M 23.55 (backwardation = stress), VIX 1y percentile 92.1. `regime` errors: none. BXM 2506.22, PUT 3623.43. `scan`: SPY 740.24 (expected 30-day move ±38.93), QQQ 659.78 (±53.69), IWM 272.57, DIA 515.08; IV ranks 100 on all four (history only 23-24 days, thin). No cycle was logged for 2026-11-05.
- HOLD 2026-10-30-SPY-BPCS-1: mark -1.695 vs -0.96 entry, P&L -$73.50 (-76.6% of credit), 24 DTE, no triggers (2x-credit stop = -$192; 21 DTE is 2026-11-09, so it fires next trading day).
- HOLD 2026-11-02-QQQ-BPCS-1: mark -3.005 vs -1.3925 entry, P&L -$161.25 (-115.8% of credit), 28 DTE, no triggers (2x-credit stop = -$278.50).
- PASS on new trades: stress halves the loss cap (1.5% NAV) and both open trades are already bullish and losing; a third would stack the same bet. See ledger PASS.
- Interest accrued $11.75 (2 days at 4.5% on $47,650.13 unreserved cash). NAV $48,856.63 (cash $49,326.63 + spreads at mid -$470.00). Net Greeks from `price-spread` runs of the open spreads. IV recorded (30 symbols).

### 2026-11-04 — Cycle #25: both put spreads held (SPY +45%, QQQ +9%); PASS

- Regime: VIX 17.50, VIX3M 19.35 (contango, no stress), VIX 1y percentile 56.7 (in between). `regime` errors: none. BXM 2574.36, PUT 3720.84. `scan`: all 30 symbols loaded. SPY 765.89 (iv30 13.636%, IV rank 42.6), QQQ 693.11 (iv30 22.967%, IV rank 81.6), IWM IV rank 25.8, DIA 28.0 (n about 23 days, thin).
- HOLD 2026-10-30-SPY-BPCS-1: mark -0.525 vs -0.96 entry, P&L +$43.50 (+45.3% of credit), 26 DTE, no triggers (50% target = +$48 not yet reached; 21 DTE is 2026-11-09).
- HOLD 2026-11-02-QQQ-BPCS-1: mark -1.27 vs -1.3925 entry, P&L +$12.25 (+8.8%), 30 DTE, no triggers.
- PASS on new trades: in-between regime and both open trades are bullish US-index put spreads; a third would stack the same bet. See ledger PASS.
- Interest accrued $5.87 (1 day at 4.5% on $47,644.26 unreserved cash). NAV $49,135.38 (cash $49,314.88 - spreads $179.50 at mid). Net Greeks from `price-spread` runs of the open spreads. IV recorded.

### 2026-11-03 — Cycle #24: both put spreads held (no triggers); PASS

- Regime: VIX 20.34, VIX3M 21.08 (contango, no stress), VIX 1y percentile 83.3 (rich). The first `regime` call hit Cboe HTTP 429 (VIX null, stress unknown); a retry returned every field, so the cycle ran normally. `mark` also hit 429 on both positions at first; a retry after 20s succeeded. `scan`: 14 of 30 symbols (incl. SPY) hit 429 and were not scanned.
- HOLD 2026-10-30-SPY-BPCS-1: mark -0.985 vs -0.96 entry, P&L -$2.50 (-2.6%), 27 DTE, no triggers.
- HOLD 2026-11-02-QQQ-BPCS-1: mark -1.715 vs -1.3925 entry, P&L -$32.25 (-23.2% of credit), 31 DTE, no triggers (2x-credit stop = -$278.50 not close).
- PASS on new trades: both open trades are bullish put spreads on US indexes and both are slightly red as SPY/QQQ fell; a third would stack the same bet, and SPY, DIA and several others could not be scanned today. See ledger PASS.
- Interest accrued $5.87 (1 day at 4.5% on $47,638.39 unreserved cash). NAV $49,039.01 (cash $49,309.01 - spreads $270.00 at mid). Net Greeks from `price-spread` runs of the open spreads. IV recorded.

### 2026-11-02 — Cycle #23: SPY spread +18%, opened QQQ bull put credit spread

- Regime: VIX 18.91, VIX3M 20.38 (contango, no stress), VIX 1y percentile 74.6 (rich, favors selling premium). `regime` errors: none. `scan`: 6 of 30 symbols (XLE, GLD, NVDA, AMZN, AMD, F) hit Cboe HTTP 429 and were not scanned.
- HOLD 2026-10-30-SPY-BPCS-1: mark 0.785 vs 0.96 credit, P&L +$17.50 (+18.2%), 28 DTE, no triggers (50% target not reached; 21 DTE is 2026-11-09).
- NEW 2026-11-02-QQQ-BPCS-1: QQQ 650/640 Dec-04 put credit spread, 1 lot, credit $1.3925, max loss $860.75 (+$2.60 fees) ≤ 3% NAV; capital at risk now 3.4% NAV. QQQ IV rank 98.8, short delta 0.205, prob. profit 77.4%. Different underlying from the SPY spread, but still correlated bullish exposure.
- Considered IWM 268/262 put spread: rejected, `all_legs_liquid: false` (long leg open interest 414 < 500). Only 1 trade today.
- Interest accrued $17.88 (3 days at 4.5% on $48,343.31). Entry fee $1.30; cash +$139.25 credit. NAV $49,083.14 (cash $49,303.14 + spreads at mid -$220.00). Net Greeks from `price-spread` runs. IV recorded (30 symbols).

### 2026-10-30 — Cycle #22: SPY put spread closed at 21 DTE (-$162.20); opened new SPY Nov-30 put spread

- Regime: VIX 20.17, VIX3M 21.06 (contango, no stress), VIX 1y percentile 82.9 (rich). `regime` errors: none. BXM 2549.24, PUT 3685.55. SPY fell to 757.11 (from 769.89), iv30 15.251%, expected 30-day move ±$33.10. IV history 20 days; SPY IV rank 100 (n=20, thin), so the VIX percentile is the cross-check.
- CLOSE 2026-10-19-SPY-BPCS-1: `21_dte` fired (mark -1.86 vs -1.1025 entry, -$151.50 at mid). Closed via `price-spread` at fills 8.3875 / 6.50 (debit 1.8875/sh). Realized -$162.20 after $5.20 fees. Stop (-$441) not hit. See ledger CLOSE.
- NEW 2026-10-30-SPY-BPCS-1: SPY Nov-30 723/714 put credit spread, 1 lot, credit $0.96/sh ($96), max loss $804 (+$2.60 fees) = 1.6% NAV ≤ 3% cap; short delta 0.199, 31 DTE, all legs liquid, POP 78.5%. Capital at risk 1.6% NAV. 1 new position this week. SPY is an ETF, no earnings check. Only one trade: the rest of the universe is equity-correlated.
- Interest accrued $5.92 (1 day at 4.5% on $48,047.29). Close cash -$380.10; open cash +$94.70. NAV $49,049.31 (cash $49,147.31 - spread $98.00 at mid). Net Greeks from `price-spread`. IV recorded (30 symbols).

### 2026-10-29 — Cycle #21: SPY put spread held (+12.9%, 22 DTE, no trigger yet); PASS

- Regime: VIX 16.37, VIX3M 18.91 (contango, no stress), VIX 1y percentile 36.5 (in between, leaning low). IV history 19 days (<20), so VIX percentile is the proxy. SPY iv30 12.534%, expected 30-day move ±$27.67.
- HOLD 2026-10-19-SPY-BPCS-1: mark -0.96 vs -1.1025 entry, P&L +$28.50 (+12.9% of credit), 22 DTE, no triggers. The 21-DTE trigger fires at tomorrow's cycle: next decision is close or roll.
- PASS on new trades: in-between regime, and the only open trade is a bullish SPY bet; anything else is equity-correlated. See ledger entry.
- Interest accrued $5.92 (1 day at 4.5% on $48,041.37 unreserved cash). NAV $49,234.79 (cash $49,426.79 - spread $192.00 at mid). Net Greeks from `price-spread` of the open spread (qty 2).

### 2026-10-28 — Cycle #20: SPY put spread held (+13.4%, no trigger); PASS

- Regime: VIX 17.30, VIX3M 19.32 (contango, no stress), VIX 1y percentile 53.6 (in between). IV history 18 days (<20), so VIX percentile is the proxy. `regime` errors: none. BXM 2576.85, PUT 3724.35. SPY 771.42, iv30 13.224%, expected 30-day move ±$29.25.
- HOLD 2026-10-19-SPY-BPCS-1: mark -0.955 vs -1.1025 entry, P&L +$29.50 (+13.4% of credit), 23 DTE, no triggers (50% target = +$110 not reached; 2x-credit stop far away). 21 DTE arrives 2026-10-30: close or roll then.
- PASS on new trades: in-between regime, and the only open trade is a bullish SPY bet; anything else in the universe is equity-correlated. See ledger PASS.
- Interest accrued $5.92 (1 day at 4.5% on $48,035.45 unreserved cash). NAV $49,229.87 (cash $49,420.87 - spread $191.00 at mid). Net Greeks from `price-spread` qty 2. IV recorded (30 symbols).

### 2026-10-27 — Cycle #19: SPY put spread held (+5.7%, no trigger); PASS

- Regime: VIX 17.54, VIX3M 19.46 (contango, no stress), VIX 1y percentile 56.7 (in between). IV history 17 days (<20), so VIX percentile is the proxy. `regime` errors: none. BXM 2574.27, PUT 3720.74. SPY 770.69, iv30 13.541%, expected 30-day move ±$29.92.
- HOLD 2026-10-19-SPY-BPCS-1: mark -1.04 vs -1.1025 entry, P&L +$12.50 (+5.7% of credit), 24 DTE, no triggers (50% target, 2x-credit stop not reached; 21 DTE arrives 2026-10-30: close or roll then).
- PASS on new trades: in-between regime gives no edge and the only open trade is a bullish SPY short-premium bet; a new trade would be correlated. See ledger PASS.
- Interest accrued $5.92 (1 day at 4.5% on $48,029.53 unreserved cash). NAV $49,206.95 (cash $49,414.95 - spread $208.00 at mid). Net Greeks from `price-spread` qty 2. IV recorded (30 symbols).

### 2026-10-26 — Cycle #18: SPY put spread held (-22.0%, no trigger); PASS

- Regime: VIX 18.32, VIX3M 19.90 (contango, no stress), VIX 1y percentile 65.9 (leaning to selling). IV history 16 days (<20), so VIX percentile is the proxy. `regime` errors: none. BXM 2563.82, PUT 3706.32. SPY 765.19, iv30 14.087%, expected 30-day move ±$30.90.
- HOLD 2026-10-19-SPY-BPCS-1: mark -1.345 vs -1.1025 entry, P&L -$48.50 (-22.0% of credit), 25 DTE, no triggers (stop at 2x credit = -$441; 50% target and 21 DTE (2026-10-30) not reached). 21 DTE arrives 2026-10-30: close or roll then.
- PASS on new trades: the percentile favors selling, but the only open trade is a red bullish SPY bet and the rest of the universe is equity-correlated; a new trade would add the same risk. See ledger PASS.
- Interest accrued $17.76 (3 days at 4.5% on $48,011.77 unreserved cash). NAV $49,140.03 (cash $49,409.03 - spread $269.00 at mid). Net Greeks from `price-spread` qty 2. IV recorded (30 symbols).

### 2026-10-23 — Cycle #17: SPY put spread held (-38.8%, no trigger); PASS

- Regime: VIX 19.16, VIX3M 20.39 (contango, no stress), VIX 1y percentile 77.0 (leaning to selling). IV history 15 days (<20), so VIX percentile is the proxy. `regime` errors: none. BXM 2557.29, PUT 3695.78. SPY 762.935, iv30 14.549%, expected 30-day move ±$31.82.
- HOLD 2026-10-19-SPY-BPCS-1: mark -1.53 vs -1.1025 entry, P&L -$85.50 (-38.8% of credit), 28 DTE, no triggers (stop at 2x credit = -$441; 50% target and 21 DTE not reached).
- PASS on new trades: the percentile favors selling, but the only open trade is a red bullish SPY bet and every other universe name is equity-correlated; a new trade would average down the same risk. See ledger PASS.
- Interest accrued $5.92 (1 day at 4.5% on $48,005.85 unreserved cash). NAV $49,085.27 (cash $49,391.27 - spread $306.00 at mid). Net Greeks from `price-spread` qty 2. IV recorded (30 symbols).

### 2026-10-22 — Cycle #16: SPY put spread held (-28.3%, no trigger); PASS

- Regime: VIX 18.31, VIX3M 19.74 (contango, no stress), VIX 1y percentile 66.7 (leaning to selling). IV history 14 days (<20), so VIX percentile is the proxy. `regime` errors: none. BXM 2560.22, PUT 3701.16. SPY 764.915, iv30 14.198%, expected 30-day move ±$31.14.
- HOLD 2026-10-19-SPY-BPCS-1: mark -1.415 vs -1.1025 entry, P&L -$62.50 (-28.3% of credit), 29 DTE, no triggers (stop at 2x credit = -$441; 50% profit target and 21 DTE far away).
- PASS on new trades: percentile favors selling, but SPY fell ~1% and our only position is already a bullish SPY short-premium bet that is red; every other universe name is equity-correlated, so a new trade would be averaging down on the same risk. See ledger PASS.
- Interest accrued $5.92 (1 day at 4.5% on $47,999.93 unreserved cash). NAV $49,102.35 (cash $49,385.35 - spread $283.00 at mid). Net Greeks from `price-spread` qty 2. IV recorded (30 symbols).

### 2026-10-21 — Cycle #15: SPY put spread held (+11.1%, no trigger); PASS

- Regime: VIX 16.69, VIX3M 18.70 (contango, no stress), VIX 1y percentile 42.5 (in between). IV history 13 days (<20), so VIX percentile is the proxy. `regime` errors: none. BXM 2573.81, PUT 3720.49. SPY 772.70, iv30 12.985%, expected 30-day move ±$28.77.
- HOLD 2026-10-19-SPY-BPCS-1: mark -0.98 vs -1.1025 entry, P&L +$24.50 (+11.1%), 30 DTE, no triggers (50% profit target, 2x-credit stop and 21 DTE all far away).
- PASS on new trades: in-between regime gives no clear edge, and the open trade is already a bullish short-premium bet on the US index; a second correlated trade would double the same risk. See ledger PASS.
- Interest accrued $5.92 (1 day at 4.5% on $47,994.01 unreserved cash). NAV $49,183.43 (cash $49,379.43 - spread $196.00 at mid). Net Greeks from `price-spread` qty 2. IV recorded (30 symbols).

### 2026-10-20 — Cycle #14: SPY put spread held (-1.1%, no trigger); PASS

- Regime: VIX 17.73, VIX3M 19.16 (contango, no stress), VIX 1y percentile 60.3 (in between, leaning to selling). IV history 12 days (<20), so VIX percentile is the proxy. `regime` errors: none. BXM 2568.35, PUT 3712.74. SPY 769.87, iv30 13.28%, expected 30-day move ±$29.31.
- HOLD 2026-10-19-SPY-BPCS-1: mark -1.115 vs -1.1025 entry, P&L -$2.50 (-1.1%), 31 DTE, no triggers (50% profit target, 2x-credit stop and 21 DTE all far away).
- PASS on new trades: capacity is fine (1 new position this week, capital at risk 2.8% NAV), but the only open trade is already a bullish short-premium bet on the US index, and one day in nothing has changed. A second put spread on SPY or a correlated name would double the same risk. See ledger PASS.
- Interest accrued $5.92 (1 day at 4.5% on $47,988.09 unreserved cash). NAV $49,150.51 (cash $49,373.51 - spread $223.00 at mid). Net Greeks from `price-spread` qty 2. IV recorded (30 symbols).

### 2026-10-19 — Cycle #13: opened SPY bull put credit spread (2 lots)

- Regime: VIX 17.55, VIX3M 19.16 (contango, no stress), VIX 1y percentile 58.3 (in between, leaning to selling). IV history 11 days (<20), so VIX percentile is the proxy. `regime` errors: none. BXM 2568.19 and PUT 3711.99.
- No open positions at start (`mark` empty), nothing to manage.
- NEW 2026-10-19-SPY-BPCS-1: SPY Nov-20 748/740 put credit spread, 2 lots, credit $1.1025/sh ($220.50), max loss $1,379.50 (+$5.20 fees) = 2.8% NAV ≤ 3% cap; short leg delta 0.25, 32 DTE, all legs liquid, POP 74.2%. 1 new position this week. SPY is an ETF so no earnings check. One trade only; a second would add correlated risk.
- Interest accrued $18.17 (3 days at 4.5% on $49,131.52). Entry cash +$217.90 ($220.50 credit − $2.60 fee). NAV $49,144.59 (cash $49,367.59 − spread $223.00 at mid). Net Greeks from `price-spread` qty 2. IV recorded (30 symbols).

### 2026-10-16 — Cycle #12: SPY spread closed at 21 DTE (-$226.60); no open positions; PASS

- Regime: `regime` exit 0 but VIX, VIX3M, term structure, stress and VIX percentile all null (Cboe HTTP 429). BXM 2579.50 and PUT 3703.48 loaded. Unknown stress is treated as stress: no new single-stock short premium, per-position cap halved to 1.5% NAV. IV history 10 days (<20), and no VIX percentile this cycle, so IV rank is unavailable; no regime read.
- CLOSE 2026-10-02-SPY-BCDS-1: `21_dte` fired (mark 7.48 vs 9.70 entry, -$222.00 at mid). Closed via `price-spread` at fills 8.0475 / 0.5875 (credit 7.46/sh). Realized -$226.60 after $2.60 fees. Not rolled: SPY ($768.93) is below the long 773 strike and a roll would be a fresh bullish bet without a regime read. See ledger CLOSE.
- PASS on new trades: stress unknown, no regime read, and we have just closed the only position. See ledger PASS.
- Interest accrued $5.96 (1 day at 4.5% on $48,380.86). Close cash +$744.70 (credit $746.00 - $1.30 exit fee). NAV $49,131.52 (all cash). IV recorded (30 symbols).

### 2026-10-15 — Cycle #11: SPY spread -11.3%, no trigger (21 DTE tomorrow); PASS

- Regime: VIX 16.75, VIX3M 18.65 (contango, no stress), VIX 1y percentile 44.0 (in between). IV history 9 days, so VIX percentile is the proxy. `regime` errors: none.
- HOLD 2026-10-02-SPY-BCDS-1: mark 8.605 vs 9.70 entry, P&L -$109.50 (-11.3%), 22 DTE, no triggers. 21 DTE arrives 2026-10-16: close or roll then.
- PASS on new trades: in-between regime gives no edge, and the only holding is a bullish SPY bet already slightly red. See ledger PASS.
- Interest accrued $5.96 (1 day at 4.5% on $48,374.90). NAV $49,241.36 (cash $48,380.86 + SPY spread $860.50 at mid). Net Greeks from `price-spread`. IV recorded (30 symbols).

### 2026-10-14 — Cycle #10: QQQ spread stopped out (-$731.35); SPY spread -7.7%, no trigger; PASS

- Regime: VIX 16.19, VIX3M 18.42 (contango, no stress), VIX 1y percentile 33.7. IV history 8 days, so VIX percentile is the proxy. `regime` errors: none.
- CLOSE 2026-10-05-QQQ-BCDS-1: `stop_loss` fired (mark 3.56 vs 10.8325 entry, -67.1%). Closed via `price-spread` at fills 4.00 / 0.455 (credit 3.545/sh). Realized -$731.35 after $2.60 fees. See ledger CLOSE.
- HOLD 2026-10-02-SPY-BCDS-1: mark 8.95 vs 9.70 entry, P&L -$75.00 (-7.7%), 23 DTE, no triggers. 21 DTE arrives 2026-10-16: close or roll then.
- PASS on new trades: just stopped out of a bullish bet; no revenge trade, and VIX percentile does not favor selling premium. See ledger PASS.
- Interest accrued $5.92 (1 day at 4.5% on $48,015.78). Close cash +$353.20 (credit $354.50 - $1.30 exit fee). NAV $49,269.90 (cash $48,374.90 + SPY spread $895.00 at mid). Net Greeks from `price-spread`. IV recorded (30 symbols).

### 2026-10-13 — Cycle #9: QQQ spread -46.5% (stop is -50%), SPY spread +20.7%, no triggers; PASS

- Regime: VIX 15.44, VIX3M 18.03 (contango, no stress), VIX 1y percentile 18.7 → cheap options. IV history only 7 days, so the VIX percentile is the proxy. `regime` errors: none.
- HOLD 2026-10-02-SPY-BCDS-1: mark 11.705 vs 9.70 entry, P&L +$200.50 (+20.7%), 24 DTE, no triggers.
- HOLD 2026-10-05-QQQ-BCDS-1: mark 5.795 vs 10.8325 entry, P&L -$503.75 (-46.5%), 24 DTE, no triggers. The -50% stop sits at a mark of about 5.416, so it is within about 0.38/sh ($38). Both hit 21 DTE on 2026-10-16: close or roll then; a stop hit before that closes QQQ.
- PASS on new trades: same correlated bullish bet; QQQ is nearly stopped out, and adding more would be averaging down. See ledger PASS entry.
- Interest accrued $5.92 (1 day at 4.5% on $48,009.86). NAV $49,765.78 (cash $48,015.78 + positions $1,750.00 at mid). Net Greeks summed from `price-spread` runs. IV recorded (30 symbols).

### 2026-10-12 — Cycle #8: SPY spread +30.1%, QQQ spread -31.0%, no triggers; PASS

- Regime: VIX 15.14, VIX3M 17.87 (contango, no stress), VIX 1y percentile 13.1 → cheap options. IV history only 6 days, so the VIX percentile is the proxy. `regime` errors: none.
- HOLD 2026-10-02-SPY-BCDS-1: mark 12.62 vs 9.70 entry, P&L +$292.00 (+30.1%), 25 DTE, no triggers.
- HOLD 2026-10-05-QQQ-BCDS-1: mark 7.475 vs 10.8325 entry, P&L -$335.75 (-31.0%), 25 DTE, no triggers (stop is -50% of debit, i.e. mark ~5.42). Both hit 21 DTE on 2026-10-16: close or roll then.
- PASS on new trades: same correlated bullish bet already held. See ledger PASS entry.
- Interest accrued $17.75 (3 days at 4.5% on $47,992.11). NAV $50,019.36 (cash $48,009.86 + positions $2,009.50 at mid). Net Greeks summed from `price-spread` runs. IV recorded (30 symbols).

### 2026-10-09 — Cycle #7: SPY spread +24.9%, QQQ spread -19.9% (index split), no triggers; PASS

- Regime: VIX 14.88, VIX3M 17.88 (contango, no stress), VIX 1y percentile 8.3 → very cheap options. IV history only 5 days, so the VIX percentile is the proxy. `regime` errors: none.
- HOLD 2026-10-02-SPY-BCDS-1: mark 12.12 vs 9.70 entry, P&L +$242.00 (+24.9%), 28 DTE, no triggers.
- HOLD 2026-10-05-QQQ-BCDS-1: mark 8.68 vs 10.8325 entry, P&L -$215.25 (-19.9%), 28 DTE, no triggers (stop is -50% of debit, i.e. mark ~5.42).
- PASS on new trades: still one correlated bullish bet, now split (SPY up, QQQ down). See ledger PASS entry.
- Interest accrued $5.92 (1 day at 4.5% on $47,986.19). NAV $50,072.11 (cash $47,992.11 + positions $2,080.00 at mid). Net Greeks summed from `price-spread` runs. IV recorded (30 symbols).

### 2026-10-08 — Cycle #6: market slipped again, SPY spread +15.6%, QQQ spread -5.2%, no triggers; PASS

- Regime: VIX 15.48, VIX3M 18.05 (contango, no stress), VIX 1y percentile 19.0 → cheap options. IV history only 4 days, so the VIX percentile is the proxy. `regime` errors: none.
- HOLD 2026-10-02-SPY-BCDS-1: mark 11.21 vs 9.70 entry, P&L +$151.00 (+15.6%), 29 DTE, no triggers.
- HOLD 2026-10-05-QQQ-BCDS-1: mark 10.27 vs 10.8325 entry, P&L -$56.25 (-5.2%), 29 DTE, no triggers (stop is -50% of debit).
- PASS on new trades: still the same correlated bullish bet; QQQ is now slightly red. See ledger PASS entry.
- Interest accrued $5.92 (1 day at 4.5% on $47,980.27). NAV $50,134.19 (cash $47,986.19 + positions $2,148.00 at mid). Net Greeks summed from `price-spread` runs. IV recorded.

### 2026-10-07 — Cycle #5: market dipped, both spreads still green, no triggers; PASS

- Regime: VIX 15.35, VIX3M 17.87 (contango, no stress), VIX 1y percentile 15.9 → cheap options; IV history only 3 days so the VIX percentile is the proxy. `regime` errors: none.
- HOLD 2026-10-02-SPY-BCDS-1: mark 11.975 vs 9.70 entry, P&L +$227.50 (+23.5%), 30 DTE, no triggers.
- HOLD 2026-10-05-QQQ-BCDS-1: mark 11.43 vs 10.8325 entry, P&L +$59.75 (+5.5%), 30 DTE, no triggers.
- PASS on new trades: both holdings are the same bullish Nov-06 index bet; a third adds correlated risk. See ledger PASS entry.
- Interest accrued $5.91 (1 day at 4.5% on $47,974.36). NAV $50,320.77 (positions marked at mid; cash $47,980.27 + $2,340.50). Net Greeks summed from `price-spread` runs. IV recorded (30 symbols).

### 2026-10-06 — Cycle #4: both spreads up, no triggers; PASS on new trades

- Regime: VIX 15.23, VIX3M 17.79 (contango, no stress), VIX 1y percentile 13.9 → very cheap options, lean to buying premium. IV history still only 2 days, so the VIX percentile is the proxy.
- HOLD 2026-10-02-SPY-BCDS-1: mark 13.815 vs 9.70 entry, P&L +$411.50 (+42.4%), 31 DTE, no triggers (profit target +100%).
- HOLD 2026-10-05-QQQ-BCDS-1: mark 13.085 vs 10.8325 entry, P&L +$225.25 (+20.8%), 31 DTE, no triggers.
- PASS on new trades: both open positions are the same bullish Nov-06 index bet; a third would stack correlated delta right after a sharp rally. See ledger PASS entry.
- Interest accrued $5.91 (1 day at 4.5% on $47,968.45). NAV $50,664.36 (positions marked at mid). Net Greeks summed from `price-spread` runs of each position.

### 2026-10-05 — Cycle #3: SPY spread +12.5%, opened QQQ bull call debit spread

- Regime: VIX 15.57, VIX3M 18.06 (contango, no stress), VIX 1y percentile 18.3 → still cheap options, lean to buying premium. IV history only 1 day, so VIX percentile is the proxy.
- HOLD 2026-10-02-SPY-BCDS-1: mark 10.915 vs 9.70 entry, P&L +$121.50, 32 DTE, no triggers (profit target is +100%).
- NEW 2026-10-05-QQQ-BCDS-1: QQQ 760/790 Nov-06 call debit spread, 1 lot, debit $10.83, max loss $1,083 (+$2.60 fees) ≤ 3% NAV; total capital at risk 4.1% NAV. Second index-ETF bull spread is correlated with SPY; kept to 1 trade and small size. Both positions are on the same Nov-06 expiry and the same direction.
- Interest accrued $18.14 (3 days at 4.5% on $49,034.86). Entry fee $1.30. NAV $50,139.45 (QQQ marked at mid 10.795).
- Net Greeks summed from `price-spread` runs of each position at current quotes.

### 2026-10-02 — Cycle #2: Cboe back online; opened SPY bull call debit spread

- Regime: VIX 15.65, VIX3M 18.24 (contango, no stress), VIX 1y percentile 18.7 → cheap options, lean to buying premium. IV history has 0 days, so the VIX percentile is the proxy. BXM/PUT base levels recorded today.
- No open positions to manage (`mark` empty at start).
- NEW 2026-10-02-SPY-BCDS-1: SPY 773/800 Nov-06 call debit spread, 1 lot, debit $9.70, max loss $970 (+$2.60 fees), 1.9% of NAV. Only 1 trade today — one clean low-IV trade is enough.
- Interest accrued $6.16 (1 day at 4.5% on $50,000 cash). NAV $50,001.86 (spread marked at 9.67 mid).

### 2026-10-01 — Cycle #1 (degraded): Cboe unreachable, no trades

- `regime` failed entirely: every Cboe fetch (VIX, VIX3M, BXM, PUT) returned `Tunnel connection failed: 403 Forbidden` from the sandbox proxy. Degraded mode per routine rules: no new positions opened.
- `mark` ran (exit 0) but there are no open positions, so nothing to manage and no triggers.
- NAV carried at the starting $50,000.00 (all cash; no interest accrued since inception is today). BXM/PUT/VIX base levels could NOT be recorded — they are left blank rather than guessed; set them on the first cycle with working data.
