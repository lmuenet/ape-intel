# 🦍 Ape Intel — Morning Stock Trends Report

**Generated:** 2026-12-04, pre-market (before CET open) · **Next run:** today before 15:30 CET

> ⚠️ **Data-source note:** The extension's native live feeds — **apewisdom.io**, **api.tradestie.com**, **api.stocktwits.com** — are **blocked by this session's network policy** (egress proxy returns 403 / host does not resolve). I could not pull the Trending Board directly from the extension's pipeline. This report is reconstructed from **equivalent public trackers via web search** (AltIndex, Reddit Stock Radar, Ape Wisdom web view, Sirius, Stocktwits), then scored using the **extension's own logic** (Buzz buckets, Trend direction, Barometer, and the Signal/Noise/Watch "AI Challenge"). To get the extension's exact live numbers, those three hosts need to be allow-listed in the session's network settings. **Treat mention counts as approximate / cross-tracker, not a single live snapshot.**

---

## 1. Trending Stocks — Scored with the Extension Framework

Scoring key (from `src/lib/barometer.ts` and `trending-challenge.ts`):
- **Buzz** = Apewisdom mentions → quiet `<25` · chatter `25–99` · loud `100–499` · on-fire `≥500`
- **Trend** ↑/→/↓ = 24h mention change · **Verdict** = signal / noise / watch (the AI Challenge)
- **Confidence** = how well the trend corroborates across trackers (not a price target)

| Ticker | Name | Mentions (approx) | Buzz | Trend | Verdict | Confidence | AI Challenge |
|---|---|---|---|---|---|---|---|
| **NVDA** | Nvidia | ~460–1,130 | 🔥 on-fire | ↑ | **signal** | High (85%) | *Is this still a thesis, or just the index in disguise? NVDA leads every tracker every day — when a name is always #1, mentions stop being information.* |
| **ANTHRO/IPO** | Anthropic (IPO buzz) | ~680 | 🔥 on-fire | ↑ | **watch** | Med (55%) | *Much of this chatter is IPO hype tagged onto unrelated tickers. Spot the noise: which "AI" mentions are actually about a tradable security today?* |
| **SPY / QQQ** | Index ETFs | ~450+ | 🔥 on-fire | → | **noise** | — | *Not a stock pick. High mentions here = macro hedging/positioning, not conviction on a company. Filter out before ranking.* |
| **AMD** | AMD | loud | ↑ | **signal** | Med (60%) | *Riding NVDA's coattails. Is the enthusiasm independent, or purely "the other AI chip"? Decoupling test: does AMD move on its own news?* |
| **MU** | Micron | ~loud (top 3 on Ape Wisdom) | ↑ | **signal** | Med (60%) | *HBM/memory supercycle narrative. Sustainable demand or inventory whiplash? Watch the next guidance.* |
| **MRVL** | Marvell | chatter→loud | → | **watch** | Low (45%) | *AI-networking adjacent. Thin, co-mentioned with NVDA. Needs its own catalyst.* |
| **CBRS** | Cerebras | loud (AltIndex standout) | ↑ | **watch** | Med (50%) | *Flagged as the breakout name on one tracker only — single-source. Confirm before trusting.* |
| **SNDK** | Sandisk | chatter, big % jump | ↑↑ | **watch** | Low (45%) | *Fast % mention jump off a small base — classic early-stage move OR a one-post spike. Signal or noise?* |
| **NBIS** | Nebius | chatter, big % jump | ↑↑ | **watch** | Low (45%) | *Neocloud/AI-compute momentum. Velocity is real; depth isn't proven. Low-confidence.* |
| **WULF** | TeraWulf | chatter | ↑ | **watch** | Low (40%) | *Crypto-miner-to-AI-datacenter pivot play. High beta, headline-driven.* |
| **RKLB** | Rocket Lab | chatter | → | **watch** | Low (40%) | *Recurring WSB favourite. Momentum here is sticky but sentiment-led, not fundamentals-led.* |

**Barometer read (sentiment):** Across trackers the tilt is **bullish on GOOG/Google**, **bearish on CRDO (Credo Technology)**, and a **bearish turn noted on MSFT and TSLA** on the index-radar cards. Per the extension's rule, any single-source read is **low-confidence** (<2 contributing sources) — flagged accordingly.

---

## 2. Reddit-Sourced Opportunities & Sentiment

Communities scanned via web search (direct Reddit/tradestie access blocked): r/wallstreetbets, r/shortsqueeze, r/stocks, and tracker aggregations that include r/wallstreetbetsGer-style feeds.

| Stock | Where | Sentiment | Conviction | Note |
|---|---|---|---|---|
| **NVDA** | r/wallstreetbets | Bullish (w/ "AI-regulation looms" caution) | High | Dominant daily topic; ARM/AMD mentioned alongside |
| **Anthropic IPO** | r/wallstreetbets | Bullish/speculative | Med | Driving a wave of AI-adjacent posts; inflates co-mentioned tickers |
| **GOOG** | multi-sub | Bullish | Med | Called out as the bullish-sentiment standout on AltIndex |
| **CRDO** | multi-sub | Bearish | Med | Bearish-sentiment standout — potential short-side watch |
| **TSLA / MSFT** | r/wallstreetbets radar | Turning bearish | Low–Med | Sentiment cooling on index-radar cards |
| **BYND** | r/shortsqueeze (stale) | Squeeze chatter | Low | Short interest >80% float cited, but newest hard data is old — **verify live SI before acting** |

**Conviction gauge:** Genuine conviction clusters around **NVDA + the AI-infrastructure complex**. Most of the rest is **velocity without depth** — high mention-growth off small bases (SNDK, NBIS, WULF), which the extension would bucket as *chatter* and the AI Challenge would mostly tag *watch*, not *signal*.

---

## 3. Consolidated Watchlist (cross-source)

**★ Appears in BOTH tracker trends AND Reddit discussion** (the extension's "flag" condition):

| Rank | Ticker | Why it's here | Verdict | Confidence |
|---|---|---|---|---|
| 1 | **NVDA** ★ | Universal #1, on-fire buzz, rising, bullish | **signal** | High (85%) |
| 2 | **AMD** ★ | Consistent top-5, independent-ish AI-chip bid | **signal** | Med (60%) |
| 3 | **MU** ★ | Top-3 on Ape Wisdom, memory supercycle | **signal** | Med (60%) |
| 4 | **GOOG** ★ | Bullish-sentiment standout | **watch** | Med (55%) |
| 5 | **CBRS** | Single-tracker breakout — AI compute | **watch** | Med (50%) |
| 6 | **NBIS / SNDK / WULF** | Fast % mention jumps, small base | **watch** | Low (40–45%) |
| 7 | **CRDO** | Bearish standout — short-side watch | **watch** | Med (50%) |
| 8 | **BYND** | Squeeze chatter, stale data | **noise until verified** | Low |

**Dominant theme:** 🤖 **AI infrastructure / compute** (chips, memory, neoclouds, data-center power) is the entire top of the board. The **Anthropic IPO** is the macro catalyst inflating much of the chatter — treat AI-tagged mention spikes as **noise-contaminated** until you confirm they're about a tradable name with its own catalyst.

**Net stance for today:** One high-confidence signal (NVDA) that's arguably *too* crowded to be edge; a handful of medium-confidence AI-semis (AMD, MU, GOOG); everything else is *watch* — real velocity, unproven depth. **No clean short-squeeze setup with live data.**

---

### Methodology & limitations
- Scored with the extension's own code paths: `barometer.ts` (Buzz/Trend/Barometer), `trending-challenge.ts` (signal/noise/watch).
- Mention counts are **cross-tracker approximations**, not a single Apewisdom snapshot — ranges reflect disagreement between trackers and differing refresh times.
- Sentiment reads are **low-confidence by the extension's own rule** where only one source contributes (<2 sources or confidence <0.5).
- **Action item for the user:** allow-list `apewisdom.io`, `api.tradestie.com`, `api.stocktwits.com` (and optionally `reddit.com`) in the session's network settings so future runs pull the extension's exact live feed.

*Not financial advice. Community sentiment is a contrarian/attention indicator, not a valuation.*
