# Pre-Market Brief: Wed Dec 9, 2026 (FOMC DAY: decision 2:00 PM, Powell 2:30; CPI Thu 8:30)
_As of ~7:46 AM ET. Source is CNBC 1-min bars and quotes (Yahoo not used; it returned 429 errors earlier this week). CNBC's futures quotes are stamped about 10 minutes behind the 1-min bars, so the futures figures here come from the bars. EMAs and pivots are computed from CNBC bars that include extended hours. Pre-market highs and lows can still change before 9:30._

**⚠️ Quant Data is still blocked (7th pre-market brief in a row).** At 7:41 AM, v3.quantdata.us/page/built-in/exposure redirected to **/pricing?planType=OPTIONS** (Options $74.99/mo). The header and My Pages menus still render, so the session looks signed in, but the **Options subscription has lapsed**. Monday's billing check showed Options + Futures expired Nov 12. **Please renew or sign in again under Settings → Billing in the box browser.** Nothing was entered, clicked or changed, and the contract-flow Session Date is still May 29.

**Setup:** it's a risk-off drift into Fed day after Tuesday's split tape (SPY +0.45%, QQQ +0.86%, IWM -0.35%).
- **Futures:** NQ -0.54%, ES -0.31%, RTY -0.23% vs settle. All three made O/N lows at 00:20 and have been climbing since. There was a sharp pop from 07:30 to 07:46 (NQ about +115 points).
- **ETFs:**
  - SPY is in the lower half of Tuesday's range, above the PDL.
  - QQQ traded **below its PDL (643.97) pre-market** at 642.38 and has recovered back above it.
  - IWM is just above its PDL zone.
  - The SPY and QQQ 2-min stacks **just flipped back to bullish order** (they were bearish 30 min ago). IWM's is bunched.
- **Vol:** VIX 22.26 (+2%) is still above VX front month (21.17), so the curve is backwardated.
- **Rates:** yields are lower (10y 4.979%, -2.9bp; 2y 4.78%, -4.4bp).
- **Themes:** AI credit stress (Nscale drops its $1.65B Anyscale deal; NVDA talks to backstop Nscale are delayed). MSFT is -2.7%, giving back Tuesday's +4%.
- **Earnings:** AVGO and ADBE report after the close.

## Positioning (GEX / flow)
- **Not available:** Quant Data is behind the pricing redirect. There's no net GEX regime, flip, call/put walls, heatmap nodes, or 9k+ contract prints for Tue Dec 8 or this pre-market.

- **History lens (can't be confirmed without GEX):** the closest price analog in gex_before_moves.md is still **Jun 10 SPY** (spot 727.89, net GEX -15.46B, a negative-gamma pocket at 720–730). SPY at ~722 is inside that zone.

## Combined levels map (Team2Trading layer)
- The previous day is **Tue Dec 8 RTH**. The pre-market range runs 4:00 to 7:46 AM.
- Untested 15-min zones come from an algorithmic swing screen of RTH 15-min bars (2 bars each side, Nov 20–Dec 8), not hand-drawn levels.
- ES/NQ/RTY equivalents are **approximate**, using 07:46 ratios: ES/SPY 10.0265, NQ/QQQ 41.1228, RTY/IWM 10.0519.

### SPY (~721.99, -0.33%), lower half of Tuesday's range, above the PDL
| Level | Price | ES ≈ |
|---|---|---|
| Untested 15m high | 732.79 | ~7,347 |
| Untested 15m highs (cluster) | **729.27 / 730.03** | ~7,312 / ~7,320 |
| **PDH** (09:54) = untested 15m high | **725.82** | ~7,277 (ES RTH H 7,277.50) |
| **PMH** (07:39) | **722.49** | ~7,244 (ES H since 4 AM 7,243.25) |
| 2-min 200 EMA | 720.69 | ~7,226 |
| **PML** (04:27) | **719.66** | ~7,216 (ES L since 4 AM 7,213.75) |
| **PDL** (11:06) = untested 15m low | **719.36** | ~7,213 (ES RTH L 7,212.75; O/N L 7,212.00) |
| Untested 15m low (Mon PDL) | **718.92** | ~7,208 |
| Untested 15m low | 713.59 | ~7,155 |
- **2-min stack:** 721.27 / 720.73 / 720.69. **Bullish** order, but the 48 and 200 are bunched (0.04 apart). It just flipped: 30 min earlier it was 720.31 / 720.45 / 720.65, which was bearish.
- **No-trade zone:** the 719.66–722.49 pre-market range.
- **Game plan:** a 15m close above 722.5 (PMH) with a retest, and calls toward 725.8 (PDH). Lose 719.4–719.7 (PDL/PML) on a 15m close, and puts toward 718.9, then 713.6.

### QQQ (~646.09, -0.56%), back above the PDL after trading below it pre-market
| Level | Price | NQ ≈ |
|---|---|---|
| Untested 15m highs | 660.66 / 658.12 / **655.77** | ~27,169 / ~27,064 / ~26,967 |
| **PDH** (09:50) = untested 15m high | **652.18** | ~26,820 (NQ RTH H 26,821.50) |
| Pivot (Mon PDH plus Tue reclaim zone) | 648.2–648.7 | ~26,657–26,675 (NQ O/N H 26,692.75 at the 18:00 open) |
| **PMH** (07:39) | **647.12** | ~26,611 (NQ H since 4 AM 26,609.75) |
| **PDL** (11:04) | **643.97** | ~26,482 (NQ RTH L 26,482.00) |
| 2-min 200 EMA | 643.79 | ~26,474 |
| **PML** (04:27) | **642.38** | ~26,417 (NQ L since 4 AM 26,409.25) |
| Untested 15m double bottom (Mon) | **641.28–641.38** | ~26,371–26,375 (NQ O/N L 26,385.75) |
| Untested 15m low | 636.72 | ~26,184 |
- **2-min stack:** 644.94 / 643.97 / 643.79. **Bullish** and widening. It flipped from bearish (643.21 / 643.43 / 643.68) in the last 30 min.
- **No-trade zone:** the 642.38–647.12 pre-market range. The PDL is inside it.
- **Game plan:** a 15m close above 647.1 (PMH) with a retest, and calls toward 648.2–648.7, then 652.2 (PDH). Lose 644.0 (PDL plus the 2-min 200) and then 642.4 (PML), and puts toward 641.3 (the untested double bottom).

### IWM (~269.91, -0.21%), sitting on the 2-min 200 just above the PDL zone
| Level | Price | RTY ≈ |
|---|---|---|
| Untested 15m highs | 276.59 / 276.86 / 277.92 | ~2,780 / ~2,783 / ~2,794 |
| Untested 15m highs | 273.07 / **272.46** | ~2,745 / ~2,739 |
| **PDH** (09:30) = untested 15m high | **272.08** | ~2,735 (RTY RTH H 2,735.1) |
| Mon PDL / old floor, now resistance (per Tue close) | 270.68–270.89 | ~2,721–2,723 |
| Tue close | 270.46 | ~2,719 |
| **PMH** (07:43) | **270.10** | ~2,715 (RTY H since 4 AM 2,715.2) |
| 2-min 200 EMA | 269.89 | ~2,713 |
| **PML** (05:39) | **269.40** | ~2,708 (RTY L since 4 AM 2,707.5) |
| Untested 15m low | 269.09 | ~2,705 |
| **PDL** (11:06) = untested 15m low | **268.94** | ~2,703 (RTY RTH L 2,703.8) |
| Untested 15m low | 267.87 | ~2,693 |
- **2-min stack:** 269.84 / 269.71 / 269.89. The 13 and 48 are just under the 200, all within 0.18, so it's **bunched** (chop, leaning bearish).
- **No-trade zone:** the 269.40–270.10 pre-market range. It's narrow at 0.7.
- **Game plan:** a 15m close above 270.1 (PMH) and through 270.5–270.9 (the Tue close and the old PDL), and calls toward 272.1–272.5 (PDH plus the untested high). Lose 269.4 (PML) and then 268.9–269.1 (PDL plus the untested lows), and puts toward 267.9.

**Confluence (price only, GEX pending):**
- **SPY PDL 719.36 = PML 719.66 = untested 718.92** (all within 0.1%). That's ES 7,208–7,216, which matches the ES RTH low of 7,212.75 and O/N low of 7,212.00. ES has now held this level twice, so it's **today's key SPY floor**.
- **QQQ PDL 643.97 = 2-min 200 EMA 643.79** (0.03%), about NQ 26,475–26,482. It already broke once pre-market (to 642.38) and was reclaimed.
- **QQQ PMH 647.12 sits under the 648.2–648.7 pivot** (0.17%), about NQ 26,610–26,675. This is the supply band QQQ needs to clear.
- **IWM PDL 268.94 = untested 269.09** (0.06%), with the **PML 269.40** 0.17% above. That makes 268.9–269.4 the floor.
- **SPY 729.27 / 730.03** (0.1%) is still the untested upside magnet, ES ~7,312–7,320.

**His bias framing:**
- Trade a break-and-retest vs a rejection at the PDH/PDL. The SPY PDH/PMH shelf at 725.3–725.8 has rejected twice (Mon and Tue).
- An open below the PDL makes the PDL resistance. Watch QQQ 643.97 if it opens under it.
- The pre-market range is a no-trade zone.
- Wait for a 15-minute close beyond a level, and take nothing before 9:45 ET. On FOMC day the 2:00 PM decision can override morning levels.
- **@Team2Trading has no posts or levels yet today** (checked 7:49). Tuesday 13:09 he posted that put contracts "get dirt cheap" on a 13 EMA retest after a support break. Tuesday evening he recapped December's first-week trades.

## Futures / overnight (CNBC 1m bars to 07:46 ET)
| | Last | vs settle | O/N H / L (since Tue 6 PM) | Tue RTH H / L |
|---|---|---|---|---|
| ES | 7,239.00 | -22.50 (-0.31%) | 7,253.50 (18:00 open) / 7,212.00 (00:20) | 7,277.50 / 7,212.75 |
| NQ | 26,569.00 | -144.00 (-0.54%) | 26,692.75 (18:00 open) / 26,385.75 (00:20) | 26,821.50 / 26,482.00 |
| RTY | 2,713.10 | -6.20 (-0.23%) | 2,717.80 (18:00 open) / 2,706.20 (00:20) | 2,735.10 / 2,703.80 |
- The O/N highs are the 18:00 opening prints, and price faded into the 00:20 lows.
  - **ES held its Tue RTH low** (7,212.00 vs 7,212.75).
  - **NQ broke under its RTH low by about 96 points** and then recovered back above it.
  - Since 04:00 the ranges are ES 7,213.75–7,243.25 and NQ 26,409.25–26,609.75.
- After 07:30 there was a fast push: ES 7,220→7,239 and NQ 26,452→26,569. The ETFs set their PMHs at 07:39–07:43. No single headline matches it. NVDA flipped from about -1.5% (06:54, per X) to +1.05%.
- Settles: ES 7,261.50, NQ 26,713.00, RTY 2,719.30 (CNBC prev).

## Macro calendar (ET)
| Time | Event | Consensus | Prior |
|---|---|---|---|
| 07:00 | MBA mortgage applications / 30-yr rate | — | -3.6% / 7.28% → **-0.8% / 7.35%** |
| 09:45 | **Bank of Canada decision** (10:30 presser) | 2.75% (hike) | 2.50% |
| 10:00 | Existing home sales | 3.65M | 3.75M |
| 10:00 | Wholesale inventories m/m (final) | 0.8% (FF) | 0.9% |
| 10:30 | EIA crude inventories | +1.5M | +3.3M (API Tue: +2.23M) |
| 11:30 | Atlanta Fed GDPNow | — | 1.6% (cut from 3.1% Tue) |
| **14:00** | **FOMC decision, statement and SEP/dots** | **4.25% (25bp hike)** | 4.00% |
| **14:30** | **Powell press conference** | | |
- **Fed:**
  - No Fed speakers before the decision (blackout).
  - Prior SEP fed funds medians (Nasdaq calendar): current-year 4.1%, next year 4.1%, then 3.9%, 3.6%, longer run 3.2%.
  - About 95% odds of a hike per an X post citing fed funds futures (@ziggjb, 04:19). Tuesday's close brief had prediction markets at ~98%. CME FedWatch wasn't checked.
  - LiveSquawk (06:03): Waller's openness to 50bp showed up in the FOMC minutes, "but that camp is a minority." That's commentary, not a Fed statement.
  - Overnight (FJ via CNBC, ~21:58 ET Tue): Trump aide Natalie Harp emailed Fed board members demanding rate cuts.
- **Thu Dec 10:**
  - 03:30: SNB (hold at 0.00% expected).
  - **08:30 CPI:** headline -0.1% m/m (prior 0.4%) and 3.7% y/y (prior 3.7%); core 0.2% m/m (prior 0.3%) and **2.9% y/y (prior 2.6%)**.
  - 08:30: jobless claims 192K (prior 181K).
  - 13:01: 30-yr bond auction. 14:00: federal budget (-264.7B).
- **Shutdown deadline Sat Dec 12:** the Senate unveiled stopgap funding text overnight.
- _Note: the Nasdaq economic calendar's date parameter is shifted by a day this week. Times and forecasts are cross-checked against ForexFactory._

## Earnings
- **Tuesday after the close** (extended quotes ~07:46; beat and guide details from X posts and Tuesday's close and after-hours briefs, not company releases):
  - **SNPS +4.1% (436.88):** adj. EPS $4.42 vs ~$4.12, revenue $2.61B, Q1 revenue guide $2.83–2.88B vs ~$2.64B. It was +6.9% after hours, so some of the gain has faded.
  - **AVAV +14.6% (119.89):** adj. EPS $0.89 vs ~$0.42–0.46, record revenue $549.5M (+16%), FY27 EPS guide raised to $3.50–3.82, record $2.0B funded backlog.
  - **LULU -7.4% (89.04):** EPS beat, but comps were weak, Q4 revenue guide $3.03–3.13B is below estimates, and it's exiting footwear.
  - **CASY -0.5%** (717.00, stale 07:08 quote; EPS $5.95 beat). **BRZE** revenue $236.7M (+24% y/y). There's no fresh pre-market quote for BRZE.
  - Others: NAVN +12.5%, GME -5.2% (Q3 revenue miss), WOOF -17.7% (guide cut).
- **Before the open today:**
  - **CHWY +10.6%** (22.74). Results weren't seen in the fetched sources.
  - CPB +1.1%.
  - Also on the list: PLAB, CGNT, JILL, PPIH.
- **After the close today:**
  - **AVGO** (EPS est. $3.45; pre-market -0.9% at 309.26).
  - **ADBE** (EPS est. $5.11; -0.8%).
  - Also: MTN, JACK, OXM, DAKT, MEI.
- **Thursday:** CIEN and BIRK before the open. **COST** after the close, with RH and PL.
- **Mega-cap pre-market (07:46):**
  - Down: **MSFT -2.7% (463.90)**, TSLA -1.5%, PLTR -1.1%, AVGO -0.9%, ORCL -0.8%, MRVL -0.9%, AMD -0.6%, AAPL -0.4%, AMZN -0.4%, GOOGL -0.3%, MU -0.4% (RBC cut its target to $1,000 from $1,500).
  - Up: **NVDA +1.05% (131.23)**. TSM +0.7% and COIN +2.9% (both ~07:41). MSTR +4.5%.
  - **META** and **NFLX** quotes didn't return in this pull.

## Headlines (Financial Juice overnight + this morning, X squawk)
- **AI credit and China chips:**
  - **Nscale axes its $1.65B Anyscale deal** in a deepening cash crunch (FirstSquawk/LiveSquawk 04:25).
  - **NVIDIA talks to backstop the Nscale data center are delayed** (FJ 04:23).
  - **US examining AWS and Microsoft's role in enabling Chinese access to advanced AI chips and models** (Culpium via LiveSquawk, 07:40). This came during MSFT's pre-market slide.
  - The CIA is sharing top-secret intelligence with US AI companies (WaPo via zerohedge, 07:37).
  - The White House is hosting a cyber/AI roundtable today with Dimon and Solomon (Politico). The administration is hiring AI cybersecurity engineers (Axios).
  - Google: an on-prem quantum computing deal with MIT (06:35) and a hydropower deal with TEPCO/Sumitomo for its Japan data centers (04:07).
- **Rates:** Treasuries extended gains, with the 10y down 5bp to 4.97% (FirstSquawk 04:32). MBA 30-yr mortgage rate is 7.35%.
- **Geopolitics:**
  - A projectile strike on a Riyadh tower injured 13 (~20:31 ET Tue). The Saudi-led coalition intercepted Houthi drones aimed at Riyadh and a cruise missile (~22:01–22:03 ET).
  - Iran's FM says Iraqi allies won't permit a US sanctions blockade on Iran. FJ's Europe note flags "renewed Iran sanctions."
  - Russia's Gerasimov says forces are near the Zaporizhzhia outskirts and have plans to storm it, and Putin says full control of Donetsk is a priority. Russia struck Zaporizhstal, and Ukraine hit a Rosneft depot in Krasnodar.
  - Japan formally protested US funding demands for SMR and critical-minerals projects (FT). Kihara is watching FX "with heightened urgency."
- **Global central banks and data:**
  - ECB's Nagel says the ECB "potentially has to act again in December," and a Reuters poll has all 73 economists expecting an ECB hike to 2.75% in December. Lagarde says the ECB is "well positioned."
  - RBNZ officials: "not starting an aggressive rate hike cycle." BoJ's Ueda: raising rates helps stably achieve 2%.
  - China Nov CPI +0.6% y/y (in line) and -0.2% m/m; PPI 5.3% vs 5.2% expected.
  - German exports -2.1% m/m vs +0.3% expected.
  - VW deepened job cuts and cut its profit outlook again.
  - France expects 2026 GDP of ~0.2% and a 5.4% deficit.

## Global
- **Asia (closed):** Nikkei -1.10% (59,355, back under 60K), Hang Seng -0.49%, Shanghai -0.12%, **KOSPI -1.27%**, ASX -0.56%. It was a tech-led decline.
- **Europe:** DAX +0.35%, FTSE +0.17%, CAC +0.34%, Euro Stoxx 50 +0.02% (~07:26).

## Vol / rates / FX / commodities (~07:46)
- **VIX 22.26** (+2%, high 23.10). **VX front month 21.17**, so the front of the curve is still backwardated by about 1 point.
- 10y **4.979%** (-2.9bp, low 4.971%). 2y **4.78%** (-4.4bp). DXY **104.70** (-0.05%).
- WTI **82.38** (+0.1%), Brent **90.79** (flat), gold **3,799.8** (+0.1%), **BTC ~49.3k (+3.5%)**.

## Calendar notes
- Wednesday: not a Friday and not OpEx. December monthly and quarterly OpEx is **Fri Dec 18**.
- **FOMC day, from big_moves.md:**
  - The hawkish FOMC days sold off: **Jun 17 SPY -1.25%, Jul 29 -1.54%, Sep 16 -0.44%** (a 25bp hike, 1.6% SPY range).
  - **All were retraced within 1–2 sessions.** Sep 17 was a +1.13% "overhang lifted" relief day.
  - Expect a compressed morning and most of the range after 2:00 PM. CPI tomorrow at 8:30 adds a second catalyst before any follow-through.
- **gex_before_moves.md:** Jun 10 SPY (spot 727.89, -15.46B, negative gamma at 720–730) is the nearest price analog. Today's GEX regime needs Quant Data to confirm.
- **big_flow_before_moves.md:** before the June FOMC, Jun 10 had several 9k–20k SPY/QQQ **put** prints, mostly bid-side and tagged Bullish (e.g., QQQ 683P Jun 18 20,000x and SPY 700P/708P), and the selloff came on Jun 17. Checking for that pattern today needs Quant Data flow.

## Takeaway (information, not advice)
- **SPY 719.4–719.7** (PDL = PML, with 718.9 untested just below; ES ~7,208–7,216, the ES RTH and O/N low) is the floor that decides the day's direction. **722.5** (PMH) is the first trigger above, and the **725.3–725.8** shelf has rejected twice.
- **QQQ** lost and reclaimed its PDL pre-market. **644.0** (PDL plus the 2-min 200, NQ ~26,475–26,482) is the line to hold, and **647.1–648.7** is the supply band above. A failure points toward the **641.3** untested double bottom.
- **IWM** is pinned on its 2-min 200 inside a 0.7-wide pre-market range. 268.9–269.4 is the floor and 270.5–270.9 is resistance.
- The macro tone is soft: yields down, VIX backwardated, AI-financing stress (Nscale/NVDA), MSFT giving back its gains. AVGO and ADBE are after the close.
- **The 2:00 PM decision and dots, and Powell at 2:30, are the event.** Prior hawkish FOMC days sold off and then retraced within 1–2 sessions.
- Wait for a 15-min close beyond a level after 9:45. **GEX walls and magnets are unknown until Quant Data access is restored.**

_Sources: CNBC quotes and 1-min bars (ts-api/quote.cnbc.com), ForexFactory, Nasdaq economic and earnings calendars, Financial Juice RSS, X (DeItaone, FirstSquawk, LiveSquawk, zerohedge, @Team2Trading, plus earnings recap posts). Raw files are in /workspace/briefs/work/raw_1209/._
