# Options Learning Ledger

Every decision this portfolio makes — opening, adjusting, closing, or choosing
*not* to trade — is explained here for a beginner. Each entry shows the market
context, why this strategy beat the alternatives, the exact trade, what can go
wrong, and one or two new concepts. Every number comes from the `Reproduce:`
command in the entry; re-running it re-prices against the quotes available
when re-run, which may differ from the cycle's quotes. Sources for the
concepts: `RESOURCES.md`.

Entries on closed trades end with **Your reflection** — left empty for you.

## Primer

Read once before the first entry. Definitions paraphrase the Options Industry
Council (optionseducation.org) and the OCC's *Characteristics and Risks of
Standardized Options* (theocc.com) — see RESOURCES.md.

- **Option** — a contract giving the buyer the *right*, not the obligation, to
  buy or sell an underlying asset at a set price before or on a set date. The
  seller takes on the matching *obligation*.
- **Call / Put** — a call is the right to *buy*; a put is the right to *sell*.
- **Strike** — the price at which the option lets you buy (call) or sell (put).
- **Expiration** — the last day the option exists. **DTE** = days to expiration.
- **Premium** — the price of the option, quoted per share. One US equity option
  contract covers **100 shares**, so a $1.50 premium costs $150 per contract.
- **Bid / Ask / Mid** — the highest price buyers are paying, the lowest sellers
  are asking, and the midpoint. The gap is a cost you pay when trading.
- **In / at / out of the money** — whether exercising right now would be worth
  something (ITM), be break-even (ATM), or be worthless (OTM).
- **Intrinsic vs. extrinsic value** — intrinsic is what the option is worth if
  exercised now; extrinsic ("time value") is everything above that, and it
  decays to zero by expiration.
- **Long vs. short** — buying an option (long) risks the premium paid; selling
  one (short) collects premium but takes on the obligation. This portfolio only
  sells options when a bought option caps the risk.

## Concept Index

| Concept | First explained in |
|---|---|
| Premium & breakeven | [2026-10-02 OPEN SPY](#2026-10-02--open-spy-bull-call-debit-spread-cycle-2) |
| Vertical spreads (debit) | [2026-10-02 OPEN SPY](#2026-10-02--open-spy-bull-call-debit-spread-cycle-2) |
| Delta | [2026-10-05 OPEN QQQ](#2026-10-05--open-qqq-bull-call-debit-spread-cycle-3) |
| Theta | [2026-10-05 OPEN QQQ](#2026-10-05--open-qqq-bull-call-debit-spread-cycle-3) |
| Implied volatility | [2026-10-06 PASS](#2026-10-06--pass-cycle-4) |
| Expected move | [2026-10-06 PASS](#2026-10-06--pass-cycle-4) |
| Vega | [2026-10-07 PASS](#2026-10-07--pass-cycle-5) |
| IV rank | [2026-10-08 PASS](#2026-10-08--pass-cycle-6) |
| Probability of profit | [2026-10-08 PASS](#2026-10-08--pass-cycle-6) |
| Credit vs debit | [2026-10-09 PASS](#2026-10-09--pass-cycle-7) |
| Volatility risk premium | [2026-10-09 PASS](#2026-10-09--pass-cycle-7) |
| Gamma & why 21 DTE | [2026-10-12 PASS](#2026-10-12--pass-cycle-8) |
| Skew | [2026-10-13 PASS](#2026-10-13--pass-cycle-9) |
| Stop-loss | [2026-10-14 CLOSE QQQ](#2026-10-14--close-qqq-bull-call-debit-spread-cycle-10) |
| Rolling | [2026-10-14 CLOSE QQQ](#2026-10-14--close-qqq-bull-call-debit-spread-cycle-10) |
| Term structure (contango/backwardation) | [2026-10-16 PASS](#2026-10-16--pass-cycle-12) |
| Credit vertical spread (bull put) | [2026-10-19 OPEN SPY](#2026-10-19--open-spy-bull-put-credit-spread-cycle-13) |
| Risk/reward ratio vs. win rate | [2026-10-19 OPEN SPY](#2026-10-19--open-spy-bull-put-credit-spread-cycle-13) |
| Correlation & concentration | [2026-10-20 PASS](#2026-10-20--pass-cycle-14) |
| Profit target (the 50% rule) | [2026-10-21 PASS](#2026-10-21--pass-cycle-15) |
| Mark-to-market (paper loss vs realized loss) | [2026-10-22 PASS](#2026-10-22--pass-cycle-16) |
| Liquidity (open interest & bid-ask width) | [2026-10-23 PASS](#2026-10-23--pass-cycle-17) |
| Assignment risk (why we close before expiration) | [2026-10-26 PASS](#2026-10-26--pass-cycle-18) |
| Short-leg delta as a rough chance of finishing in the money | [2026-10-27 PASS](#2026-10-27--pass-cycle-19) |
| Opportunity cost of waiting (cash earns interest) | [2026-10-28 PASS](#2026-10-28--pass-cycle-20) |
| Time-decay curve (why selling premium gains slowly at first) | [2026-10-29 PASS](#2026-10-29--pass-cycle-21) |
| Sunk cost (past losses don't change the next decision) | [2026-10-30 CLOSE SPY](#2026-10-30--close-spy-bull-put-credit-spread-cycle-22) |
| Strike distance vs. credit (cushion costs premium) | [2026-10-30 OPEN SPY](#2026-10-30--open-spy-bull-put-credit-spread-cycle-22) |
| Sizing by max loss (why qty is 1) | [2026-11-02 OPEN QQQ](#2026-11-02--open-qqq-bull-put-credit-spread-cycle-23) |
| Relative IV rank (shopping for the richest premium) | [2026-11-02 OPEN QQQ](#2026-11-02--open-qqq-bull-put-credit-spread-cycle-23) |
| Missing data means wait (rate limits) | [2026-11-03 PASS](#2026-11-03--pass-cycle-24) |
| Volatility drop helps sellers (short vega pays when IV falls) | [2026-11-04 PASS](#2026-11-04--pass-cycle-25) |
| Stress regime (smaller size when VIX > VIX3M) | [2026-11-06 PASS](#2026-11-06--pass-cycle-26) |
| Round-trip fees (small costs add up) | [2026-11-09 CLOSE SPY](#2026-11-09--close-spy-bull-put-credit-spread-cycle-27) |
| Rule-based exits survive reversals | [2026-11-09 PASS](#2026-11-09--pass-cycle-27) |
| Iron condor (selling both sides of a range) | [2026-11-10 OPEN GLD](#2026-11-10--open-gld-iron-condor-cycle-28) |
| Diversifying across asset classes (gold vs stocks) | [2026-11-10 OPEN GLD](#2026-11-10--open-gld-iron-condor-cycle-28) |
| Calendar spread (time spread) | [2026-11-11 OPEN IWM](#2026-11-11--open-iwm-put-calendar-cycle-29) |
| Portfolio net delta (hedging one trade with another) | [2026-11-11 OPEN IWM](#2026-11-11--open-iwm-put-calendar-cycle-29) |
| Correlation (two trades, one bet) | [2026-11-16 OPEN QQQ](#2026-11-16--open-qqq-iron-condor-cycle-32) |
| Net portfolio vega (a book that is not all short vega) | [2026-11-17 PASS](#2026-11-17--pass-cycle-33) |
| Breached short strike (defined risk caps the damage) | [2026-11-18 PASS](#2026-11-18--pass-cycle-34) |
| Settlement at expiration (intrinsic value) | [2026-12-08 PASS](#2026-12-08--pass-cycle-47) |
| Option chain (the full menu of strikes and expiries) | [2026-12-09 PASS](#2026-12-09--pass-cycle-48) |
| Mid price and the fill haircut | [2026-12-09 PASS](#2026-12-09--pass-cycle-48) |
| Stale marks (a carried price is an old answer) | [2026-12-10 PASS](#2026-12-10--pass-cycle-49) |
| Pin risk (expiry-week uncertainty near a short strike) | [2026-12-10 PASS](#2026-12-10--pass-cycle-49) |
| Calendar days vs trading days (why DTE counts weekends) | [2026-12-11 PASS](#2026-12-11--pass-cycle-50) |
| Gap risk (a stop can be jumped between observations) | [2026-12-11 PASS](#2026-12-11--pass-cycle-50) |
| Error band on NAV (a total built from old prices is a range, not a point) | [2026-12-21 PASS](#2026-12-21--pass-cycle-56) |
| Leftover leg (what a calendar becomes after its front leg expires) | [2026-12-22 PASS](#2026-12-22--pass-cycle-57) |

## Entries

### 2026-12-28 — PASS (Cycle #60)
**Decision:** Open nothing. Keep holding the expired positions unsettled and the surviving IWM puts unpriced, even though their time-based exit point has now arrived.
**Market context in plain words:** Monday 12-28 is the first trading day after the Christmas holiday. We still cannot see the market: Cboe refused both attempts today ("403 Forbidden"), so VIX, VIX3M, BXM, PUT and every option price are missing. With volatility unknown, the rules treat the market as stressed.
**Why this strategy (doing nothing):** Rejected: (1) closing the IWM puts because the 21-day clock has run out, since a close needs a bid and an ask, and we have neither, so the sale price would be invented; (2) settling the four expired trades at the 11-19 marks, since those are old prices, not the 12-18 closing prices that decide settlement.
**The trade:** None, so there is no legs table, payoff diagram, breakeven or probability to show. Interest of $22.23 accrued for four calendar days (Thursday 12-24 to Monday 12-28), because interest counts every calendar day. Booked capital at risk stays at $4,254.61 (8.7% of NAV; cap 25%). NAV $49,204.06 uses carried 11-19 marks. New positions this week: 0 of 5.
**Greeks in dollars:** Not available today. The Header's figures are old and include the expired legs.
**Concept spotlight:** none new. The 21-day exit and the leftover puts are explained in the [2026-12-22 entry](#2026-12-22--pass-cycle-57), and the expiry-day rules in the [2026-12-08 entry](#2026-12-08--pass-cycle-47).
**What would prove this wrong:** The IWM puts are now 18 days from expiry, past the 21-day point, so the plan was to close them today. If IWM has fallen below 270, the puts are worth more than their carried mark and we will have sold them for less than we could have. If IWM has risen, they are worth less, and every day without a sale is a day of time we cannot measure. Either way, the first cycle with live quotes should close them before anything else. The booked maximum loss for the whole calendar remains $1,249.86.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-12-28 regime
python3 scripts/options_data.py --asof 2026-12-28 mark
```

### 2026-12-24 — PASS (Cycle #59)
**Decision:** Open nothing. Keep holding the expired positions unsettled and the surviving IWM puts unpriced.
**Market context in plain words:** News reports say US stocks rose on Wednesday 12-23 and were higher again today, a half session, after the US and China extended their trade truce. Small companies (the kind IWM holds) rose too. That is background only: Cboe still refuses our requests ("403 Forbidden"), so VIX, VIX3M, BXM, PUT and every option chain are missing. With volatility unknown, the rules treat the market as stressed.
**Why this strategy (doing nothing):** Rejected: (1) selling the leftover IWM puts because small caps are rising, since we cannot see a bid and would have to invent the sale price; (2) opening a new trade, since max loss and liquidity cannot be proven without live quotes.
**The trade:** None, so there is no legs table, payoff diagram, breakeven or probability to show. Interest of $5.56 accrued. Booked capital at risk stays at $4,254.61 (8.7% of NAV; cap 25%). NAV $49,181.83 uses carried 11-19 marks. New positions this week: 0 of 5.
**Greeks in dollars:** Not available today. The Header's figures are old and include expired legs.
**Concept spotlight:** none new. The leftover IWM puts are explained in the [2026-12-22 entry](#2026-12-22--pass-cycle-57).
**What would prove this wrong:** Long puts lose value when the shares rise and as time passes, so if the rally continues, waiting costs us money we cannot measure. The puts have 22 days left. They reach our 21-day exit point on 12-25, a market holiday, so Monday 12-28 is the first session on which that exit applies, and it still needs a live quote.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-12-24 regime
python3 scripts/options_data.py --asof 2026-12-24 mark
```

### 2026-12-23 — PASS (Cycle #58)
**Decision:** Open nothing. Keep holding the expired positions unsettled and the surviving IWM puts unpriced.
**Market context in plain words:** News reports say US stocks fell on Tuesday 12-22, led by chip makers, with small companies (the kind IWM holds) also lower. That is background only: Cboe still refuses our requests ("403 Forbidden"), so VIX, VIX3M, BXM, PUT and every option chain are missing. With volatility unknown, the rules treat the market as stressed.
**Why this strategy (doing nothing):** Rejected: (1) selling the leftover IWM puts because small caps slipped, since a headline gives a direction, not the bid we would be paid; (2) opening a new trade, since max loss and liquidity cannot be proven without live quotes.
**The trade:** None, so there is no legs table, payoff diagram, breakeven or probability to show. Interest of $5.56 accrued. Booked capital at risk stays at $4,254.61 (8.7% of NAV; cap 25%). NAV $49,176.27 uses carried 11-19 marks. New positions this week: 0 of 5.
**Greeks in dollars:** Not available today. The Header's figures are old and include expired legs.
**Concept spotlight:** none new. The leftover IWM puts are explained in the [2026-12-22 entry](#2026-12-22--pass-cycle-57).
**What would prove this wrong:** If the IWM puts have gained value and IWM then rebounds, we will have missed a chance to sell them. They have 23 days left and reach our 21-day exit point on 12-25, a market holiday, so tomorrow is the last session before it.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-12-23 regime
python3 scripts/options_data.py --asof 2026-12-23 mark
```

### 2026-12-22 — PASS (Cycle #57)
**Decision:** Open nothing. Keep holding the expired positions unsettled and the one surviving IWM leg unpriced.
**Market context in plain words:** We still cannot see the market. Cboe has moved its data to a new address, and that address refuses our requests ("403 Forbidden"). VIX, VIX3M, BXM, PUT and every option chain are missing, so there are no market numbers to report. With volatility unknown, the rules treat the market as stressed.
**Why this strategy (doing nothing):** Rejected: (1) selling the leftover IWM puts, because a sale needs a live bid and ask and we have neither; (2) settling the expired trades at the 11-19 marks, because those are old prices, not the 12-18 closing prices that decide settlement.
**The trade:** None, so there is no legs table, payoff diagram, breakeven or probability to show. Interest of $5.56 accrued. Booked capital at risk stays at $4,254.61 (8.7% of NAV; cap 25%). NAV $49,170.71 uses carried marks. New positions this week: 0 of 5.
**Greeks in dollars:** Not available today. The Header's figures date from the last live marks and include legs that have since expired, so do not read them as current.
**Concept spotlight:** **Leftover leg.** A calendar spread has two options at the same strike: one sold with a near expiry, one bought with a later expiry. Ours was 5 short IWM 270 puts expiring 2026-12-18 and 5 long IWM 270 puts expiring 2027-01-15. The short puts are gone, so the long puts now stand alone, and the trade behaves differently. As a calendar it wanted IWM to sit near 270 while the short puts decayed faster than the long ones. Alone, the long puts gain if IWM falls and lose if it rises. Time decay now works against us, because no short option is left to earn it. From here the most these puts can lose is whatever they are worth today, a price we cannot see. That is separate from the short puts' settlement, which is still owed. Normally we would have closed both legs together at 21 DTE to avoid ending up here.
**What would prove this wrong:** If IWM has risen well above 270, the leftover puts may be losing value each day we cannot sell them. If it has fallen well below 270, they may hold a gain we cannot collect. The booked maximum loss for the whole calendar is $1,249.86.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-12-22 regime
python3 scripts/options_data.py --asof 2026-12-22 mark
```

### 2026-12-21 — PASS (Cycle #56)
**Decision:** Open nothing. Hold the four expired positions unsettled, because settling them needs a closing price this cycle cannot get.
**Market context in plain words:** Our four option trades expired on Friday 2026-12-18. An expired option is settled at its intrinsic value: how far in the money it is at expiry, or zero if it finished out of the money. To settle we need the underlying's closing price on 12-18. The Cboe feed is still blocked ("403 Forbidden" on every request since 2026-11-20), so the tool cannot see any price, closing or otherwise. Monday 2026-12-21 is a normal trading day; the market is open, we just cannot see it.
**Why this strategy (doing nothing):** Rejected: (1) settling with the 11-19 carried marks, since those are a month-old price for positions that no longer exist in that form, not a settlement; (2) looking up closing prices on a news or quote site, since the rules allow prices only from `options_data.py`, which keeps every number traceable; (3) opening anything new, since a new trade needs a live chain and a `price-spread` with live quotes.
**The trade:** None. Interest of $16.66 accrued on unreserved cash. Capital at risk is still $4,254.61 (about 8.7% of NAV; cap 25%) because the max losses stay booked until settlement. Carried, not live, marks: GLD -5.375, IWM 1.995, SPY -2.985, QQQ -3.085 per share. NAV $49,165.15 (carried). New positions this week: 0 of 5.
**Concept spotlight:** **Error band on NAV.** NAV is a total of every position's value. When a position's price is old, the total is only an estimate with a range around it. Here the four marks are one month old, and the sensitivity is simple: each position's value moves by $100 per $1 per share for one lot, and by $500 per $1 for the five-lot IWM calendar. Move every mark by $1 per share and NAV moves by $800. So the $147 total of carried position values could be hundreds of dollars off in either direction once real settlement prices arrive.
**What would prove this wrong:** If a short strike finished in the money on 12-18, the settled loss is bounded by the booked max losses: GLD $1,213.00, IWM $1,249.86, SPY $893.75, QQQ $898.00, total $4,254.61. That bound is the worst case, not the expected result. The NAV range above shows how little the carried number tells us until settlement.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-12-21 regime
python3 scripts/options_data.py --asof 2026-12-21 mark
```

### 2026-12-18 — PASS (Cycle #55)
**Decision:** Open nothing; hold all four positions through their expiry today. No close was possible.
**Market context in plain words:** The Cboe data feed is still blocked ("403 Forbidden" on every request since 2026-11-20), so prices, volatility and Greeks are invisible. Our GLD, SPY and QQQ condors and the IWM calendar's front leg expire today, Friday 2026-12-18, at the close. It is only midday, so the final settlement prices do not exist yet.
**Why this strategy (doing nothing):** Rejected: (1) closing at carried 11-19 marks: fills must come from live quotes, so that would invent a price; (2) booking an expiry result now: settlement depends on today's closing price, which nobody knows at midday and which this cycle cannot fetch.
**The trade:** None. Capital at risk $4,254.61 (about 8.7% NAV; cap 25%). Carried marks (not live): GLD -5.375, IWM 1.995, SPY -2.985, QQQ -3.085 per share. New positions this week: 0 of 5. Expired legs settle at intrinsic value (what the option is worth if exercised right now) once real closing prices can be fetched.
**Concept spotlight:** none new.
**What would prove this wrong:** If a short strike finishes in the money, the overdue close cost us; losses are capped at the defined max losses.
**Reproduce:**
```
python3 scripts/options_data.py regime
python3 scripts/options_data.py mark
```

### 2026-12-17 — PASS (Cycle #54)
**Decision:** Open nothing; hold all four positions. Closes still could not be priced, so none was made.
**Market context in plain words:** The Cboe data feed is still blocked ("403 Forbidden" on every request since 2026-11-20), so prices, volatility and Greeks are invisible. Our four trades expire tomorrow, Friday 2026-12-18.
**Why this strategy (doing nothing):** Rejected: (1) closing at carried 11-19 marks: fills must come from live quotes, so that would invent a price; (2) opening anything new: entries need live quotes to prove max loss and liquidity.
**The trade:** None. Capital at risk $4,254.61 (about 8.7% NAV; cap 25%). Carried marks (not live): GLD -5.375, IWM 1.995, SPY -2.985, QQQ -3.085 per share. New positions this week: 0 of 5.
**Concept spotlight:** none new.
**What would prove this wrong:** If a short strike ends in the money at expiry, the overdue close cost us; max losses are capped by the defined-risk structure.
**Reproduce:**
```
python3 scripts/options_data.py regime
python3 scripts/options_data.py mark
```

### 2026-12-16 — PASS (Cycle #53)
**Decision:** Open nothing; hold all four positions. The overdue 21-day closes still could not be priced, so no close was made.
**Market context in plain words:** The Cboe data feed is still blocked ("403 Forbidden" on every request since 2026-11-20), so today's prices, volatility and Greeks are invisible. Our four trades expire Friday 2026-12-18, 2 days away.
**Why this strategy (doing nothing):** Rejected: (1) closing at carried 11-19 marks: fills must come from live quotes, so that would invent a price; (2) opening anything new: entries need live quotes to prove max loss and liquidity.
**The trade:** None. Capital at risk $4,254.61 (about 8.7% NAV; cap 25%). Carried marks (not live): GLD -5.375, IWM 1.995, SPY -2.985, QQQ -3.085 per share. New positions this week: 0 of 5.
**Concept spotlight:** none new.
**What would prove this wrong:** If the feed returns before Friday and a short strike is deep in the money, the overdue close cost us.
**Reproduce:**
```
python3 scripts/options_data.py regime
python3 scripts/options_data.py mark
```

### 2026-12-15 — PASS (Cycle #52)
**Decision:** Open nothing; hold all four positions. The overdue 21-day closes still could not be priced, so no close was made.
**Market context in plain words:** The Cboe data feed is still blocked ("403 Forbidden" on every request since 2026-11-20), so today's prices, volatility and Greeks are invisible. Our four trades expire Friday 2026-12-18, 3 days away.
**Why this strategy (doing nothing):** Rejected: (1) closing at carried 11-19 marks: fills must come from live quotes, so that would invent a price; (2) opening anything new: entries need live quotes to prove max loss and liquidity.
**The trade:** None. Capital at risk $4,254.61 (about 8.7% NAV; cap 25%). Carried marks (not live): GLD -5.375, IWM 1.995, SPY -2.985, QQQ -3.085 per share. New positions this week: 0 of 5.
**Concept spotlight:** none new. Because every position is defined-risk, the worst case was fixed at entry, which is why a data outage is survivable.
**What would prove this wrong:** If the feed returns before Friday and a short strike is deep in the money, the overdue close cost us.
**Reproduce:**
```
python3 scripts/options_data.py regime
python3 scripts/options_data.py mark
```

### 2026-12-14 — PASS (Cycle #51)
**Decision:** Open nothing; hold all four positions. The overdue 21-day closes still could not be priced, so no close was made.
**Market context in plain words:** The Cboe data feed is still blocked ("403 Forbidden" on every request since 2026-11-20). The regime check, mark check and closing-price check all failed again, so today's prices, volatility and Greeks are invisible. Our four trades expire Friday 2026-12-18, 4 days away.
**Why this strategy (doing nothing):** Rejected: (1) closing at carried 11-19 marks: fills must come from live quotes, so that would invent a price; (2) opening anything new: every entry needs live quotes to prove max loss and liquidity. The cost of waiting is real: the position expiring Friday can no longer be exited early, and all risk is capped by the defined max losses.
**The trade:** None. Carried values (not live). Capital at risk $4,254.61 (about 8.7% NAV; cap 25%). New positions this week: 0 of 5.

| Position | Expiry | Days left | Max loss $ | Carried mark $/sh | Status |
|---|---|---|---|---|---|
| GLD iron condor | 2026-12-18 | 4 | 1,213.00 | -5.375 | held; close not priceable |
| IWM put calendar | 2026-12-18 / 2027-01-15 | 4 (front) | 1,249.86 | 1.995 | held; close not priceable |
| SPY iron condor | 2026-12-18 | 4 | 893.75 | -2.985 | held; close not priceable |
| QQQ iron condor | 2026-12-18 | 4 | 898.00 | -3.085 | held; close not priceable |

**Greeks for the whole book:** Not recomputed; carried from Cycle #34 (delta +21.48, theta +$31.48/day, vega +$11.67/IV pt). Stale.
**Concept spotlight:** none new today (see the Concept Index for gap risk and calendar vs trading days). The practical point: because every position is defined-risk, the worst case was fixed on the day we opened, which is exactly why an outage like this is survivable.
**What would prove this wrong:** If the feed returns before Friday and a short strike is deep in the money, the overdue close cost us. If it stays dark, all four settle at intrinsic on 12-18.
**Reproduce:**
```
python3 scripts/options_data.py regime
python3 scripts/options_data.py mark
```

### 2026-12-11 — PASS (Cycle #50)
**Decision:** Open nothing today; hold all four positions. The 21-day closes that have been overdue since 11-27 still could not be priced, so no close was made.
**Market context in plain words:** The data feed is still blocked. Cboe (the exchange that publishes option prices) has answered "403 Forbidden" to every request since 2026-11-20. The regime check, the mark check, and the closing-price checks all failed again this morning, so the program cannot see today's prices, volatility, or Greeks. Our four trades expire Friday 2026-12-18, which is 7 calendar days away. A news search for today found no dated coverage of this session and no clear hard event that changes the four trades.
**Why this strategy (doing nothing):** Rejected: (1) closing all four at their carried marks: a closing fill has to come from a live quote, and the marks are from 11-19, so using them would invent a price; (2) rolling the four into January expiries: a roll also has to be priced on live quotes, and it would also add new risk while we cannot see the book. Waiting costs something real. The 21-day rule has been overdue for two weeks, and gamma (how fast an option's price reacts to the stock near expiry) keeps rising. Waiting is still the only choice the rules allow when the data is missing.
**The trade:** None. The four positions keep their carried values from 2026-11-19 (not live). Capital at risk stays $4,254.61 (about 8.7% of NAV; cap 25%). New positions this week: 0 of 5.
**Per-position status (carried, not live):**

| Position | Expiry | Days left | Max loss $ | Carried mark $/sh | Status |
|---|---|---|---|---|---|
| GLD iron condor | 2026-12-18 | 7 | 1,213.00 | -5.375 | held; 21-DTE close overdue, not priceable |
| IWM put calendar (front 12-18 / back 2027-01-15) | 2026-12-18 | 7 (front) | 1,249.86 | 1.995 | held; 21-DTE close overdue, not priceable |
| SPY iron condor | 2026-12-18 | 7 | 893.75 | -2.985 | held; 21-DTE close overdue, not priceable |
| QQQ iron condor | 2026-12-18 | 7 | 898.00 | -3.085 | held; 21-DTE close overdue, not priceable |

**Greeks for the whole book:** Not recomputed (the feed is down). Carried from Cycle #34: delta +21.48 share-equivalents, theta +$31.48/day, vega +$11.67 per IV point. Treat these as stale.
**Concept spotlight:** two new concepts, both about the clock.
- **Calendar days vs trading days.** Days to expiration (DTE) counts every calendar day, weekends included. The market trades only Monday to Friday. Today is a Friday, so the 7 DTE left on our trades covers 5 trading sessions (Dec 14 to Dec 18) plus the weekend in between. Options keep losing time value over a weekend even though nobody can trade, which is why a weekend is not free for a seller. It is also why the 21-day rule uses calendar days: the clock never stops.
- **Gap risk.** A stop-loss or a time exit is only checked at prices we can see. A stock can open far from where it closed, for example after weekend news, and jump straight past a level without trading in between. With a short strike at 345 on the GLD condor, a Monday gap could leave a close far worse than the planned level. A gap is not a bug in the rules; it is the reason sellers keep a defined max loss on every trade, so the damage from a jump is capped.
**What would prove this wrong:** If the feed returns before 2026-12-18 and the GLD condor's short 345 put is deep in the money, that would show the overdue 21-day close cost us, not a price move alone. If the feed stays dark until expiry, all four settle at intrinsic value on 12-18 without a chance to close, which would prove the outage cost more than any price move.
**Reproduce:**
```
python3 scripts/options_data.py regime
python3 scripts/options_data.py mark
python3 scripts/options_data.py --asof 2026-12-11 price-spread --symbol GLD --legs "BUY 1 P 345 2026-12-18;SELL 1 P 335 2026-12-18;BUY 1 C 395 2026-12-18;SELL 1 C 410 2026-12-18" --qty 1
python3 scripts/options_data.py --asof 2026-12-11 price-spread --symbol IWM --legs "BUY 1 P 270 2026-12-18;SELL 1 P 270 2027-01-15" --qty 5
```

### 2026-12-10 — PASS (Cycle #49)
**Decision:** Open nothing today; hold all four positions. The closes that have been overdue since 11-27 still could not be priced, so no close was made.
**Market context in plain words:** The data feed is still down. Every request to Cboe (the exchange that publishes option prices) has come back "403 Forbidden" since 2026-11-20, including the regime check, the mark check, and all four closing-price checks this morning. So the program cannot see today's prices, volatility, or Greeks. Today the four trades are 8 days from expiry (2026-12-18). A news check found no dated coverage of today's market and no clear hard event that changes the four trades.
**Why this strategy (doing nothing):** Rejected: (1) closing all four at a guessed price: fills come only from live quotes, so a guessed price would be invented, and the rules forbid it; (2) opening a new trade with no prices: every entry needs a live quote to prove its max loss and that its legs can be filled. Waiting has a real cost: the 21-day rule has now been overdue for two weeks, and gamma (how fast an option's price reacts to the stock near expiry) keeps rising. Waiting is still the only choice the rules allow when the data is missing.
**The trade:** None. The four positions keep their carried values from 2026-11-19 (not live). Capital at risk stays $4,254.61 (about 8.7% of NAV; cap 25%). New positions this week: 0 of 5.
**Per-position status (carried, not live):**

| Position | Expiry | Days left | Max loss $ | Carried mark $/sh | Status |
|---|---|---|---|---|---|
| GLD iron condor | 2026-12-18 | 8 | 1,213.00 | -5.375 | held; 21-DTE close overdue, not priceable |
| IWM put calendar (front 12-18 / back 2027-01-15) | 2026-12-18 | 8 (front) | 1,249.86 | 1.995 | held; 21-DTE close overdue, not priceable |
| SPY iron condor | 2026-12-18 | 8 | 893.75 | -2.985 | held; 21-DTE close overdue, not priceable |
| QQQ iron condor | 2026-12-18 | 8 | 898.00 | -3.085 | held; 21-DTE close overdue, not priceable |

**Greeks for the whole book:** Not recomputed (the feed is down). Carried from Cycle #34: delta +21.48 share-equivalents, theta +$31.48/day, vega +$11.67 per IV point. Treat these as stale.
**Concept spotlight:** two new concepts, both about what to do when the numbers you have are old.
- **Stale marks.** A mark is the program's price for a position on a given day. A stale mark is an older price carried forward because today's price could not be fetched. Ours are from 2026-11-19, three weeks ago. They tell us what the trades were worth then, not now. For example, the GLD condor's carried value of -$537.50 is right only if nothing has moved since 11-19; the true value stays unknown until a live quote loads. The P&L shown in the Header is a placeholder, not a measurement.
- **Pin risk.** Options expire at the close on Friday 2026-12-18. If the stock finishes right near a short strike, the seller cannot know until the close (and any assignment notice that follows) whether the short option will be exercised. Our GLD condor has short strikes at 345 (put) and 395 (call), so it is the position where a close near either strike would leave the most uncertainty over the weekend. This is one more reason the overdue 21-day close matters.
**What would prove this wrong:** If the feed returns before 2026-12-18 and the GLD condor's short 345 put is deep in the money, that would show the overdue 21-day close cost us, not a price move alone. If the feed stays dark until expiry, all four settle at intrinsic value on 12-18 without a chance to close, which would prove the outage cost more than any price move.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-12-10 regime
python3 scripts/options_data.py --asof 2026-12-10 mark
python3 scripts/options_data.py --asof 2026-12-10 price-spread --symbol GLD --legs "BUY 1 P 345 2026-12-18; SELL 1 P 335 2026-12-18; BUY 1 C 395 2026-12-18; SELL 1 C 410 2026-12-18" --qty 1
python3 scripts/options_data.py --asof 2026-12-10 price-spread --symbol IWM --legs "BUY 1 P 270 2026-12-18; SELL 1 P 270 2027-01-15" --qty 5
python3 scripts/options_data.py --asof 2026-12-10 price-spread --symbol SPY --legs "BUY 1 P 711 2026-12-18; SELL 1 P 701 2026-12-18; BUY 1 C 778 2026-12-18; SELL 1 C 790 2026-12-18" --qty 1
python3 scripts/options_data.py --asof 2026-12-10 price-spread --symbol QQQ --legs "BUY 1 P 620 2026-12-18; SELL 1 P 609.78 2026-12-18; BUY 1 C 719 2026-12-18; SELL 1 C 731 2026-12-18" --qty 1
```

### 2026-12-09 — PASS (Cycle #48)
**Decision:** Open nothing today; hold all four positions. The closes that are now overdue could not be priced, so no close was made.
**Market context in plain words:** The data feed is still down. Every request to Cboe (the exchange that publishes option prices) has failed with "403 Forbidden" since 2026-11-20, so the program cannot see today's option prices, volatility, or Greeks. Today the expiring trades are 9 days from expiry (2026-12-18). A news check found no dated coverage of today's market and no clear hard event that changes the four trades.
**Why this strategy (doing nothing):** Rejected: (1) closing all four at a guessed price: the program fills closes only from live quotes, so a guessed price would be invented, and the rules forbid it; (2) opening a new trade with no prices: every entry needs a live quote to prove its max loss and that its legs can be filled. Holding past the 21-day rule is a known cost. Waiting is the only choice the rules allow when the data is missing.
**The trade:** None. The four positions keep their carried values from 2026-11-19 (not live). Capital at risk stays $4,254.61 (about 8.7% of NAV; cap 25%). New positions this week: 0 of 5.
**Per-position status (carried, not live):**

| Position | Expiry | Days left | Max loss $ | Carried mark $/sh | Status |
|---|---|---|---|---|---|
| GLD iron condor | 2026-12-18 | 9 | 1,213.00 | -5.375 | held; 21-DTE close overdue, not priceable |
| IWM put calendar (front 12-18 / back 2027-01-15) | 2026-12-18 | 9 (front) | 1,249.86 | 1.995 | held; 21-DTE close overdue, not priceable |
| SPY iron condor | 2026-12-18 | 9 | 893.75 | -2.985 | held; 21-DTE close overdue, not priceable |
| QQQ iron condor | 2026-12-18 | 9 | 898.00 | -3.085 | held; 21-DTE close overdue, not priceable |

**Greeks for the whole book:** Not recomputed (the feed is down). Carried from Cycle #34: delta +21.48 share-equivalents, theta +$31.48/day, vega +$11.67 per IV point. Treat these as stale; per-position Greeks cannot be priced today.
**Concept spotlight:** two new concepts, both about what the program needs before it can act.
- **Option chain.** The chain is the full menu of every strike and expiry for one stock on one day, each with its bid, ask, and open interest. Our program must load the whole chain before it can price any spread. For this trade, closing the GLD condor needs four quotes from the GLD chain, all expiring 2026-12-18: the 345 put, the 335 put, the 395 call, and the 410 call. Today the chain request failed (exit 1 at chain load), so none of those four prices exist, and we cannot close.
- **Mid price.** The mid is the midpoint between the bid and the ask. The program marks positions at mid, and it fills trades 25% of the way from mid toward the worse side. Hypothetical example, not a market price: bid $0.40, ask $0.60 gives a mid of $0.50 and a width of $0.20; a buy fills at $0.55 and a sell fills at $0.45. Those 5 cents each way are the cost of trading, which is why a closing trade is worth less than the mid suggests.
**What would prove this wrong:** If the feed returns before 2026-12-18 and the GLD condor's short 345 put is deep in the money, that would show the overdue 21-day close cost us, not a price move alone. If the feed stays dark until expiry, all four settle at intrinsic value on 12-18 without a chance to close, which would prove the data outage cost more than any price move.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-12-09 regime
python3 scripts/options_data.py --asof 2026-12-09 mark
python3 scripts/options_data.py --asof 2026-12-09 price-spread --symbol GLD --legs "BUY 1 P 345 2026-12-18;SELL 1 P 335 2026-12-18;BUY 1 C 395 2026-12-18;SELL 1 C 410 2026-12-18" --qty 1
python3 scripts/options_data.py --asof 2026-12-09 price-spread --symbol IWM --legs "BUY 5 P 270 2026-12-18;SELL 5 P 270 2027-01-15" --qty 5
python3 scripts/options_data.py --asof 2026-12-09 price-spread --symbol SPY --legs "BUY 1 P 711 2026-12-18;SELL 1 P 701 2026-12-18;BUY 1 C 778 2026-12-18;SELL 1 C 790 2026-12-18" --qty 1
python3 scripts/options_data.py --asof 2026-12-09 price-spread --symbol QQQ --legs "BUY 1 P 620 2026-12-18;SELL 1 P 609.78 2026-12-18;BUY 1 C 719 2026-12-18;SELL 1 C 731 2026-12-18" --qty 1
```

### 2026-12-08 — PASS (Cycle #47)
**Decision:** Open nothing today; hold all four positions, and try again next cycle to close them.
**Market context in plain words:** The data feed is still down. Every request to Cboe (the exchange that publishes option prices) has come back "403 Forbidden" since 2026-11-20, so the program cannot see today's prices, volatility, or Greeks. The market news for today shows a quiet tape and a Federal Reserve (the central bank) decision due Wednesday, but no clear event that changes the four trades.
**Why this strategy (doing nothing):** Rejected: (1) opening a new trade with no prices: every entry needs a live quote to prove its max loss and that the legs can be filled, so opening blind would break the rules; (2) closing all four at any price: without a quote we would have no way to know the fill, and the 21-day rule that is now overdue cannot be priced. Waiting is the only safe choice, and the rule "missing data means wait" applies.
**The trade:** None. The four positions keep their carried values (no live prices). Capital at risk stays $4,254.61 (about 8.7% NAV, cap 25%). New positions this week: 0 of 5 (no trades opened).
**Greeks for the whole book:** Not recomputed (the feed is down). Carried from Cycle #46: delta +21.48, theta +$31.48/day, vega +$11.67 per IV point. Treat these as stale.
**Concept spotlight:** one new concept, **settlement at expiration**. Every option is worth only its intrinsic value on the expiration day: a put with a 345 strike is worth the amount the stock is *below* 345 (zero if it is above), and a call is worth the amount the stock is *above* its strike. Illustration (hypothetical, not a market price): if GLD settled at 340 on expiry, the short 345 put would be worth $5 per share ($500 per contract) to its owner, and that $500 is owed by the seller. The buyer's option at that strike is exercised automatically if it is in the money, which is why we close *before* expiry (see [2026-10-26 assignment risk](#2026-10-26--pass-cycle-18)). This also explains why a position we cannot close simply settles at intrinsic value on 12-18 if the feed stays dark.
**What would prove this wrong:** If the four positions had been closed at the 21-day rule when it first fired on 11-27, the carried mark loss on GLD (about -$537.50 at the 11-19 mark) would have been realized then instead of sitting open with no price. If Cboe comes back before 12-18 and the GLD short 345 put is deep in the money, that would show the overdue 21-day close cost us, not a price move alone.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-12-08 regime
python3 scripts/options_data.py --asof 2026-12-08 mark
python3 scripts/options_data.py --asof 2026-12-08 price-spread --symbol GLD --legs "BUY 1 P 345 2026-12-18;SELL 1 P 335 2026-12-18;BUY 1 C 395 2026-12-18;SELL 1 C 410 2026-12-18" --qty 1
python3 scripts/options_data.py --asof 2026-12-08 price-spread --symbol IWM --legs "BUY 5 P 270 2026-12-18;SELL 5 P 270 2027-01-15" --qty 5
python3 scripts/options_data.py --asof 2026-12-08 price-spread --symbol SPY --legs "BUY 1 P 711 2026-12-18;SELL 1 P 701 2026-12-18;BUY 1 C 778 2026-12-18;SELL 1 C 790 2026-12-18" --qty 1
python3 scripts/options_data.py --asof 2026-12-08 price-spread --symbol QQQ --legs "BUY 1 P 620 2026-12-18;SELL 1 P 609.78 2026-12-18;BUY 1 C 719 2026-12-18;SELL 1 C 731 2026-12-18" --qty 1
```

### 2026-11-19 — PASS (Cycle #35)
**Decision:** Open nothing today; hold all four positions.
**Market context in plain words:** Fear rose again. VIX is 25.59 with VIX3M at 24.87 (backwardation = stress), higher than on 95.2% of days this past year. SPY is 727.96 (expected 30-day move about +/-42.69, IV rank 100 but only 33 days of history). Gold slid further: GLD is 336.77, so the condor's short 345 put is deeper in the money. Marks: GLD -$250.50, IWM calendar +$161.25, SPY condor +$7.75, QQQ condor -$6.50. NAV $48,987.76.
**Why this strategy (doing nothing):** Rejected: (1) another ETF condor to harvest rich premium: in stress the per-trade cap is 1.5% NAV and it would stack on the same Dec-18 index bet; (2) single-stock premium: barred in stress. Closing the GLD condor early was also rejected: its stop (2x credit = -$574) has not fired (loss -$250.50, max loss capped at $1,213) and 29 DTE leaves it above the 21-DTE rule.
**The trade:** None. Capital at risk stays $4,254.61 (about 8.7% NAV, cap 25%); new positions this week: 1 of 5.
**Greeks for the whole book:** not recomputed today (carried from Cycle #34: delta +21.48, theta +$31.48/day, vega +$11.67 per IV point); a data gap, noted in the Daily Decision Log.
**Concept spotlight:** none new today; see [defined risk and a breached short strike](#2026-11-18--pass-cycle-34).
**What would prove this wrong:** GLD falling toward 335 would push the loss to the -$574 stop, showing we should have exited earlier; a VIX drop below VIX3M would show we skipped good selling conditions.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-11-19 regime
python3 scripts/options_data.py --asof 2026-11-19 scan
python3 scripts/options_data.py --asof 2026-11-19 mark
```

### 2026-11-18 — PASS (Cycle #34)
**Decision:** Open nothing today; hold all four positions.
**Market context in plain words:** Fear is still high. VIX is 24.63 with VIX3M at 24.59, so near-term fear still edges out longer-term fear (backwardation = stress), and VIX is higher than on 92.9% of days this past year. SPY is 730.605 (expected 30-day move about +/-41.49, IV rank 97.5, but only 32 days of history). Gold fell: GLD is 343.89, below our condor's short 345 put. Today's P&L: GLD -$156.00, IWM +$181.25, SPY +$23.75, QQQ +$12.00.
**Why this strategy (doing nothing):** Rejected: (1) a new ETF condor to collect today's rich premium: in stress the cap is 1.5% NAV per trade and the index trades would just repeat the SPY/QQQ bet; (2) a single-stock premium sale: barred outright in stress. Closing the GLD condor early was also rejected: its stop (2x credit = -$574) and 21-DTE rule have not fired, and rules made in calm conditions beat panic decisions.
**The trade:** None. Capital at risk stays $4,254.61 (8.7% NAV, cap 25%); new positions this week: 1 of 5.
**Greeks for the whole book:** delta +21.48 share-equivalents (a $1 rise across our underlyings gains about $21); theta +$31.48/day (if nothing else changes, about $31 a day from time decay); vega +$11.67 per IV point (if implied volatility rose 1 point everywhere, the book would gain about $12).
**Concept spotlight:** *A breached short strike (and why defined risk matters).* GLD's short 345 put is now in the money (GLD 343.89), which sounds alarming. But the condor also owns the 335 put, so the put side can lose at most the $10 gap between strikes ($1,000 per contract) minus the credit we took, and the whole trade's max loss is capped at $1,213. Today it shows -$156, about 13% of that cap. A breached strike raises the odds of a loss; the long wing is what keeps it from becoming a disaster.
**What would prove this wrong:** GLD continuing down toward 335 would push the loss toward the -$574 stop, proving we should have exited sooner. A rebound with VIX below VIX3M would show we skipped good selling conditions.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-11-18 regime
python3 scripts/options_data.py --asof 2026-11-18 scan
python3 scripts/options_data.py --asof 2026-11-18 mark
python3 scripts/options_data.py --asof 2026-11-18 price-spread --symbol GLD --legs "SELL 1 P 345 2026-12-18;BUY 1 P 335 2026-12-18;SELL 1 C 395 2026-12-18;BUY 1 C 410 2026-12-18" --qty 1
python3 scripts/options_data.py --asof 2026-11-18 price-spread --symbol IWM --legs "SELL 1 P 270 2026-12-18;BUY 1 P 270 2027-01-15" --qty 5
python3 scripts/options_data.py --asof 2026-11-18 price-spread --symbol SPY --legs "SELL 1 P 711 2026-12-18;BUY 1 P 701 2026-12-18;SELL 1 C 778 2026-12-18;BUY 1 C 790 2026-12-18" --qty 1
python3 scripts/options_data.py --asof 2026-11-18 price-spread --symbol QQQ --legs "SELL 1 P 620 2026-12-18;BUY 1 P 609.78 2026-12-18;SELL 1 C 719 2026-12-18;BUY 1 C 731 2026-12-18" --qty 1
```

### 2026-11-17 — PASS (Cycle #33)
**Decision:** Open nothing today; hold all four positions.
**Market context in plain words:** Fear jumped. VIX is 25.74 with VIX3M at 24.8, so near-term fear exceeds longer-term fear (backwardation) and VIX is higher than on 95.6% of days this past year. The market is in the stress regime from the profile. SPY is 730.9 (expected 30-day move about +/-42.12, IV rank 100) and QQQ is 651.7047 (+/-57.45). Our three condors and the IWM calendar all show small P&L (GLD -$22.00, IWM +$121.25, SPY +$13.25, QQQ -$7.50) and no exit rule has fired.
**Why this strategy (doing nothing):** Rejected: (1) another condor on a different ETF (e.g. DIA or XLK): in stress we may only risk 1.5% of NAV per new trade and the index moves together, so it would stack the same bet on a calm market; (2) a single-stock premium sale such as NVDA or AMD, whose IV looks rich: barred outright in stress. A held position that follows its exit rules is a decision too.
**The trade:** None. Capital at risk stays $4,254.61 (8.7% NAV, cap 25%); new positions this week: 1 of 5.
**Greeks for the whole book:** delta +17.17 share-equivalents (a $1 rise across our underlyings gains about $17); theta +$33.62/day (if nothing else changes, about $34 a day from time decay); vega +$2.11 per IV point (if implied volatility rose 1 point everywhere, the book would gain about $2).
**Concept spotlight:** *Net portfolio vega.* Each condor is short vega (GLD -15.52, SPY -24.06, QQQ -16.36 per IV point): they lose when fear rises. The IWM calendar is long vega (+58.05) because we own the far-dated put. Added up, the book is about flat (+2.11), which is why VIX jumping from 20.9 to 25.74 barely moved NAV ($49,163.17 to $49,169.70). Lesson: mixing short-vega and long-vega trades can cushion a volatility spike, though it did not remove price risk (QQQ's short put is still 32 points below the market).
**What would prove this wrong:** A fast rebound and VIX falling back below VIX3M would reopen selling opportunities at rich IV that we skipped; a further selloff through the condors' short strikes (SPY 711, QQQ 620, GLD 345) would show the book was more exposed than flat vega suggests. Exits stay: 50% of max profit, 2x-credit stop, 21 DTE.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-11-17 regime
python3 scripts/options_data.py --asof 2026-11-17 scan
python3 scripts/options_data.py --asof 2026-11-17 mark
python3 scripts/options_data.py --asof 2026-11-17 price-spread --symbol IWM --legs "SELL 1 P 270 2026-12-18;BUY 1 P 270 2027-01-15" --qty 5
python3 scripts/options_data.py --asof 2026-11-17 price-spread --symbol SPY --legs "SELL 1 P 711 2026-12-18;BUY 1 P 701 2026-12-18;SELL 1 C 778 2026-12-18;BUY 1 C 790 2026-12-18" --qty 1
```

### 2026-11-16 — OPEN QQQ iron condor (Cycle #32)
**Decision:** Open one QQQ iron condor, 1 contract, expiring 2026-12-18: sell 620 put / 719 call, buy 609.78 put / 731 call.
**Market context in plain words:** VIX is 20.9 with VIX3M at 21.67 (contango, no stress), higher than on 86.1% of days in the past year. QQQ is 667.78 with a 30-day expected move of about +/-51.94 and an IV rank of 88.2 (iv30 27.131%): QQQ options are the richest large-index premium on the board today.
**Why this strategy:** An iron condor sells a put spread below and a call spread above the price and keeps the credit if QQQ stays between the short strikes. Rejected: (1) bull put spread alone: bets on a bounce after QQQ's recent drop and collects only half the premium; (2) a debit spread: buying options when IV rank is 88 means paying a high price.
**The trade:**
| Action | Contracts | Type | Strike | Expiry | Fill |
|---|---|---|---|---|---|
| SELL | 1 | Put | 620 | 2026-12-18 | 7.645 |
| BUY | 1 | Put | 609.78 | 2026-12-18 | 6.2275 |
| SELL | 1 | Call | 719 | 2026-12-18 | 3.6525 |
| BUY | 1 | Call | 731 | 2026-12-18 | 2.05 |

Net credit $3.02/share = $302. Max profit $302. Max loss $898. Breakevens 616.98 and 722.02. Probability of profit 65.6%. `fees_round_trip` $5.20. Short-leg deltas -0.2013 (put) and +0.1608 (call). 32 DTE. All legs liquid (open interest 1,605 to 48,439). Sizing: 3% NAV cap is about $1,475; $898 + $5.20 fits once, so qty is 1. Capital at risk with the other three trades is $4,254.61 (8.7% NAV, under 25%). 1 of 5 new positions this week.
```
       302               ********************                 
                                  |                           
                                  |                           
           ----------------------------------*----------------
                        *         |                           
                                  |                           
                                  |                           
                                  |           *               
                       *          |                           
           ************           |                           
      -898                        |            ***************
           548.80                                       804.10
           P&L ($) at expiry vs. underlying price.  | = today's price  - = $0 line
```
**Greeks for this position:** delta -2.35 share-equivalents (a $1 rise in QQQ loses about $2); theta +$7.40/day (if nothing else changes, about $7 a day from time decay); vega -$19.42 per IV point (if implied volatility rises 1 point, the position loses about $19). Portfolio after today: delta -4.94, theta +$32.68/day, vega -$6.99 per IV point.
**Concept spotlight:** *Correlation (two trades, one bet).* QQQ and SPY usually move together, so our SPY condor and this QQQ condor are close to the same wager: that the US market stays calm. If both indexes fell 6% together, both condors would lose at the same time, so the two max losses ($893.75 + $898) are effectively one bigger risk. We accept it because the combined max loss is $1,792 (3.6% of NAV) and the 25% total cap still holds, but a beginner should count correlated trades as one position when judging risk.
**What would prove this wrong:** QQQ breaking below ~617 or above ~722 by mid-December, or a VIX spike. Exits: 50% of max profit (+$151), stop at 2x credit (-$604), and 21 DTE (2026-11-27).
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-11-16 regime
python3 scripts/options_data.py --asof 2026-11-16 scan
python3 scripts/options_data.py --asof 2026-11-16 mark
python3 scripts/options_data.py --asof 2026-11-16 price-spread --symbol QQQ --legs "SELL 1 P 620 2026-12-18;BUY 1 P 609.78 2026-12-18;SELL 1 C 719 2026-12-18;BUY 1 C 731 2026-12-18" --qty 1
```

### 2026-11-13 — CLOSE QQQ bull put credit spread (Cycle #31)
**Decision:** Close 2026-11-02-QQQ-BPCS-1 (QQQ Dec-04 650/640 put spread, 1 lot) at 21 DTE rather than roll it.
**Market context in plain words:** Tech sold off: QQQ is 673.385 (it was 691.71 yesterday), and QQQ's implied volatility jumped (IV rank 78.4, iv30 26.087%). The spread we sold for a $1.3925 credit is now worth about $2.0775 to buy back, so it is under water, but the 650 short strike is still about 23 points (3.5%) below the price.
**Why close (not hold or roll):** The 21-DTE rule fired today. Rejected: (1) hold to expiry: gamma (sensitivity to price swings) rises near expiration, and a further 3-4% drop would put the short put in the money with little time to recover; (2) roll to January: it would re-sell a bullish bet right after the market turned down, and the new SPY condor already covers our US-index premium selling.
**The trade (closing, from `price-spread`):**
| Action | Contracts | Type | Strike | Expiry | Fill |
|---|---|---|---|---|---|
| BUY (to close) | 1 | Put | 650 | 2026-12-04 | 9.2875 |
| SELL (to close) | 1 | Put | 640 | 2026-12-04 | 7.21 |

Net debit $2.0775/share = $207.75 against a $1.3925 credit. Fees: entry $1.30 + exit $1.30 = $2.60.
**Outcome:** Realized P&L = -(2.0775 - 1.3925) x 100 - 2.60 = **-$71.10** (about 51% of the credit; the 2x-credit stop at -$278.50 was not hit).
**What drove the P&L (estimated):** Mostly price: QQQ fell, which raised the value of the puts we sold (negative delta effect of roughly -$60), plus a rise in implied volatility hurt a short-vega position; 11 days of time decay (about +$3/day) recovered part of it.
**Lesson:** A rule-based exit at 21 DTE limited a losing trade to a small loss. We do not need to be right about direction to keep losses small, only to follow the exit rule.
**Concept spotlight:** none new (see [gamma & why 21 DTE](#2026-10-12--pass-cycle-8) and [rolling](#2026-10-14--close-qqq-bull-call-debit-spread-cycle-10)).
**What would prove this wrong:** QQQ rebounding above 690 by Dec 4 means holding would have kept the full $139 credit; the 21-DTE rule accepts that miss.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-11-13 mark
python3 scripts/options_data.py --asof 2026-11-13 price-spread --symbol QQQ --legs "BUY 1 P 650 2026-12-04;SELL 1 P 640 2026-12-04" --qty 1
```
**Your reflection:**

### 2026-11-13 — OPEN SPY iron condor (Cycle #31)
**Decision:** Open one SPY iron condor, 1 contract, expiring 2026-12-18: sell 711 put / 778 call, buy 701 put / 790 call.
**Market context in plain words:** VIX is 20.12 with VIX3M at 21.09 (contango, so no stress), higher than on 82.9% of days in the past year: option premium is rich. SPY is 750.19 with a 30-day expected move of about +/-33.35 and an IV rank of 55.5 (iv30 15.505%). Our book after closing QQQ is a GLD condor and an IWM calendar, so we hold no US large-cap trade; a market that is jumpy but not in backwardation suits selling a range.
**Why this strategy:** An iron condor sells a put spread below and a call spread above the price and keeps the credit if SPY stays between the short strikes. Rejected: (1) a bull put spread alone: after QQQ's drop that is a directional bet on a bounce, and pays half the premium; (2) a debit spread: buying premium when VIX is at the 83rd percentile means paying up for expensive options.
**The trade:**
| Action | Contracts | Type | Strike | Expiry | Fill |
|---|---|---|---|---|---|
| SELL | 1 | Put | 711 | 2026-12-18 | 5.5425 |
| BUY | 1 | Put | 701 | 2026-12-18 | 4.47 |
| SELL | 1 | Call | 778 | 2026-12-18 | 3.295 |
| BUY | 1 | Call | 790 | 2026-12-18 | 1.305 |

Net credit $3.0625/share = $306.25. Max profit $306.25. Max loss $893.75 (the wider 12-point call wing, $1,200, minus the credit). Breakevens 707.94 and 781.06. Probability of profit 63.6%. `fees_round_trip` $5.20. Short-leg deltas -0.198 (put) and +0.205 (call). 35 DTE. All legs liquid (open interest 1,178 to 32,788). Sizing: 3% NAV cap is about $1,473; $893.75 + $5.20 fits once, so qty is 1. Capital at risk with the other two trades is $3,356.61 (6.8% NAV, under 25%). 3 of 5 new positions this week.
```
       304                  ***************                   
                                    |                         
                                    |                         
           ----------------*----------------------------------
                                    |      *                  
                                    |                         
                                    |                         
                          *         |                         
           ***************          |       *                 
                                    |                         
      -896                          |        *****************
           630.90                                       869.00
           P&L ($) at expiry vs. underlying price.  | = today's price  - = $0 line
```
**Greeks for this position:** delta -6.46 share-equivalents (a $1 rise in SPY loses about $6.50); theta +$6.51/day (if nothing else changes, about $6.50 a day from time decay); vega -$34.01 per IV point (if implied volatility rises 1 point, the position loses about $34). Portfolio after today: delta -7.93, theta +$22.84/day, vega +$6.68 per IV point (the IWM calendar's long vega offsets the condors).
**Concept spotlight:** none new (see [iron condors](#2026-11-10--open-gld-iron-condor-cycle-28) and [the volatility risk premium](#2026-10-09--pass-cycle-7)).
**What would prove this wrong:** SPY breaking below ~708 or above ~781 by mid-December, or a spike in VIX. Exits: 50% of max profit (+$153), stop at 2x credit (-$612.50), and 21 DTE (2026-11-27).
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-11-13 regime
python3 scripts/options_data.py --asof 2026-11-13 scan
python3 scripts/options_data.py --asof 2026-11-13 price-spread --symbol SPY --legs "SELL 1 P 711 2026-12-18;BUY 1 P 701 2026-12-18;SELL 1 C 778 2026-12-18;BUY 1 C 790 2026-12-18" --qty 1
```

### 2026-11-12 — PASS (Cycle #30)
**Decision:** Hold all three positions and open nothing new.
**Market context in plain words:** A calm day. VIX is 17.59 with VIX3M at 19.33 (contango, no stress), higher than on 57.9% of days in the past year: neither cheap nor rich. Gold (GLD) dropped to 354.43 and is the only index-like market with rich option prices (IV rank 100, thin 28-day history).
**Why pass:** We already own a bullish QQQ spread, a GLD iron condor (which already sells that rich gold premium) and an IWM calendar. Rejected: (1) a second GLD trade: it would be a third bet on the same market, and the condor is already -$33.50; (2) a NVDA/AVGO premium sale (IV rank 100): single stocks need an earnings-date check and the rules bar short premium through earnings; the payoff does not justify forcing it. QQQ's 21-DTE close is due next cycle; that exit rule will free capacity.
**Numbers (from the commands below):** QQQ spread mark -1.115 (22 DTE, +$27.75), probability of profit 81.1%; GLD condor mark -3.205 (36 DTE, -$33.50), probability of profit 60.5%; IWM calendar mark 1.705 (+$16.25), probability of profit 40.8%. Book: delta -7.57 share-equivalents, theta +$15.99/day (if nothing else changes, about $16 a day from time decay), vega +$37.34 per IV point. Capital at risk 6.8% of NAV.
**Concept spotlight:** none new today (see the Concept Index); this is the "prefer to skip a day over forcing a trade" rule in action.
**What would prove this wrong:** A sharp, quick drop in VIX or a clean setup we skipped would show a missed opportunity, but a skipped trade costs only the opportunity.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-11-12 regime
python3 scripts/options_data.py --asof 2026-11-12 mark
python3 scripts/options_data.py --asof 2026-11-12 scan
python3 scripts/options_data.py --asof 2026-11-12 price-spread --symbol QQQ --legs "SELL 1 P 650 2026-12-04;BUY 1 P 640 2026-12-04" --qty 1
python3 scripts/options_data.py --asof 2026-11-12 price-spread --symbol GLD --legs "SELL 1 P 345 2026-12-18;BUY 1 P 335 2026-12-18;SELL 1 C 395 2026-12-18;BUY 1 C 410 2026-12-18" --qty 1
python3 scripts/options_data.py --asof 2026-11-12 price-spread --symbol IWM --legs "SELL 1 P 270 2026-12-18;BUY 1 P 270 2027-01-15" --qty 5
```

### 2026-11-11 — OPEN IWM put calendar (Cycle #29)
**Decision:** Open an IWM (small-cap stock ETF) 270 put calendar, 5 contracts: sell the 2026-12-18 put, buy the 2027-01-15 put at the same strike.
**Market context in plain words:** Stocks rallied hard and fear dropped: VIX fell to 17.66 (from 20.95 yesterday), VIX3M is 19.62 (contango, no stress), and the VIX is now only at its 58.7th percentile for the year. Options got cheaper overnight, and small caps are the cheapest corner of our universe: IWM's IV rank is 21.8 (iv30 18.135%), which is in the "buy premium" zone of our profile (≤ 25). IWM is 282.60 with a 30-day expected move of ±14.69. Our two open trades are both green (QQQ +$32.25, GLD +$23.50), and the QQQ spread is a bullish bet on US stocks.
**Why this strategy:** A calendar *buys* a longer-dated option and *sells* a shorter-dated one at the same strike, so it profits from time decay of the short leg while staying long volatility overall — a good fit when options are cheap. We put it slightly below the price (270, short-leg delta -0.24) so it leans mildly bearish and offsets some of the QQQ spread's bullish delta. Rejected: (1) another credit spread or iron condor: selling premium when it is cheap (IV rank 21.8) pays you little for the risk, the opposite of what the [volatility risk premium](#2026-10-09--pass-cycle-7) rewards; (2) a bear put debit spread on IWM: needs a real drop to pay off, and we have no strong bearish view — the calendar wins if IWM simply drifts toward 270 or if IV rises.
**The trade:**
| Action | Contracts | Type | Strike | Expiry | Fill |
|---|---|---|---|---|---|
| SELL | 5 | Put | 270 | 2026-12-18 | 2.7575 |
| BUY | 5 | Put | 270 | 2027-01-15 | 4.43 |

Net debit $1.6725/share = $836.25 for 5 contracts. Max profit (model estimate at the front expiry, if IWM sits at 270) $2,087.10. Max loss per `price-spread`: $1,249.86 — more than the $836.25 debit, because the tool models the back-month put's value at the front expiry rather than assuming it; treat $1,249.86 as the planning worst case. Breakevens at the 2026-12-18 expiry: 259.61 and 283.30. Probability of profit 40.4%. `fees_round_trip` $13.00. Both legs liquid (open interest 100,738 and 48,410; bid-ask 3-4 cents). Sizing: 3% NAV cap is $1,474.60; one contract costs $250.47 max loss + $2.60 fees = $253.07, so qty = floor(1,474.60 / 253.07) = 5, and at qty 5 the total $1,262.86 fits. Total capital at risk $3,323.61 (6.8% NAV, under 25%). 2 of 5 new positions this week.
```
      2039                     *        |                     
                              * *       |                     
                             *   *      |                     
                            *     **    |                     
                           *        *   |                     
                         **          ** |                     
           -------------*--------------**---------------------
                      **                |***                  
                   ***                  |   ******            
               ****                     |         ************
     -1132 ****                         |                     
           243.00                                       311.01
           P&L ($) at expiry vs. underlying price.  | = today's price  - = $0 line
```
**Greeks for this position:** delta -19.15 share-equivalents (a $1 rise in IWM loses about $19; a $1 fall gains about $19); theta +$7.30/day (if nothing else changes, the position gains about $7 a day because the December put we sold decays faster than the January put we own); vega +$58.85 per IV point (if IWM's implied volatility rises 1 point, we gain about $59 — the first long-vega trade in this portfolio, so it partly offsets the short vega of the QQQ and GLD trades: portfolio vega is now +$31.06).
**Concept spotlight:**
- *Calendar spread (time spread):* same strike, two expiries. Near-dated options lose value faster than far-dated ones (see [the time-decay curve](#2026-10-29--pass-cycle-21)), so the December 270 put we sold (2.7575) should shrink faster than the January 270 put we bought (4.43). The best case is IWM sitting right at 270 on December 18: the December put expires worthless and the January put still has a month of time value. The danger is a big move either way — far from 270, both puts converge in value and the spread collapses toward zero. That is why the payoff diagram is a tent. Unlike a credit spread, a calendar is long vega: a rise in IV mostly helps the longer-dated leg we own.
- *Portfolio net delta (hedging one trade with another):* every position's delta adds up. Before this trade the portfolio's net delta was about +2 shares (QQQ +3.84, GLD -1.8); this calendar adds -19.15, so the book is now -17.11 — it gains a little if stocks dip. That is deliberate: our biggest single risk was "US stocks fall", and this trade pays modestly if IWM drifts lower. (Caveat: IWM and QQQ are correlated but not identical — small caps can fall while tech rises.)
**What would prove this wrong:** IWM rallying above ~283 or falling below ~260 by mid-December, or IV falling further (we are long vega). Exits: profit target 100% of the debit (+$836.25), stop at 50% loss of the debit (-$418.13), and the 21-DTE rule on the front leg (2026-11-27) — whichever comes first.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-11-11 regime
python3 scripts/options_data.py --asof 2026-11-11 scan
python3 scripts/options_data.py --asof 2026-11-11 scan --symbols IWM,DIA --dte 28-90
python3 scripts/options_data.py --asof 2026-11-11 price-spread --symbol IWM --legs "SELL 1 P 270 2026-12-18; BUY 1 P 270 2027-01-15" --qty 1
python3 scripts/options_data.py --asof 2026-11-11 price-spread --symbol IWM --legs "SELL 1 P 270 2026-12-18; BUY 1 P 270 2027-01-15" --qty 5
```

### 2026-11-10 — OPEN GLD iron condor (Cycle #28)
**Decision:** Open one GLD (gold ETF) iron condor, 1 contract, expiring 2026-12-18.
**Market context in plain words:** Stocks are calm-ish: VIX 20.95 with VIX3M 21.6 (contango, so no stress), and fear is higher than on 84.5% of days in the past year, so option premium is rich. Our only open trade, the QQQ put spread, is a bet that US tech stays up. Gold's IV rank is 83.9 (its options are expensive versus its own recent history) and gold does not move in lockstep with stocks, so selling premium there adds a different bet instead of doubling the QQQ one (see [Correlation & concentration](#2026-10-20--pass-cycle-14)). GLD is 370.41; its 30-day expected move is ±23.88 (iv30 22.483%).
**Why this strategy:** An iron condor sells a put spread below the price and a call spread above it, and keeps the credit if GLD stays between the two short strikes. Rejected: (1) another bull put spread on SPY/QQQ: stacks the same bullish-US-equity view we already hold; (2) a plain GLD bull put spread: collects only half the premium and still needs a directional view when we have none.
**The trade:**
| Action | Contracts | Type | Strike | Expiry | Fill |
|---|---|---|---|---|---|
| SELL | 1 | Put | 345 | 2026-12-18 | 2.5825 |
| BUY | 1 | Put | 335 | 2026-12-18 | 1.5075 |
| SELL | 1 | Call | 395 | 2026-12-18 | 3.175 |
| BUY | 1 | Call | 410 | 2026-12-18 | 1.38 |

Net credit $2.87/share = $287. Max profit $287. Max loss $1,213 (the wider 15-point call wing, $1,500, minus the credit). Breakevens 342.13 and 397.87. Probability of profit 66.9%. `fees_round_trip` $5.20. Short-leg deltas -0.164 (put) and +0.217 (call): roughly a 16% and 22% chance of finishing in the money. 38 DTE. Sizing: the 3% NAV cap is about $1,471; $1,213 + $5.20 fits, so qty is 1. Total capital at risk with the QQQ spread is $2,073.75 (4.2% NAV, under the 25% cap). 1 of 5 new positions this week.
```
       287                *****************                   
                         *        |        *                  
           ---------------------------------------------------
                        *         |         *                 
                                  |                           
                       *          |          *                
                                  |                           
           ************           |           *               
                                  |                           
                                  |            *              
     -1213                        |             **************
           301.50                                       451.00
           P&L ($) at expiry vs. underlying price.  | = today's price  - = $0 line
```
**Greeks for this position:** delta -4.6 share-equivalents (a $1 rise in GLD loses about $4.60); theta +$6.09/day (if nothing else changes, the position gains about $6 a day from time decay); vega -$21.43 per IV point (if GLD's implied volatility drops 1 point, we gain about $21). Honest note: $287 of reward against $1,213 of risk is lopsided (about 24 cents per dollar risked). It only pays because the win chance is about two in three; a single big gold move erases about four winners.
**Concept spotlight:**
- *Iron condor:* two credit spreads at once, a bull put spread below the price and a bear call spread above it. Example here: we sell the 345 put and 395 call and buy the 335 put and 410 call as protection. GLD can only be on one side at expiry, so at most one spread can lose; the other expires worthless. The credit from both sides is ours to keep if GLD finishes between 345 and 395.
- *Diversifying across asset classes:* instead of a second trade on US stocks, we sell premium on gold. If stocks fall and hurt the QQQ spread, gold may not fall with them, so one bad week is less likely to hit both trades.
**What would prove this wrong:** GLD breaking below 342 or above 398 before December 18 (a move beyond roughly one expected move). We would close at the 2x-credit stop (-$574) or at 21 DTE (2026-11-27), whichever comes first. Take profit at 50% ($143.50).
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-11-10 regime
python3 scripts/options_data.py --asof 2026-11-10 scan
python3 scripts/options_data.py --asof 2026-11-10 price-spread --symbol GLD --legs "SELL 1 P 345 2026-12-18;BUY 1 P 335 2026-12-18;SELL 1 C 395 2026-12-18;BUY 1 C 410 2026-12-18" --qty 1
```

### 2026-11-09 — PASS (Cycle #27)
**Decision:** Hold the QQQ put spread and open nothing new.
**Market context in plain words:** Stocks bounced. SPY is 751.46 (from 740.24 on Nov 6), QQQ 678.07, and VIX fell from 24.22 to 20.52 with VIX3M above it again (contango), so the stress label is off. Fear is still higher than on 82% of days in the past year, so premium is rich.
**Why pass:** The only open trade (QQQ 650/640 put spread) is a bullish US-index bet still 31% of its credit under water. A new SPY put spread would stack the same view (see Correlation & concentration). Rejected: (1) a new SPY put spread at today's rich premium: attractive price but doubles one bet; (2) a bear call spread: no directional edge after a two-day bounce.
**Numbers:** QQQ spread mark -1.83 (25 DTE, short strike 650 vs spot 678.07), probability of profit 71.2%, position delta +5.13 share-equivalents, theta +$2.22/day (if nothing else changes, about $2 a day from time decay), vega -$6.23 per IV point. Capital at risk 1.8% of NAV.
**Concept spotlight:**
- *Rule-based exits survive reversals:* On Nov 6 this SPY spread looked bad (-76% of credit). Our rules did not force a sale, and the market bounced back. Because we wait for a defined trigger (21 DTE, 50% profit, 2x-credit stop) instead of reacting to fear, the panic dip did not cost us.
**What would prove this wrong:** A fresh fall in QQQ below 650 would put the short strike in the money; we would then rely on the stop.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-11-09 regime
python3 scripts/options_data.py --asof 2026-11-09 mark
python3 scripts/options_data.py --asof 2026-11-09 scan
python3 scripts/options_data.py --asof 2026-11-09 price-spread --symbol QQQ --legs "SELL 1 P 650 2026-12-04;BUY 1 P 640 2026-12-04" --qty 1
```

### 2026-11-09 — CLOSE SPY bull put credit spread (Cycle #27)
**Decision:** Close 2026-10-30-SPY-BPCS-1 (SPY Nov-30 723/714 put spread, 1 lot) at 21 DTE.
**Market context in plain words:** We sold this for a $0.96 credit with SPY at 757.11. SPY dipped to 740 on Nov 6 (spread worth far more to buy back) then bounced to 751.63, so it is now worth $0.985 at mid, roughly what we collected.
**Why close (not hold or roll):** Rejected: (1) hold to expiry: gamma (sensitivity to price swings) rises near expiration, and the 21-DTE rule exists for that; with only about $29 between spot and the short strike a late drop would hurt fast; (2) roll to Dec: the roll would add a third stacked bullish bet while the QQQ spread is still open.
**The trade (closing, from `price-spread`):**
| Action | Contracts | Type | Strike | Expiry | Fill |
|---|---|---|---|---|---|
| BUY (to close) | 1 | Put | 723 | 2026-11-30 | 4.00 |
| SELL (to close) | 1 | Put | 714 | 2026-11-30 | 2.9975 |

Net debit $1.0025/share = $100.25 against a $0.96 credit. Fees: entry $1.30 + exit $1.30 = $2.60.
**Outcome:** Realized P&L = -(1.0025 − 0.96) × 100 − 2.60 = **-$6.85**.
**What drove the P&L (estimated):** Nearly flat. Price recovered almost all of the dip, 12 days of time decay (about +$2/day) were offset by implied volatility being slightly higher than at entry (VIX 20.17 to 20.52).
**Lesson:** Fees alone were $2.60 of the $6.85 loss. On a small credit trade, round-trip fees are a real cost: they are why tiny edges need to be big enough to beat them.
**Concept spotlight:**
- *Round-trip fees:* Every option trade pays a fee to open and again to close. Here $1.30 each way; on a $96 credit that is 2.7% of the best-case profit gone before price even moves.
**What would prove this wrong:** SPY continuing up past 760 by Nov 30 means we would have kept the full $96 by holding; the 21-DTE rule accepts that miss.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-11-09 mark
python3 scripts/options_data.py --asof 2026-11-09 price-spread --symbol SPY --legs "BUY 1 P 723 2026-11-30;SELL 1 P 714 2026-11-30" --qty 1
```
**Your reflection:**

### 2026-11-06 — PASS (Cycle #26)
**Decision:** Hold both put spreads and open nothing new today.
**Market context in plain words:** A sharp sell-off. SPY fell to 740.24 (from 765.89 on Nov 4) and QQQ to 659.78 (from 693.11). The fear gauge jumped: VIX is 24.22 and VIX3M 23.55, so near-term fear is higher than three-month fear (backwardation), which our rules call stress. VIX is higher than on 92.1% of days in the past year. Both bull put spreads are now red: SPY -$73.50 (-76.6% of its credit) and QQQ -$161.25 (-115.8%). No trigger fired: the stop is a loss of 2x the credit (SPY -$192, QQQ -$278.50).
**Why pass:** Stress rules say no new single-stock short premium and half-size risk (1.5% NAV per position). More importantly, both open trades already lose if US stocks keep falling, so a third bullish put spread would double down on a losing view (see Correlation & concentration). Rejected: (1) a new SPY/QQQ put spread at the higher IV: the premium is fat but it adds risk to the same bet while the market is falling; (2) a bear call spread to hedge: it would turn the book into a guess about direction right after a big move, with no edge shown. Capital at risk stays 3.4% of NAV.
**Numbers (all from the commands below):** SPY spread mark -1.695 (24 DTE, short strike 723 vs spot 740.24, short delta now 0.3114); QQQ spread mark -3.005 (28 DTE, short strike 650 vs spot 659.78). SPY expected 30-day move ±$38.93, QQQ ±$53.69. SPY probability of profit has dropped to 68.5% (from 78.5% at entry), QQQ to 58.6% (from 77.4%). Book Greeks: delta +12.56 share-equivalents, theta +$1.90/day, vega -$10.53 per IV point.
**Concept spotlight:**
- *Stress regime (why we shrink when fear spikes):* Normally long-dated fear (VIX3M) is higher than short-term fear (contango). When VIX rises above VIX3M the market is paying up for protection right now, which tends to come with big, fast moves. Our rule halves the allowed loss per trade (3% to 1.5% of NAV) and blocks new single-stock short premium. Example: today a new SPY spread would need a worst case under about $733, not $1,466. The idea is to survive the storm, not to predict it.
**What would prove this wrong:** If stocks rebound fast, we held through a dip and recover value as fear fades; if SPY closes below 723 or QQQ below 650, the short strikes go in the money and the 2x-credit stops get close. We will act on triggers, not hope.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-11-06 regime
python3 scripts/options_data.py --asof 2026-11-06 mark
python3 scripts/options_data.py --asof 2026-11-06 scan
python3 scripts/options_data.py --asof 2026-11-06 price-spread --symbol SPY --legs "SELL 1 P 723 2026-11-30;BUY 1 P 714 2026-11-30" --qty 1
python3 scripts/options_data.py --asof 2026-11-06 price-spread --symbol QQQ --legs "SELL 1 P 650 2026-12-04;BUY 1 P 640 2026-12-04" --qty 1
```

### 2026-11-04 — PASS (Cycle #25)
**Decision:** Hold both put spreads and open nothing new today.
**Market context in plain words:** Stocks bounced and the fear gauge cooled: VIX fell from 20.34 to 17.50 (VIX3M 19.35, contango, no stress), now higher than on 56.7% of days in the past year, which is middle of the road. SPY is 765.89 and QQQ 693.11. Both our bull put spreads gained: SPY +$43.50 (+45.3% of its credit) and QQQ +$12.25 (+8.8%). No trigger fired.
**Why pass:** In-between volatility gives no clear edge to sell or buy, and both open trades already profit if US stocks stay up (see Correlation & concentration). Rejected: (1) a new SPY or QQQ put spread: same view, more risk on it, and SPY's IV rank is only 42.6; (2) a debit spread to chase the bounce: after a rally and a VIX drop, options are cheaper but we have no reason to think the move continues. Capital at risk is 3.4% of NAV, so the limit is judgment, not rules.
**Numbers (all from the commands below):** SPY spread mark -0.525 (26 DTE, 50% target is a mark near -0.48); QQQ spread mark -1.27 (30 DTE). QQQ IV rank 81.6, IWM 25.8, DIA 28.0. Book Greeks: delta +6.51 share-equivalents, theta +$4.15/day, vega -$14.19 per IV point.
**Concept spotlight:**
- *Volatility drop helps sellers:* We are short options, so our vega is negative (-$14.19 per IV point). If IV falls one point and nothing else changes, we gain about $14. Today VIX fell about 2.8 points while SPY rose about 1.3%, so both forces (price up, IV down) pushed the spreads in our favor, which is why the SPY spread jumped from -$2.50 to +$43.50. The flip side: when VIX spikes, we lose even if prices barely move. Buying back at a profit when IV is low is often smart because the cheap part of the gain has already arrived.
**What would prove this wrong:** A fast sell-off with VIX back above 20 would turn today's gains red again; sitting out costs little because cash earns about 4.5% a year.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-11-04 regime
python3 scripts/options_data.py --asof 2026-11-04 mark
python3 scripts/options_data.py --asof 2026-11-04 scan
python3 scripts/options_data.py --asof 2026-11-04 price-spread --symbol SPY --legs "SELL 1 P 723 2026-11-30;BUY 1 P 714 2026-11-30" --qty 1
python3 scripts/options_data.py --asof 2026-11-04 price-spread --symbol QQQ --legs "SELL 1 P 650 2026-12-04;BUY 1 P 640 2026-12-04" --qty 1
```

### 2026-11-03 — PASS (Cycle #24)
**Decision:** Hold both put spreads and open nothing new today.
**Market context in plain words:** Stocks slipped again: SPY is 755.93 and QQQ 687.75. VIX rose to 20.34 (VIX3M 21.08, contango, no stress) and is higher than on 83.3% of days in the past year, so options are pricey, which normally favors selling premium. Our two bull put spreads are about flat (SPY -$2.50) and slightly red (QQQ -$32.25), with no trigger near.
**Why pass:** Both open trades profit if US stocks stay up. A third bullish put spread would be the same bet again (see Correlation & concentration), and the data feed was shaky today: the first regime and mark calls came back "429 Too Many Requests" and 14 of 30 symbols, including SPY, DIA and AAPL, could not be scanned. Rejected: (1) another QQQ/IWM put spread: same direction, more risk on one view; (2) a bear call spread as a hedge: it needs a bearish view we do not have, and picking from a partial scan is guessing. Capital at risk is 3.4% of NAV, far under the 25% cap, so the limit is judgment, not rules.
**Numbers (all from the commands below):** QQQ iv30 26.04%, expected 30-day move ±$51.35; SPY spread mark -0.985 (27 DTE); QQQ spread mark -1.715 (31 DTE). Net Greeks of the book: delta +8.36 share-equivalents, theta +$4.25/day, vega -$14.42 per IV point.
**Concept spotlight:**
- *Missing data means wait:* Our data comes from free, delayed public quotes, and the server sometimes says "429, slow down". A number we could not fetch is not zero and not "same as yesterday"; it is unknown. Example: with SPY unscanned we cannot compare it to QQQ, so we do not pretend to. We retried, got what we could, and skipped the new trade rather than guessing.
**What would prove this wrong:** A strong rebound in stocks while we sat out would mean we missed premium; that is an acceptable cost since cash earns about 4.5% a year meanwhile.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-11-03 regime
python3 scripts/options_data.py --asof 2026-11-03 mark
python3 scripts/options_data.py --asof 2026-11-03 scan
python3 scripts/options_data.py --asof 2026-11-03 price-spread --symbol SPY --legs "SELL 1 P 723 2026-11-30;BUY 1 P 714 2026-11-30" --qty 1
python3 scripts/options_data.py --asof 2026-11-03 price-spread --symbol QQQ --legs "SELL 1 P 650 2026-12-04;BUY 1 P 640 2026-12-04" --qty 1
```

### 2026-11-02 — OPEN QQQ bull put credit spread (Cycle #23)
**Decision:** Sell 1 QQQ Dec-04 650/640 put credit spread (id 2026-11-02-QQQ-BPCS-1), collecting $1.3925 per share ($139.25) with a worst case of $860.75.
**Market context in plain words:** The market calmed a little from Friday: VIX is 18.91 (VIX3M 20.38, contango, no stress), still higher than on 74.6% of days in the past year, so options remain pricey, which favors sellers. QQQ is $693.83 and the options market says a typical 30-day move is about ±$47.86 (iv30 24.061%). QQQ's IV rank is 98.8 (SPY 80, IWM 57.9, DIA 66.9), so QQQ pays the most for the same risk. Caveat: IV rank rests on only about 21 days of history.
**Why this strategy:** A bull put credit spread gets paid if QQQ stays above 650, about 6.3% below today's price, and we already hold a SPY spread of the same type, so we spread the bet across a different index. Rejected: (1) a bull call debit spread: buying options when they are expensive is the wrong side of the volatility risk premium; (2) an IWM 268/262 put spread: it failed the liquidity gate (`all_legs_liquid: false`, long leg open interest 414 < 500), so we skip it rather than accept a bad exit.
**The trade (from `price-spread`):**
| Action | Contracts | Type | Strike | Expiry | Fill |
|---|---|---|---|---|---|
| SELL | 1 | Put | 650 | 2026-12-04 | 7.185 |
| BUY | 1 | Put | 640 | 2026-12-04 | 5.7925 |

- Net credit: $1.3925/share = $139.25. Max profit $139.25, max loss $860.75 (width $10 × 100 − credit), breakeven 648.61, probability of profit 77.4%, fees round trip $2.60 (entry $1.30 recorded now). Max loss + fees = $863.35, under the 3% NAV cap (about $1,472); total capital at risk is 3.4% of NAV (limit 25%). Honest note: this risks about $6.20 to make $1, so it needs a win rate near 86%; the model says 77.4%. The rules allow it, but the edge is thin, and QQQ and SPY tend to fall together, so the two spreads are really one correlated bet.
- Profit target 50% of max profit (buy back near $0.70); stop loss if the loss reaches 2× the credit ($278.50); close or roll at 21 DTE (2026-11-13).
```
       139                     *******************************
           ---------------------------------------------------
                                          |                   
                              *           |                   
                                          |                   
                                          |                   
                                          |                   
                             *            |                   
                                          |                   
                                          |                   
      -861 ******************             |                   
           576.00                                       763.21
```
**Greeks in dollars (whole position):** delta +3.78 share-equivalents (if QQQ rises $1, gain about $3.80); theta +$2.30/day (if nothing else changes, about $2.30 a day from time decay in our favor); vega −$6.98 per IV point (if implied volatility rises one point, the position loses about $7); gamma −0.07.
**Concept spotlight:**
- *Sizing by max loss:* We do not decide "how many contracts do I want"; we decide how much we can lose and divide. The cap is 3% of NAV (about $1,472). One spread costs $860.75 + $2.60 fees = $863.35 of worst case, so 1.7 fits, rounded down to 1 contract. Two would risk $1,727, above the cap. Rounding down always keeps us inside the limit.
- *Relative IV rank:* IV rank says how expensive an underlying's options are compared with its own past year. Comparing it across the universe (QQQ 98.8 vs SPY 80 vs IWM 57.9) shows where selling premium pays best. The same $10-wide spread brings in more cash where implied volatility is high, because buyers are paying extra for protection.
**What would prove this wrong:** QQQ closing below 648.61 on Dec-04, or a sell-off that lifts the spread's mark to about 4.18 (a $2.785 loss per share, the 2× stop). A volatility spike hurts through vega even if QQQ holds.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-11-02 regime
python3 scripts/options_data.py --asof 2026-11-02 scan
python3 scripts/options_data.py --asof 2026-11-02 price-spread --symbol QQQ --legs "SELL 1 P 650 2026-12-04;BUY 1 P 640 2026-12-04" --qty 1
```

### 2026-10-30 — OPEN SPY bull put credit spread (Cycle #22)
**Decision:** Sell 1 SPY Nov-30 723/714 put credit spread (id 2026-10-30-SPY-BPCS-1), collecting $0.96 per share ($96) with a worst case of $804.
**Market context in plain words:** The market dropped and got more nervous. VIX is 20.17 with VIX3M at 21.06 (contango, no stress), and the VIX is higher than on 82.9% of days in the past year, so options are expensive: good for sellers. SPY is $757.11; the options market says a typical 30-day move is about ±$33.10 (iv30 15.251%). SPY's IV rank reads 100 but rests on only 20 days of history, so we lean on the VIX percentile.
**Why this strategy:** A bull put credit spread gets paid if SPY stays above 723, about 4.5% below today's price. Rejected: (1) a bull call debit spread: buying options when they are expensive is the wrong side of the volatility risk premium; (2) a spread with strikes near the old 748/740: SPY already fell through that area and it would just repeat the closed trade with less cushion. Rich premium after a drop is where selling pays best, while the farther strike gives room for more decline.
**The trade (from `price-spread`):**
| Action | Contracts | Type | Strike | Expiry | Fill |
|---|---|---|---|---|---|
| SELL | 1 | Put | 723 | 2026-11-30 | 5.11 |
| BUY | 1 | Put | 714 | 2026-11-30 | 4.15 |

- Net credit: $0.96/share = $96. Max profit $96, max loss $804 (width $9 × 100 − credit), breakeven 722.04, probability of profit 78.5%, fees round trip $2.60 (entry $1.30 recorded now). Max loss + fees = $806.60, under the 3% NAV cap and 1.6% of NAV at risk (limit 25%). Honest note: this risks about $8.40 to make $1, so it needs a win rate near 89%; the model says 78.5%. The rules allow it, but it is thin; the edge, if any, is the rich VIX.
- Profit target 50% of max profit (buy back near $0.48); stop loss if the loss reaches 2× the credit ($192); close or roll at 21 DTE (2026-11-09).
```
        96                       *****************************
           ---------------------*-----------------------------
                                         |                    
                                         |                    
                                         |                    
                               *         |                    
                                         |                    
                                         |                    
                                         |                    
                              *          |                    
      -804 *******************           |                    
           642.60                                       832.82
```
**Greeks in dollars (whole position):** delta +3.89 share-equivalents (if SPY rises $1, gain about $4); theta +$1.56/day (if nothing else changes, about $1.60 a day from time decay in our favor); vega −$7.81 per IV point (if implied volatility rises one point, the position loses about $8); gamma −0.12.
**Concept spotlight:**
- *Strike distance vs. credit:* The farther the short strike is from the price, the safer the trade and the smaller the credit. Last time we sold 748 when SPY was $770 (2.8% away) and took $1.10 on an $8-wide spread. Now we sell 723 at $757 (4.5% away) and take $0.96 on a $9-wide spread. Higher IV pays us for the extra cushion, but cushion is never free.
**What would prove this wrong:** SPY closing below 722.04 on Nov-30, or a further sell-off that lifts the spread's mark to about 2.88 (a $1.92 loss per share, the 2× stop). A volatility spike hurts through vega even if SPY holds.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-10-30 regime
python3 scripts/options_data.py --asof 2026-10-30 scan
python3 scripts/options_data.py --asof 2026-10-30 price-spread --symbol SPY --legs "SELL 1 P 723 2026-11-30;BUY 1 P 714 2026-11-30" --qty 1
```

### 2026-10-30 — CLOSE SPY bull put credit spread (Cycle #22)
**Decision:** Close 2026-10-19-SPY-BPCS-1 (SPY Nov-20 748/740 put spread, 2 lots) at 21 DTE; not rolled into the same strikes.
**Market context in plain words:** We sold this spread when SPY was $769.89, collecting $1.1025 per share. SPY has since fallen to $757.11, closer to our short strike of 748, so the spread is worth more to buy back than we sold it for. At mid it is worth $1.86 (`mark`), a paper loss of $151.50 (-68.7% of the credit). The stop (2× credit, -$441) was not reached.
**Why close (not hold or roll):** Rejected: (1) hold to expiry: the 21-DTE rule exists because the position's sensitivity to price swings (gamma) grows near expiration, and SPY is only $9 above the short strike; (2) roll to the same strikes later: that would keep a position whose cushion has shrunk. We instead evaluated a fresh trade on its own merits (see the OPEN entry).
**The trade (closing, from `price-spread`):**
| Action | Contracts | Type | Strike | Expiry | Fill |
|---|---|---|---|---|---|
| BUY (to close) | 2 | Put | 748 | 2026-11-20 | 8.3875 |
| SELL (to close) | 2 | Put | 740 | 2026-11-20 | 6.50 |

Net debit $1.8875/share = $377.50. Opened at a $1.1025 credit. Fees: entry $2.60 + exit $2.60 = $5.20.
**Outcome:** Realized P&L = -(1.8875 − 1.1025) × 100 × 2 − 5.20 = **-$162.20**.
**What drove the P&L (estimated from entry Greeks):** Mostly price. Entry delta was about +9.9 share-equivalents and SPY fell about $12.8, which costs roughly $125. Time decay (theta about +$2.3/day over 11 days) gave back roughly $25, and the rise in implied volatility (VIX 17.55 to 20.17, vega about −$17/point) cost the rest.
**Lesson:** Selling premium wins small and loses big when the market drops; closing at 21 DTE at -$162 was far better than the -$441 stop or a full loss of $1,380. The loss on the old spread is gone; it should not push us to "win it back".
**Concept spotlight:**
- *Sunk cost:* Money already lost is not a reason to take, or avoid, the next trade. The only question today is: at today's prices, does a new trade meet the rules? We judged the new trade alone.
**What would prove this wrong:** SPY rebounding above $770 before Nov-20; the spread would have expired worthless and we would have kept $220. The 21-DTE rule accepts that miss.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-10-30 mark
python3 scripts/options_data.py --asof 2026-10-30 price-spread --symbol SPY --legs "BUY 1 P 748 2026-11-20;SELL 1 P 740 2026-11-20" --qty 2
```
**Your reflection:**

### 2026-10-29 — PASS (Cycle #21)
**Decision:** Hold the SPY Nov-20 748/740 put spread and open nothing new today.
**Market context in plain words:** SPY slipped to $769.89 and VIX eased to 16.37 (VIX3M 18.91, contango, no stress). The VIX is higher than on only 36.5% of days in the past year: calm, but not cheap enough to clearly favor buying options. Options imply a typical 30-day SPY move of about ±$27.67 (iv30 12.534%). IV history is 19 days, one short of the 20 needed, so the VIX percentile is still the proxy. Our spread is green: mark -0.96 vs -1.1025 at entry, a $28.50 paper gain (+12.9% of the credit). It has 22 days left; tomorrow it reaches 21 DTE, where the rules say close or roll.
**Why not trade:** Rejected: (1) a second SPY/QQQ spread, which doubles the same bullish bet; (2) a debit spread to "buy cheap volatility": the VIX percentile of 36.5 is not low enough (rule: 30 or below) to justify it.
**Concept spotlight:**
- *Time-decay curve:* An option's time value does not melt evenly; it melts faster as expiry nears. Our spread's theta is +$4.20/day with 22 days left, and that daily gain grows as the date approaches, but so does gamma (price sensitivity). That trade-off is why we exit near 21 DTE rather than squeeze out the last few dollars.
**Position check (from `price-spread`, qty 2):** max profit $190.00 (at today's fills), max loss $1,410.00, breakeven 747.05, probability of profit 77.8%, fees round trip $5.20. Greeks in dollars: delta +10.56 (SPY up $1 gains about $11), theta +$4.20/day (about $4 a day from time decay if nothing else changes), vega -$17.54 per IV point (a one-point rise in implied volatility costs about $18).
```
SPY P&L at expiry: max +$190 above 748; breakeven 747.05; max -$1,410 below 740
```
**What would prove this wrong:** SPY sliding through 747.05 before Nov-20 turns the paper result into a real loss; sitting out means missed income. Passing costs opportunity, never principal.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-10-29 regime
python3 scripts/options_data.py --asof 2026-10-29 scan
python3 scripts/options_data.py --asof 2026-10-29 mark
python3 scripts/options_data.py --asof 2026-10-29 price-spread --symbol SPY --legs "SELL 1 P 748 2026-11-20;BUY 1 P 740 2026-11-20" --qty 2
```

### 2026-10-28 — PASS (Cycle #20)
**Decision:** Hold the SPY Nov-20 748/740 put spread and open nothing new today.
**Market context in plain words:** SPY is $771.42, slightly higher, and VIX eased to 17.30 (VIX3M 19.32, contango, no stress). The VIX is higher than on 53.6% of days in the past year: an in-between reading with no clear lean. Options imply a typical 30-day SPY move of about ±$29.25 (iv30 13.224%). IV history is only 18 days, so the VIX percentile is the proxy. Our spread is green: mark -0.955 vs -1.1025 at entry, a $29.50 paper gain (+13.4% of the credit). Its 21-DTE date is 2026-10-30, so the next decision is close or roll.
**Why not trade:** Rejected: (1) a second SPY/QQQ put spread, which doubles the same bullish bet; (2) a single-stock trade, since an in-between regime gives no edge and single names add earnings risk.
**Concept spotlight:**
- *Opportunity cost of waiting:* Cash that is not in a trade still earns about 4.5% a year in this paper account, roughly $6 a day on $48,000. A trade therefore has to beat that quiet baseline after fees and risk, so skipping a mediocre setup is not "doing nothing", it is choosing the baseline.
**Position check (from `price-spread`, qty 2):** max profit $190.00 (at today's fills), max loss $1,410.00, breakeven 747.05, probability of profit 76.8%, fees round trip $5.20. Greeks in dollars: delta +9.88 (SPY up $1 gains about $10), theta +$3.84/day (about $4 a day from time decay if nothing else changes), vega -$16.28 per IV point (a one-point rise in implied volatility costs about $16).
```
SPY P&L at expiry: max +$190 above 748; breakeven 747.05; max -$1,410 below 740
```
**What would prove this wrong:** A fast SPY drop below 748 before Nov-20 would turn the held spread red toward its stop; a calm drift up would make passing cost nothing.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-10-28 regime
python3 scripts/options_data.py --asof 2026-10-28 mark
python3 scripts/options_data.py --asof 2026-10-28 price-spread --symbol SPY --legs "SELL 1 P 748 2026-11-20;BUY 1 P 740 2026-11-20" --qty 2
```

### 2026-10-27 — PASS (Cycle #19)
**Decision:** Hold the SPY Nov-20 748/740 put spread and open nothing new today.
**Market context in plain words:** Stocks bounced: SPY is $770.69 and options got cheaper. VIX is 17.54 with VIX3M at 19.46 (contango, no stress); the VIX is higher than on 56.7% of days in the past year, an in-between reading with no clear lean. Options imply a typical 30-day SPY move of about ±$29.92 (iv30 13.541%). IV history is only 17 days, so the VIX percentile is the proxy. Our spread is slightly green: mark -1.04 vs -1.1025 at entry, a $12.50 paper gain (+5.7% of the credit).
**Why not trade:** Rejected: (1) another SPY/QQQ put spread — the same bullish bet twice; (2) a single-stock spread — equity-correlated, and an in-between regime gives no edge to justify it. Capacity is fine, but allowed is not worthwhile.
**Concept spotlight:**
- *Short-leg delta as a rough chance of finishing in the money:* A put's delta is roughly the market's estimate of the odds it ends up in the money. Our short 748 put has delta -0.2282, so the market sees about a 23% chance SPY finishes below 748 on Nov-20. That is why we choose short strikes between 0.16 and 0.30 delta: low enough that we usually keep the credit, high enough to be paid for the risk. It is a rule of thumb, not a guarantee.
**Position check (from `price-spread`, qty 2):** max profit $206.00 (at today's fills), max loss $1,394.00, breakeven 746.97, probability of profit 76.4%, fees round trip $5.20. Greeks in dollars: delta +10.10 (SPY up $1 gains about $10), theta +$3.72/day (about $4 a day from time decay if nothing else changes), vega -$16.28 per IV point (a one-point rise in implied volatility costs about $16).
```
SPY P&L at expiry: max +$206 above 748; breakeven 746.97; max -$1,394 below 740
```
**What would prove this wrong:** SPY sliding through 746.97 before Nov-20 turns the paper result into a real loss; sitting out means missed income. Passing costs opportunity, never principal.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-10-27 regime
python3 scripts/options_data.py --asof 2026-10-27 scan
python3 scripts/options_data.py --asof 2026-10-27 mark
python3 scripts/options_data.py --asof 2026-10-27 price-spread --symbol SPY --legs "SELL 1 P 748 2026-11-20;BUY 1 P 740 2026-11-20" --qty 2
```

### 2026-10-26 — PASS (Cycle #18)
**Decision:** Hold the SPY Nov-20 748/740 put spread and open nothing new today.
**Market context in plain words:** SPY recovered a little to $765.19 and options got cheaper again. VIX is 18.32 with VIX3M at 19.90 (contango, no stress), and the VIX is higher than on 65.9% of days in the past year, which leans toward selling premium. Options imply a typical 30-day SPY move of about ±$30.90 (iv30 14.087%). IV history is only 16 days, so the VIX percentile is the proxy. Our spread improved: mark -1.345 vs -1.1025 at entry, a $48.50 paper loss (-22.0% of the credit), down from -38.8% on Friday.
**Why not trade:** Rejected: (1) another SPY/QQQ put spread — the same bullish bet again while the first is still red; (2) a single-stock spread — equity-correlated, and it would need earnings-date research that has no edge to justify it today. Capacity is fine (1 of 5 new positions this week), but allowed is not worthwhile.
**Concept spotlight:**
- *Assignment risk (why we close before expiration):* The seller of a put can be forced to buy 100 shares per contract at the strike if the put finishes in the money. Our short 748 put is a seller's obligation. The long 740 put is our protection: if SPY ended below 740 we would be assigned at 748 and could use the 740 put to sell at 740, so the loss stops at the $8 width less the credit. That is why our max loss is defined. Practically, we close at 21 DTE (2026-10-30 for this trade) rather than hold into expiration week, when assignment surprises are most likely.
**Position check (from `price-spread`, qty 2, closing-equivalent quotes today):** max profit $264.50 (at today's fills), max loss $1,335.50, breakeven 746.68, probability of profit 71.1%, fees round trip $5.20. Greeks in dollars: delta +11.94 (SPY up $1 gains about $12), theta +$3.02/day (about $3 a day from time decay if nothing else changes), vega -$15.92 per IV point (a one-point rise in implied volatility costs about $16).
**What would prove this wrong:** SPY sliding through 746.68 before Nov-20 turns the paper loss real; sitting out a bounce means missed income. Passing costs opportunity, never principal.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-10-26 regime
python3 scripts/options_data.py --asof 2026-10-26 scan
python3 scripts/options_data.py --asof 2026-10-26 mark
python3 scripts/options_data.py --asof 2026-10-26 price-spread --symbol SPY --legs "SELL 1 P 748 2026-11-20;BUY 1 P 740 2026-11-20" --qty 2
```

### 2026-10-23 — PASS (Cycle #17)
**Decision:** Hold the SPY Nov-20 748/740 put spread and open nothing new today.
**Market context in plain words:** Stocks slipped again (SPY $762.94) and options got pricier. VIX is 19.16 with VIX3M at 20.39 (contango, no stress), and the VIX is higher than on 77.0% of days in the past year, which leans toward selling premium. Options imply a typical 30-day SPY move of about ±$31.82 (iv30 14.549%). IV history is only 15 days, so the VIX percentile is the proxy. Our spread is down: mark -1.53 vs -1.1025 at entry, an $85.50 paper loss (-38.8% of the credit).
**Why not trade:** Rejected: (1) another SPY/QQQ put spread — the same bullish bet again while the first is red, which is averaging down; (2) a spread on a single stock — no earnings-date research justifies a new idea just because selling is favored. Capacity is fine (1 of 5 new positions this week, 2.8% NAV at risk), but allowed is not worthwhile.
**Concept spotlight:**
- *Liquidity (open interest & bid-ask width):* Open interest is how many contracts exist; the bid-ask width is the gap between what buyers pay and sellers ask. Liquid options have lots of contracts and a tiny gap, so our simulated fills stay close to the middle price. Example: our short 748 put has open interest 2,817 and quotes 7.38 / 7.45, a gap of $0.07; the long 740 put has 47,608 contracts and a $0.05 gap. Thin options can cost far more to get in and out of, so the rules require both legs to pass.
**Position check (from `price-spread`, qty 2):** max profit $300.00 (at today's fills), max loss $1,300.00, breakeven 746.50, probability of profit 68.8%, fees round trip $5.20. Greeks in dollars: delta +12.42 (SPY up $1 gains about $12), theta +$2.18/day (about $2 a day from time decay if nothing else changes), vega -$14.72 per IV point (a one-point rise in implied volatility costs about $15).
**What would prove this wrong:** SPY sliding through 746.50 before Nov-20 turns the paper loss into a real one; sitting out a bounce means missed income. Passing costs opportunity, never principal.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-10-23 regime
python3 scripts/options_data.py --asof 2026-10-23 scan
python3 scripts/options_data.py --asof 2026-10-23 mark
python3 scripts/options_data.py --asof 2026-10-23 price-spread --symbol SPY --legs "SELL 1 P 748 2026-11-20;BUY 1 P 740 2026-11-20" --qty 2
```

### 2026-10-22 — PASS (Cycle #16)
**Decision:** Hold the SPY Nov-20 748/740 put spread and open nothing new today.
**Market context in plain words:** SPY slipped about 1% to $764.92 and options got pricier. VIX is 18.31 with VIX3M at 19.74 (contango, no stress), and the VIX is higher than on 66.7% of days in the past year, which leans toward selling premium. Options imply a typical 30-day SPY move of about ±$31.14 (iv30 14.198%). IV history is only 14 days, so IV rank is unavailable and the VIX percentile is the proxy. Our spread moved against us: mark -1.415 vs -1.1025 at entry, a $62.50 paper loss (-28.3% of the credit).
**Why not trade:** Rejected: (1) a second put spread on SPY, QQQ or IWM — the same bullish bet again, right after it started losing, which is averaging down; (2) a spread on a non-equity name such as GLD or TLT — their option prices are not rich enough to justify a new idea just to feel diversified (TLT iv30 13.869%, GLD 20.788%). Capacity is fine (1 of 5 new positions this week, 2.8% NAV at risk of the 25% limit), but allowed is not worthwhile.
**Concept spotlight:**
- *Mark-to-market (paper loss vs realized loss):* Every day we re-price the spread at today's mid quotes. That number is our "mark". Today's mark says closing would cost $1.415 per share against $1.1025 received, so we are down $62.50 on paper. Nothing is lost for real until we close; and the rules decide when to close: the stop is a loss of 2× the credit ($441), far from $62.50. Paper losses are information, not instructions.
**Position check (from `price-spread`, qty 2):** max profit $280.00 (at today's fills), max loss $1,320.00, breakeven 746.60, probability of profit 70.3%, fees round trip $5.20. Greeks in dollars: delta +11.86 (SPY up $1 gains about $12), theta +$2.38/day (about $2 a day from time decay if nothing else changes), vega -$15.60 per IV point (a one-point rise in implied volatility costs about $16).
**What would prove this wrong:** SPY sliding through 747 before Nov-20 turns the paper loss real; sitting out a bounce means missed income. Passing costs opportunity, never principal.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-10-22 regime
python3 scripts/options_data.py --asof 2026-10-22 scan
python3 scripts/options_data.py --asof 2026-10-22 mark
python3 scripts/options_data.py --asof 2026-10-22 price-spread --symbol SPY --legs "SELL 1 P 748 2026-11-20;BUY 1 P 740 2026-11-20" --qty 2
```

### 2026-10-21 — PASS (Cycle #15)
**Decision:** Hold the SPY Nov-20 748/740 put spread and open nothing new today.
**Market context in plain words:** Options got a little cheaper. VIX is 16.69 with VIX3M at 18.70 (contango, no stress), and the VIX is higher than on 42.5% of days in the past year, which is the middle of the range. SPY rose to $772.70 and options imply a typical 30-day move of about ±$28.77 (iv30 12.985%). IV history is only 13 days, so IV rank is unavailable and the VIX percentile is the proxy. Our spread moved our way: mark -0.98 vs -1.1025 at entry, a $24.50 paper gain (+11.1%).
**Why not trade:** Rejected: (1) a second SPY or QQQ put spread — same bet twice, see [correlation](#2026-10-20--pass-cycle-14); (2) a bullish debit spread — with the VIX in the middle of its range, neither buying nor selling premium has a clear edge, and the rules prefer skipping to forcing a trade. Capacity is fine (1 of 5 new positions this week, 2.8% NAV at risk of the 25% limit), but allowed is not worthwhile.
**Concept spotlight:**
- *Profit target (the 50% rule):* A credit spread's best case is keeping the whole credit, but the last half of it comes slowly and carries the same worst case. So the rules close it once half the maximum profit is earned. Example: our spread's max profit is $194.00, so the target is about $97 of profit; we are at +$24.50, roughly a quarter of the way, so we hold. Taking profit early frees up risk budget for the next idea.
**Position check (from `price-spread`, qty 2):** max profit $194.00, max loss $1,406.00, breakeven 747.03, probability of profit 76.8%, fees round trip $5.20. Greeks in dollars: delta +9.32 (SPY up $1 gains about $9), theta +$2.94/day (about $3 a day from time decay if nothing else changes), vega -$17.28 per IV point (a one-point rise in implied volatility costs about $17).
**What would prove this wrong:** A steady rally while we sit out means missed income; a sharp drop hits the open spread regardless. Passing costs opportunity, never principal.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-10-21 regime
python3 scripts/options_data.py --asof 2026-10-21 scan
python3 scripts/options_data.py --asof 2026-10-21 mark
python3 scripts/options_data.py --asof 2026-10-21 price-spread --symbol SPY --legs "SELL 1 P 748 2026-11-20;BUY 1 P 740 2026-11-20" --qty 2
```

### 2026-10-20 — PASS (Cycle #14)
**Decision:** Hold the SPY Nov-20 748/740 put spread and open nothing new today.
**Market context in plain words:** Calm and slightly pricey options. VIX is 17.73 with VIX3M at 19.16 (contango, no stress), and the VIX is higher than on 60.3% of days in the past year. SPY is $769.87 and options imply a typical 30-day move of about ±$29.31 (iv30 13.28%). IV history is only 12 days, so IV rank is unavailable and the VIX percentile is the proxy. Our spread is basically flat: mark -1.115 vs -1.1025 at entry, a $2.50 paper loss.
**Why not trade:** Rejected: (1) a second SPY put spread — it would be the same bet twice, so one bad week in the index would hit both; (2) a bullish debit spread on QQQ — we lost on two of those last week and buying premium goes against a 60th-percentile VIX. The rules allow a new position (1 of 5 this week, 2.8% NAV at risk of the 25% limit), but allowed is not the same as worthwhile. Skipping a day is a legitimate trade.
**Concept spotlight:**
- *Correlation & concentration:* Correlation says how much two positions move together. SPY, QQQ and most big stocks rise and fall on the same days, so three "different" trades can behave like one big trade. Example from this portfolio: our SPY put spread loses if the market drops. Add a QQQ put spread and a drop hurts both at once, so the real risk is the sum of the two max losses ($1,380.50 each time), not a diversified average. Spreading risk across unrelated things (or just waiting) keeps any single event from mattering much.
**Position check (from `price-spread`, qty 2):** max profit $219.50, max loss $1,380.50, breakeven 746.90, probability of profit 74.3%, fees round trip $5.20. Greeks in dollars: delta +10.04 (SPY up $1 gains about $10), theta +$2.52/day (about $2.50 a day from time decay if nothing else changes), vega -$16.94 per IV point (a one-point rise in implied volatility costs about $17).
**What would prove this wrong:** SPY rallying steadily while we sit out means we missed income; a sharp drop would hit the open spread regardless. Passing only costs us opportunity, never principal.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-10-20 regime
python3 scripts/options_data.py --asof 2026-10-20 scan
python3 scripts/options_data.py --asof 2026-10-20 mark
python3 scripts/options_data.py --asof 2026-10-20 price-spread --symbol SPY --legs "SELL 1 P 748 2026-11-20;BUY 1 P 740 2026-11-20" --qty 2
```

### 2026-10-19 — OPEN SPY bull put credit spread (Cycle #13)
**Decision:** Sell 2 SPY Nov-20 748/740 put credit spreads (id 2026-10-19-SPY-BPCS-1), collecting $1.1025 per share ($220.50) with a worst case of $1,379.50.
**Market context in plain words:** Calm market with fair-to-rich option prices. VIX is 17.55 with VIX3M at 19.16 (contango, no stress) and the VIX is higher than on 58.3% of days in the past year, so options are a bit pricier than usual. SPY is $769.89; the options market says a typical 30-day move is about ±$28.90 (iv30 13.10%). IV history is only 11 days, so IV rank is unavailable and the VIX percentile is the proxy. After a stretch of sitting in cash since the Oct-16 close, the 50-65 zone points toward modest premium selling rather than buying.
**Why this strategy:** A bull put credit spread gets paid if SPY stays above 748. Rejected: (1) another bull call debit spread — we just lost money on two of them, and buying premium is the opposite of what a 58th-percentile VIX favors; (2) an iron condor — it also bets SPY stays under a call-side strike, and we have no view that capping the upside earns enough extra credit here. The put spread wins because the short strike (0.25 delta, 21 points below spot, inside the 1-sigma expected move) sits well under today's price and the long 740 put makes the worst case a known number.
**The trade (from `price-spread`):**
| Action | Contracts | Type | Strike | Expiry | Fill |
|---|---|---|---|---|---|
| SELL | 2 | Put | 748 | 2026-11-20 | 5.6275 |
| BUY | 2 | Put | 740 | 2026-11-20 | 4.525 |

- Net credit: $1.1025/share = $220.50 for 2 contracts. Max profit $220.50, max loss $1,379.50 (width $8 × 100 × 2 = $1,600 − credit), breakeven 746.90, probability of profit 74.2%, fees round trip $5.20 (entry $2.60 recorded now). Max loss + fees = $1,384.70, under the 3% NAV cap ($1,474) and 2.8% of NAV as capital at risk (limit 25%).
- Profit target 50% of max profit (buy back near $0.55); stop loss if the loss reaches 2× the credit ($441); close or roll at 21 DTE (Oct 30 → Nov 20 expiry gives a 21-DTE date of 2026-10-30).
```
       220                        ****************************
           ---------------------------------------------------
                                        |                     
                                 *      |                     
                                        |                     
                                        |                     
                                        |                     
                                        |                     
                                *       |                     
                                        |                     
     -1380 *********************        |                     
           666.00                                       846.88
```
**Greeks in dollars (whole position):** delta +9.86 share-equivalents (if SPY rises $1, the position gains about $10); theta +$2.32/day (if nothing else changes, about $2 a day from time decay in our favor); vega −$16.88 per IV point (if implied volatility rises one point, the position loses about $17); gamma −0.30.
**Concept spotlight:**
- *Credit vertical spread (bull put spread):* You sell one put and buy a cheaper put further down, in the same expiry. The money comes in on day one — the credit — and you keep all of it if SPY finishes above the short strike (748). Here we sell the 748 put for 5.6275 and buy the 740 put for 4.525, net $1.1025. The 740 put is insurance: no matter how far SPY falls, the most we lose is the $8 strike gap minus the credit, $6.8975 per share. Compare with the debit spreads we held earlier ([Credit vs debit](#concept-index)): there we paid first and hoped; here we are paid first and hope nothing bad happens.
- *Risk/reward ratio vs. win rate:* This trade risks $1,379.50 to make $220.50 — about 6.3 dollars risked per dollar of potential profit. That only works if it wins often: break-even needs a win rate near 86%, and the model says 74.2%. In plain words, the rules let us take it, but it is not a bargain; selling premium pays on average only when the options are priced richer than the real moves, which is the [volatility risk premium](#concept-index). We are testing that, with a small stake, not assuming it.
**What would prove this wrong:** SPY closing below 746.90 at Nov-20, or a fast drop that pushes the spread's mark to about 3.31 (a $2.21 loss per share vs. the credit, the 2× stop) well before then. A volatility spike hurts us through vega even if SPY barely moves.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-10-19 regime
python3 scripts/options_data.py --asof 2026-10-19 scan
python3 scripts/options_data.py --asof 2026-10-19 price-spread --symbol SPY --legs "SELL 1 P 748 2026-11-20;BUY 1 P 740 2026-11-20" --qty 2
```

### 2026-10-16 — PASS (Cycle #12)
**Decision:** Open nothing new; the portfolio is 100% cash after the SPY close.
**Market context:** Cboe throttled our VIX requests (HTTP 429), so today we do not know the VIX, VIX3M or whether the market is stressed. BXM 2579.50 and PUT 3703.48 did load. SPY is $768.93, expected 30-day move ±$27.97 (iv30 12.69%, from `scan`). Our rules say unknown stress counts as stress: no new single-stock premium selling and half the usual size limit (1.5% NAV).
**Why pass:** Rejected: (1) a fresh SPY bull call spread — it would repeat the bet we just closed with no regime read to justify it; (2) a bull put credit spread on SPY — selling premium blind to the VIX percentile means we cannot tell if we are paid enough for the risk. Flying with an instrument missing is the one time to wait.
**What I checked:** `regime` (exit 0, five null fields), `mark`, `scan` of 30 symbols (IV history only 10 days, so no IV rank), `record-iv` (30 appended).
**Concept spotlight:**
- *Term structure (contango/backwardation):* VIX measures expected volatility over 30 days; VIX3M over 3 months. Normally the longer one is higher (contango, e.g. 16.75 vs 18.65 yesterday) because the future is less certain. When the short-term number jumps above the long-term one (backwardation), traders are paying up for protection right now: a stress signal. That is why a missing VIX is treated cautiously: we cannot rule it out.
**What would prove this wrong:** A calm, rich-premium day we sat out. Missing it costs nothing.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-10-16 regime
python3 scripts/options_data.py --asof 2026-10-16 scan
```

### 2026-10-16 — CLOSE SPY bull call debit spread (Cycle #12)
**Decision:** Close 2026-10-02-SPY-BCDS-1 (SPY 773/800 Nov-06 call spread, 1 lot) because it reached 21 days to expiry; do not roll.
**Market context in plain words:** We paid $9.70 per share for the right to profit if SPY rose above 773. SPY peaked near $779-ish earlier, but today it is $768.93, below our long strike. The spread is worth about $7.48 at mid (`mark`), -22.9%.
**Why close (not hold or roll):** Rejected: (1) hold to expiry — gamma risk grows near expiration (see [Gamma & why 21 DTE](#concept-index)) and SPY needs about +$13.8 (to $782.70 = 773 + 9.70 debit) just to break even; (2) roll to a later spread — it would be a new bullish bet with VIX data missing, so it must clear every entry rule fresh and cannot today.
**The trade (closing, from `price-spread`):**
| Action | Contracts | Type | Strike | Expiry | Fill |
|---|---|---|---|---|---|
| SELL (to close) | 1 | Call | 773 | 2026-11-06 | 8.0475 |
| BUY (to close) | 1 | Call | 800 | 2026-11-06 | 0.5875 |

Net credit $7.46/share = $746.00. Opened at a $9.70 debit. Fees: entry $1.30 + exit $1.30 = $2.60.
**Outcome:** Realized P&L = -(−7.46 + 9.70) × 100 − 2.60 = **-$226.60** (-23.4% of the debit).
**What drove the P&L (estimated from entry Greeks):** Price and time. Delta was about +40 share-equivalents (logged 2026-10-15), so the SPY decline hurt; theta of about -$10 to -$14/day over 14 days took roughly $150. The spread was +42% on Oct 6 and gave it all back — we had no profit-taking rule below +100%.
**Lesson:** A +42% gain unrealized is not a gain. A profit target that never triggers is only a wish; consider stating a partial-profit rule at entry.
**What would prove this wrong:** SPY rallying above $780 before Nov-06. We would have recovered; the 21-DTE rule exists because that is not predictable.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-10-16 mark
python3 scripts/options_data.py --asof 2026-10-16 price-spread --symbol SPY --legs "SELL 1 C 773 2026-11-06;BUY 1 C 800 2026-11-06" --qty 1
```
**Your reflection:**

### 2026-10-15 — PASS (Cycle #11)
**Decision:** Open nothing new today; hold the SPY spread.
**Market context:** VIX 16.75 (44th percentile of the past year, contango, no stress). SPY $770.41 is slightly below where we bought. Options are neither cheap nor rich, so neither buying nor selling premium has an edge.
**Why pass:** Rejected: (1) another bull call spread — doubles a bet that is already -11.3%; (2) a bull put credit spread on SPY — a 44th-percentile VIX pays little for the risk. The SPY spread (delta +40 share-equivalents, theta -$14.03/day, vega +$40.41 per IV point, from `price-spread`) reaches 21 DTE tomorrow, when the rules say close or roll.
**What I checked:** `regime` (no errors), `mark` (SPY spread mark 8.605, no triggers), `scan` of 30 symbols (SPY iv30 13.0%, expected move ±$28.70), `record-iv`.
**What would prove this wrong:** A strong rally we sat out. Missing a move costs nothing.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-10-15 regime
python3 scripts/options_data.py --asof 2026-10-15 scan
python3 scripts/options_data.py --asof 2026-10-15 price-spread --symbol SPY --legs "BUY 1 C 773 2026-11-06;SELL 1 C 800 2026-11-06" --qty 1
```

### 2026-10-14 — PASS (Cycle #10)
**Decision:** Open nothing new today.
**Market context:** VIX 16.19 (34th percentile of the past year, contango, no stress). SPY $770.72 and QQQ $732.55 fell again. Options are still on the cheap side, but we just got stopped out of one bullish bet and still hold another.
**Why pass:** Opening a fresh bullish spread right after a stop-out is chasing the loss back. Rejected: (1) a new QQQ call spread at lower strikes — same bet that just failed; (2) a bull put credit spread on SPY — VIX in the 34th percentile pays little for the risk. SPY's remaining spread has its own 21-DTE decision on 2026-10-16.
**What I checked:** `regime` (no stress, no errors), `mark`, `scan` of all 30 symbols (SPY iv30 12.8%, expected move ±$28.18; INTC 65.1% and AMD 57.2% richest, single-stock), `record-iv`.
**What would prove this wrong:** A sharp rebound that we sat out. Missing a move costs nothing; a forced trade costs real (paper) money.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-10-14 regime
python3 scripts/options_data.py --asof 2026-10-14 scan
```

### 2026-10-14 — CLOSE QQQ bull call debit spread (Cycle #10)
**Decision:** Close 2026-10-05-QQQ-BCDS-1 (QQQ 760/790 Nov-06 call spread, 1 lot) because the stop-loss fired.
**Market context in plain words:** QQQ drifted down from $757-ish when we bought to $732.55. A call spread needs the price to rise; instead it fell, so the spread we paid $10.83 for is now worth about $3.56 at mid. That is -67.1% of what we paid, past our -50% limit.
**Why close (not hold or roll):** The rule was written before the trade, when we were calm. Rejected: (1) hold and hope — QQQ would need to rally above $763.54 (breakeven of the closing trade's mirror) to recover, and only ~23 days remain; (2) roll to a later expiry — a roll means paying more premium for the same failed thesis, and the thesis (QQQ rises) is not better today than on Oct 5.
**The trade (closing):**
| Action | Contracts | Type | Strike | Expiry | Fill |
|---|---|---|---|---|---|
| SELL (to close) | 1 | Call | 760 | 2026-11-06 | 4.00 |
| BUY (to close) | 1 | Call | 790 | 2026-11-06 | 0.455 |

Net credit received $3.545/share = $354.50. Opened at a $10.8325 debit. Fees: entry $1.30 + exit $1.30 = $2.60.
**Outcome:** Realized P&L = -(−3.545 + 10.8325) × 100 − 2.60 = **-$731.35** (-67.5% of the debit).
**What drove the P&L (estimated from entry Greeks):** Mostly price: delta was about +25 share-equivalents, and QQQ fell roughly $25 from entry, which accounts for most of the loss. Time decay (theta about -$16/day over 9 days, ≈ -$140) took a further bite. Implied volatility moved little (vega effect small).
**Position risk at the end:** the max loss was always capped at $1,083 (2.2% of NAV); the stop kept us from taking all of it.
**Concept spotlight:**
- *Stop-loss:* a pre-decided exit price. Example: we bought this spread for $10.83 and said we would sell if it fell to half, about $5.42. The market blew through it (it hit $3.56), so we exit at the next price, not the ideal one. A stop does not guarantee the exact loss; it prevents a bad trade from becoming a worse one.
- *Rolling:* closing a position and opening a similar one further out in time (or at different strikes) to give the idea more time. Example: sell this Nov-06 spread and buy a Dec spread. It is only sensible if you would open that new trade fresh today; otherwise it is just a way to avoid admitting a loss.
**What would prove this wrong:** QQQ rallying hard this week. We would have recovered some money by holding, but the rule exists because that outcome is not predictable.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-10-14 mark
python3 scripts/options_data.py --asof 2026-10-14 price-spread --symbol QQQ --legs "SELL 1 C 760 2026-11-06;BUY 1 C 790 2026-11-06" --qty 1
```
**Your reflection:**

### 2026-10-13 — PASS (Cycle #9)
**Decision:** Open nothing new; hold both bull call spreads (no trigger fired).
**Market context:** SPY slipped to $776.82 and QQQ to $742.09. The VIX is 15.44 (19th percentile of the past year, contango, no stress): options are still cheap. SPY spread is +$200.50 (+20.7%); QQQ spread is -$503.75 (-46.5%). The QQQ stop is -50% of the debit, a spread value of about 5.42 versus 5.795 now, so only about $38 from being triggered. Both are at 24 DTE; the 21-DTE exit arrives 2026-10-16.
**Why pass:** Both holdings are one bet (US large caps up by Nov-06), and QQQ is nearly stopped out. Rejected: (1) a fresh QQQ spread at lower prices — that is averaging down into a position the rules say to cut at -50%; (2) a bull put credit spread on SPY — with VIX in the 19th percentile we are paid little for the risk. The stop, not hope, decides QQQ's fate.
**What I checked:** `regime` (no stress, no errors), `mark` (no triggers, no errors), `scan` of all 30 symbols (SPY iv30 12.2%, expected move ±$27.09; QQQ 18.3%, ±$38.98; INTC 63.7% and AMD 55.6% richest but single-stock), `record-iv`.
**Greeks for what we hold (from `price-spread`):** SPY spread: delta +43.56 share-equivalents, gamma 0.31, theta -$9.70/day, vega +$25.36 per IV point; PoP 39.3%, breakeven $784.74. QQQ spread: delta +25.43, gamma 0.65, theta -$15.99/day, vega +$41.39; PoP 24.3%, breakeven $765.87. Together theta is about -$25.69/day: if nothing else changes, time decay costs the pair roughly $26 a day.
**Concept spotlight:**
- *Skew:* options on the same stock and expiry do not all trade at the same implied volatility. Puts far below the price usually cost more IV than at-the-money options, because investors pay up for crash protection. Example from today's scan: SPY Nov-13 700 put has IV 22.96%, while the 780 call near the money has IV 12.18%. That gap is skew. It means a credit spread that sells a downside put collects richer premium than the at-the-money IV suggests, and a bought put costs extra.
**What would prove this wrong:** A sharp rebound in QQQ that makes us wish we had added; or QQQ falling to its stop (spread value near 5.42), which would lock in a loss near -$550 including fees. Either way the 21-DTE decision is on 2026-10-16.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-10-13 regime
python3 scripts/options_data.py --asof 2026-10-13 mark
python3 scripts/options_data.py --asof 2026-10-13 scan
python3 scripts/options_data.py --asof 2026-10-13 price-spread --symbol SPY --legs "BUY 1 C 773 2026-11-06;SELL 1 C 800 2026-11-06" --qty 1
python3 scripts/options_data.py --asof 2026-10-13 price-spread --symbol QQQ --legs "BUY 1 C 760 2026-11-06;SELL 1 C 790 2026-11-06" --qty 1
```

### 2026-10-12 — PASS (Cycle #8)
**Decision:** Open nothing new; hold both bull call spreads (no trigger fired).
**Market context:** SPY rose to $778.87 and QQQ fell to $747.63, so the two indexes diverged again. The VIX is 15.14 (13th percentile of the past year, contango, no stress): options are still cheap. SPY spread is +$292.00 (+30.1%); QQQ spread is -$335.75 (-31.0%). The QQQ stop is -50% of the debit (spread value about 5.42 vs 7.475 now); both are at 25 DTE, so the 21-DTE exit is only 4 days away.
**Why pass:** Both holdings are one bet (US large caps up by Nov-06), and capital at risk is already 4.1% NAV. Rejected: (1) a new debit spread on a third index (IWM/DIA) — the same bet again, with QQQ already losing; (2) a credit spread on a rich-IV single stock (INTC iv30 61.1%, AMD 53.1%) — single-stock short premium with no clear thesis, and the IV is high for a reason. The rules allowed a trade; judgment said wait.
**What I checked:** `regime` (no stress, no errors), `mark` (no triggers, no errors), `scan` of all 30 symbols (SPY iv30 12.0%, expected move ±$26.81; QQQ 17.9%, ±$38.38; IV history 6 days so the VIX percentile is the proxy), `record-iv`.
**Greeks for what we hold (from `price-spread`):** SPY spread: delta +42.81 share-equivalents, gamma 0.14, theta -$7.38/day, vega +$18.02 per IV point; PoP 41.8%, breakeven $785.67. QQQ spread: delta +28.59, gamma 0.55, theta -$14.56/day, vega +$38.38; PoP 28.6%, breakeven $767.47. Together theta is about -$21.94/day: if nothing else changes, time decay costs the pair roughly $22 a day.
**Concept spotlight:**
- *Gamma & why 21 DTE:* delta says how much an option gains per $1 move in the stock; **gamma** says how fast delta itself changes. Our QQQ spread has gamma 0.55: for each $1 QQQ moves, the position's delta shifts by about 0.55 share-equivalents, so a $10 rally would lift delta from ~29 to ~34 and make the position behave more like owning shares. Gamma grows as expiration nears, so a few days can swing the position hard in either direction. That is why the profile closes or rolls anything at 21 DTE: after that, outcomes get jumpier and less predictable for the same dollars at risk.
**What would prove this wrong:** A sharp rally that makes us wish we had added, or QQQ sliding to its stop (spread value near 5.42). Also the 21-DTE exit arrives soon, so we must decide then whether to close or roll.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-10-12 regime
python3 scripts/options_data.py --asof 2026-10-12 mark
python3 scripts/options_data.py --asof 2026-10-12 scan
python3 scripts/options_data.py --asof 2026-10-12 price-spread --symbol SPY --legs "BUY 1 C 773 2026-11-06;SELL 1 C 800 2026-11-06" --qty 1
python3 scripts/options_data.py --asof 2026-10-12 price-spread --symbol QQQ --legs "BUY 1 C 760 2026-11-06;SELL 1 C 790 2026-11-06" --qty 1
```

### 2026-10-09 — PASS (Cycle #7)
**Decision:** Open nothing new; hold both bull call spreads (no trigger fired).
**Market context:** The VIX is 14.88, only the 8th percentile of the past year (contango, no stress): options are about as cheap as they have been all year. SPY is $777.41 and our SPY spread is +$242.00 (+24.9%). QQQ is $750.17 and our QQQ spread is -$215.25 (-19.9%): the two indexes split today, even though we treated them as one bet. The QQQ stop is -50% of the debit (spread value about 5.42 vs 8.68 now); 28 DTE, so the 21-DTE rule is a week away.
**Why pass:** Cheap options favor buying, which we already did. A third bullish spread would be more of the same bet, and doubling down on the losing QQQ leg is not a plan. Rejected: (1) a bull put credit spread on SPY — at this volatility the market pays very little for the risk (see spotlight); (2) a single-stock iron condor on a rich-IV name (AMD iv30 53.9%, INTC 63.6%) — would be short premium on a single stock with no earnings check or clear thesis, and rich IV there usually exists for a reason. Capital at risk is 4.1% of NAV vs 25% cap and 2 of 5 weekly slots are used, so rules allowed a trade; judgment said wait.
**What I checked:** `regime` (no stress, no errors), `mark` (no triggers, no errors), `scan` of all 30 symbols (SPY iv30 11.97%, ±$26.68 expected move; QQQ 17.75%, ±$38.17; IWM 18.18%, ±$14.52; DIA 12.93%, ±$19.06 — nothing uncorrelated with a clear thesis; IV history 5 days so VIX percentile is the proxy), `record-iv`.
**Greeks for what we hold (from `price-spread`):** SPY spread: delta +40.7 share-equivalents, theta -$7.41/day, vega +$21.39 per IV point; PoP 41.4%, breakeven $785.12. QQQ spread: delta +29.18, theta -$12.53/day, vega +$35.19; PoP 31.0%, breakeven $768.71. Together theta is about -$19.94/day: if nothing else changes, time decay costs the pair roughly $20 a day.
**Concept spotlight:**
- *Credit vs debit:* a **debit** trade costs money up front (we pay, like both of our spreads); the most you can lose is what you paid, and time decay works against you. A **credit** trade pays you up front (you sell); the most you can lose is the spread width minus the credit, and time decay works for you, but you need the price to stay away from your short strike. Example: our SPY spread cost $9.70 per share to open; its mirror, a credit spread, would pay you instead and win when the stock stays put.
- *Volatility risk premium:* on average, implied volatility (what options charge) runs higher than the volatility that actually happens, so option sellers get paid a small edge for taking on risk. The edge is fattest when IV is high and thinnest when IV is low. With the VIX in its 8th percentile, selling premium is a poor deal today, which is why we pass on credit trades and have been buying instead.
**What would prove this wrong:** A rebound that makes us wish we had added, or QQQ sliding to its stop (spread value near 5.42).
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-10-09 regime
python3 scripts/options_data.py --asof 2026-10-09 mark
python3 scripts/options_data.py --asof 2026-10-09 scan
python3 scripts/options_data.py --asof 2026-10-09 price-spread --symbol SPY --legs "BUY 1 C 773 2026-11-06;SELL 1 C 800 2026-11-06" --qty 1
python3 scripts/options_data.py --asof 2026-10-09 price-spread --symbol QQQ --legs "BUY 1 C 760 2026-11-06;SELL 1 C 790 2026-11-06" --qty 1
```

### 2026-10-08 — PASS (Cycle #6)
**Decision:** Open nothing new; hold both bull call spreads (no trigger fired).
**Market context:** Stocks slipped again: SPY $774.46 (was $776.17), QQQ $753.36 (was $756.68). The VIX is 15.48 (19th percentile of the past year, contango, no stress), so options are still cheap. SPY spread +$151.00 (+15.6%), QQQ spread now -$56.25 (-5.2%). Stop is -50% of the debit, profit target +100%, 21-DTE rule is 8 days away from mattering (29 DTE).
**Why pass:** Both holdings are one bet (US large caps up by Nov-06). A dip does not make a third copy a different bet. Rejected: (1) averaging down with another QQQ spread — adds to the position that is losing and raises correlated risk; (2) a bull put credit spread — at VIX 15 we would be paid little for the risk. Capacity was not the problem (capital at risk 4.1% NAV vs 25% cap; 2 of 5 weekly slots used).
**What I checked:** `regime`, `mark` (no triggers, no errors), `scan` of all 30 symbols (SPY iv30 12.55%, ±$27.86 expected move; QQQ 18.3%, ±$39.56; AMD 54.4%, INTC 65.6% are the richest but single-stock and would need earnings checks and short premium — no clear thesis).
**Greeks for what we hold (from `price-spread`):** SPY spread: delta +38.4 share-equivalents, theta -$7.92/day, vega +$26.29 per IV point. QQQ spread: delta +29.4, theta -$10.69/day, vega +$28.62. Together theta is about -$18.61/day.
**Concept spotlight:**
- *IV rank:* where today's implied volatility sits between its lowest and highest level over the past year (0 = cheapest, 100 = most expensive). If SPY's IV ranged 10%-30% and is 12.55%, rank is about 13: cheap, favoring buying options. We only have 4 days of our own IV history (need 20), so we use the VIX percentile (19) as a stand-in.
- *Probability of profit (PoP):* the model's estimate of the chance a position finishes with a gain at expiration. Our SPY spread has PoP 38.8% (breakeven $784.26): it wins less than half the time but pays about 1.8 to 1 when it does (max profit $1,730 vs max loss $970). A low PoP is not bad on its own; compare it with the payout.
**What would prove this wrong:** A rebound that makes us wish we had added, or a slide to the stop (QQQ spread value near $5.42).
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-10-08 regime
python3 scripts/options_data.py --asof 2026-10-08 mark
python3 scripts/options_data.py --asof 2026-10-08 scan
python3 scripts/options_data.py --asof 2026-10-08 price-spread --symbol SPY --legs "BUY 1 C 773 2026-11-06;SELL 1 C 800 2026-11-06" --qty 1
python3 scripts/options_data.py --asof 2026-10-08 price-spread --symbol QQQ --legs "BUY 1 C 760 2026-11-06;SELL 1 C 790 2026-11-06" --qty 1
```

### 2026-10-07 — PASS (Cycle #5)
**Decision:** Open nothing new; hold both bull call spreads (no trigger fired).
**Market context:** The market dipped: SPY fell from $781.19 to $776.17 and QQQ from $762.16 to $756.68. The VIX is 15.35 (15.9th percentile of the past year, contango, no stress), so options are still cheap. Our spreads gave back some gains: SPY spread +$227.50 (+23.5%, was +42.4%), QQQ spread +$59.75 (+5.5%, was +20.8%). Profit target is +100%, stop is −50% of the debit, 21-DTE rule not near (30 DTE).
**Why pass:** Both holdings are the same bet (US large-cap stocks up by Nov-06). Adding a third would stack correlated risk; a dip does not change that. Rejected: (1) a third index bull call spread — more of the same exposure; (2) a bull put credit spread — premium is thin at VIX 15, so we would be paid little for the risk. Capital at risk is 4.1% of NAV, under the 25% cap, and 2 of 5 weekly slots are used, so the rules allowed a trade; judgment said wait.
**What I checked:** `regime` (no stress), `mark` (no triggers, no errors), `scan` of all 30 symbols (SPY iv30 12.5%, expected 30-day move ±$27.92; QQQ 18.5%, ±$40.03; IWM 19.1%, ±$15.16; XLE 25.4%, ±$4.60 — no uncorrelated setup with a clear thesis; IV history only 3 days so VIX percentile is the proxy).
**Greeks for what we hold (from `price-spread` at current quotes):** SPY spread: delta +37.6 share-equivalents, theta −$6.68/day, vega +$20.18 per IV point. QQQ spread: delta +29.2, theta −$9.10/day, vega +$22.67. Together theta is about −$15.78/day: if nothing else changes, time decay costs the pair roughly $16 a day.
**Concept spotlight:**
- *Vega:* how much a position's value changes when implied volatility moves one point. Our SPY spread has vega +$20.18, so if SPY's IV rose from 12.5% to 13.5%, the spread would gain about $20 (all else equal); if IV fell a point, it would lose about $20. We own options (we paid a debit), so we are "long vega": cheap options at VIX 15 are the reason we bought, and a rise in volatility would help us.
**What would prove this wrong:** A rebound that makes us wish we had added, or a deeper slide that tests the −50% stop (SPY: spread value at about $4.85, QQQ about $5.42). Either way each spread's thesis is in its OPEN entry.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-10-07 regime
python3 scripts/options_data.py --asof 2026-10-07 mark
python3 scripts/options_data.py --asof 2026-10-07 scan
python3 scripts/options_data.py --asof 2026-10-07 price-spread --symbol SPY --legs "BUY 1 C 773 2026-11-06;SELL 1 C 800 2026-11-06" --qty 1
python3 scripts/options_data.py --asof 2026-10-07 price-spread --symbol QQQ --legs "BUY 1 C 760 2026-11-06;SELL 1 C 790 2026-11-06" --qty 1
```

### 2026-10-06 — PASS (Cycle #4)
**Decision:** Open nothing new today; hold both bull call spreads.
**Market context:** The VIX (the market's "fear gauge") is 15.23, only in the 13.9th percentile of the past year — options are cheap. SPY is $781.19 and QQQ $762.16; both rallied since we bought (SPY spread +$411.50, +42.4%; QQQ spread +$225.25, +20.8%). No management trigger fired (profit target is +100%, stop is −50% of the debit, 21 DTE).
**Why pass:** Cheap options say "buy premium", which we already did twice — but both trades are the same bet (US large-cap stocks go up, same Nov-06 expiry). A third would pile on correlated risk after a sharp rally. Rejected: (1) a third index bull spread — more of the same exposure; (2) selling a bull put credit spread — premium is thin when volatility is this low, so we'd be paid little for the risk. Capital at risk is 4.1% of NAV, well under the 25% cap, so the rule allowed a trade; judgment said wait. Skipping a day is a valid decision.
**What I checked:** `regime` (no stress), `mark` (no triggers), `scan` of all 30 symbols (e.g. SPY iv30 12.5%, expected 30-day move ±$28.02; QQQ 18.6%, ±$40.6; TLT 14.8%, ±$3.28 — no clear uncorrelated setup with a stated thesis), and capacity (1 new position this week of 5).
**Concept spotlight:**
- *Implied volatility (IV):* the annualized size of price swings the option prices are "implying". SPY's 30-day IV is 12.5%, meaning the market expects SPY to wobble roughly 12.5% a year. High IV = expensive options (good to sell); low IV = cheap (good to buy). It is derived from option prices, not from a forecast anyone made.
- *Expected move:* IV turned into dollars over a period. For SPY: $781.19 × 12.5% × √(30/365) ≈ $28, so the market is pricing roughly a ±$28 range by early November (about a one-standard-deviation range, ~68% likely). Our SPY spread breakeven is $782.70, so the stock needs to hold near here for us to stay in profit.
**What would prove this wrong:** A strong continued rally where we would have wished we had added; or a sharp reversal where passing saved us. Either way the thesis for each held spread stays the same — see their OPEN entries.
**Reproduce:**
```
python3 scripts/options_data.py --asof 2026-10-06 regime
python3 scripts/options_data.py --asof 2026-10-06 mark
python3 scripts/options_data.py --asof 2026-10-06 scan
```

### 2026-10-05 — OPEN QQQ bull call debit spread (Cycle #3)
**Decision:** Buy 1 QQQ Nov-06 760/790 call debit spread for a $10.83/share debit ($1,083).
**Market context:** The VIX is 15.57, still low (18.3rd percentile) with VIX3M at 18.06 — calm, no stress. Cheap options favor buying. QQQ is $753.80 and the market's expected 30-day move is about ±$40.51. Our SPY spread is already up $121.50 (+12.5%).
**Why this strategy:** Another capped-cost bullish bet. Rejected: (1) a bull put credit spread — selling premium pays little when volatility is low; (2) a second SPY spread — we would then hold two positions on one underlying; QQQ spreads the bet slightly, though it is highly correlated with SPY, so this is really more of the same view.
**The trade:**
| Action | Contracts | Type | Strike | Expiry | Fill |
|---|---|---|---|---|---|
| BUY | 1 | Call | 760 | 2026-11-06 | 15.145 |
| SELL | 1 | Call | 790 | 2026-11-06 | 4.3125 |

Max profit $1,916.75 · Max loss $1,083.25 · Breakeven 770.83 · Probability of profit 34.9% · fees_round_trip $2.60 (32 DTE).
```
      1917                     |        **********************
                               |                              
                               |       *                      
                               |      *                       
                               |     *                        
                               |    *                         
           ---------------------------------------------------
                               |   *                          
                               |  *                           
                               | *                            
     -1083 **********************                             
           678.42                                       869.00
```
**Greeks in dollars:** Delta +27.25 share-equivalents; theta −$8.89/day; vega +$24.10 per IV point.
**Concept spotlight:**
- *Delta:* how much an option's price moves when the stock moves $1. Our long 760 call has delta 0.48, the short 790 call 0.21; net 0.27 per share × 100 = +27 share-equivalents, so QQQ up $1 ≈ +$27 for the position (a small gain, not guaranteed).
- *Theta:* time decay. Net theta −$8.89/day means that if nothing else changes, the position loses about $9 a day as expiry nears, because we own more option time value than we sold. Debit spreads are a race: the stock must move up faster than time decay eats the premium.
**What would prove this wrong:** QQQ flat or falling — it needs to finish above 770.83 (+2.3%). Exit rule: loss reaches 50% of the debit, profit hits 100%, or 21 DTE.
**Reproduce:** `python3 scripts/options_data.py --asof 2026-10-05 price-spread --symbol QQQ --legs "BUY 1 C 760 2026-11-06; SELL 1 C 790 2026-11-06" --qty 1` (re-prices against the quotes available when re-run)

### 2026-10-02 — OPEN SPY bull call debit spread (Cycle #2)
**Decision:** Buy 1 SPY Nov-06 773/800 call debit spread for a $9.70/share debit ($970).
**Market context:** The VIX ("fear gauge") is 15.65, low for the past year (18.7th percentile), and VIX3M (18.24) is above it — a calm market with no stress. When option prices are cheap, buying is more attractive than selling. SPY is $768.99; the market's expected 30-day move is about ±$28.
**Why this strategy:** A debit spread is a bet SPY rises, with a capped cost. Rejected: (1) a plain long call — costs about $12 per share and loses more if nothing happens; (2) a bull put credit spread — selling premium pays little when volatility is this low.
**The trade:**
| Action | Contracts | Type | Strike | Expiry | Fill |
|---|---|---|---|---|---|
| BUY | 1 | Call | 773 | 2026-11-06 | 12.09 |
| SELL | 1 | Call | 800 | 2026-11-06 | 2.39 |

Max profit $1,730 · Max loss $970 · Breakeven 782.70 · Probability of profit 35.5% · fees_round_trip $2.60 (35 DTE).
```
      1730                     |        **********************
                               |       *
                               |      *
                               |
                               |     *
                               |    *
           ---------------------------------------------------
                               |   *
                               |  *
                               | *
      -970 **********************
           692.09                                       880.00
```
**Greeks in dollars:** Delta +33 share-equivalents: SPY up $1 ≈ +$33. Theta −$8.00/day: if nothing else changes, the position loses about $8 a day to time decay. Vega +$33.37 per IV point: if implied volatility rises 1 point, the position gains about $33.
**Concept spotlight:**
- *Premium & breakeven:* the premium is the price of an option. We pay $12.09 and receive $2.39, a net $9.70 debit. SPY must finish above 773 + 9.70 = 782.70 to profit.
- *Vertical (debit) spread:* buy one option and sell another of the same type and expiry at a different strike. The sold call (800) pays part of the cost but caps the gain at (800−773)−9.70 = $17.30/share.
**What would prove this wrong:** SPY flat or falling by Nov 6 (it needs ~+1.8% to break even). Exit rule: loss reaches 50% of the debit, profit hits 100%, or 21 DTE.
**Reproduce:** `python3 scripts/options_data.py --asof 2026-10-02 price-spread --symbol SPY --legs "BUY 1 C 773 2026-11-06; SELL 1 C 800 2026-11-06" --qty 1` (re-prices against the quotes available when re-run)

Newest first. Format:

    ### YYYY-MM-DD — <OPEN|ADJUST|ROLL|CLOSE|ASSIGNED|PASS> <symbol> <strategy> (Cycle #N)
    **Decision:** …
    **Market context:** …
    **Why this strategy:** …
    **The trade:** legs table, max profit, max loss, breakeven(s), probability of profit, payoff diagram
    **Greeks in dollars:** …
    **Concept spotlight:** …
    **What would prove this wrong:** …
    **Reproduce:** `python3 scripts/options_data.py --asof YYYY-MM-DD …` (re-prices against the quotes available when re-run)
    (Only OPEN headings count toward the 5-new-positions-per-week limit; a ROLL is not a new position.)
    (CLOSE entries add) **Outcome:** · **What drove the P&L:** · **Lesson:** · **Your reflection:** (blank)
