# RO’Lyfe Global Market Intelligence™ — master development handoff

Status: initial foundation; credentials reported saved by owner, integrations untested.
Primary purpose: news-first market research, education, and conditional paper execution. No live broker orders.
Existing Personal Trading Desk remains unchanged until shared components are tested and released separately.

## Shared backend
Supabase project ROLyfe-Trading-Intelligence-Classroom. Existing active functions: market-data, market-data-status, futures-market-data, rol-trading-ai, rol-page-ai, rol-page-translate. Inspect contracts, authorization, quotas and provider entitlements before reuse. Never publish secrets or private classroom links. New government adapter must use server-side keys, authenticated/rate-limited requests, allowlisted routes, caching, bounded requests, source timestamps and safe errors. Validate eight sources independently; distinguish configured, verified, stale, unavailable.

| Source | Access | Purpose |
|---|---|---|
| FDIC | FDIC_API_KEY (owner reported saved) | institutions, locations, history, financials, summary, failures, sod, demographics |
| FRED | FRED_API_KEY | rates, inflation, reserves, dollar, financial stress |
| Treasury Fiscal Data | Open | gold reserves, debt, cash flows |
| NY Fed Markets | Open | repo, SOFR, liquidity |
| SEC EDGAR | Open; identifying user-agent | filings, company facts, ticker mapping |
| CFTC COT | Open; optional token | category-specific futures long/short positioning, bank participation |
| EIA | EIA_API_KEY | energy supply, inventories, electricity |
| BLS | BLS_API_KEY | CPI, PPI, payrolls, wages, employment |
No secret values in repository. Gemini availability/model/quotas must be verified before integration; AI explains sourced data and deterministic calculations, never invents prices or signals.

## Interface and features
- News first: TradingView Top Stories, technical ratings (Strong Sell/Sell/Neutral/Buy/Strong Buy), calendar, Schwab Network and approved financial/real-estate video embeds above charts. Lazy load collapsibles; direct link fallback. Keep media, sports, radio, Mister L, reading and games optional, collapsed. No child branding. Floating movable radio, minimal bottom navigation, left navigation drawer, right scanner drawer, back-to-top, focus/zoom, landscape, tablet, desktop, fullscreen. Clearly highlighted inputs, calculated outputs, touch-to-explain, text-to-speech, translation and audio controls.
- Preserve exact existing 126-symbol library before expanding to 100 stock/ETF + 50 crypto. Separate banks, regional banks, financial ETFs, dollar, metals, Treasury, liquidity, AI, energy, volatility, futures and COT watchlists. Verify symbol mappings. Classroom resources private; CME FedWatch, AAII, Cboe, CFTC, FINRA research links.
- Symbol selection drives quote, source-specific news, technical rating, corporate research, two selectable charts (TradingView embed and native RL). Chart A/B or sync. User-controlled zoom, pan, crosshair, full-screen, reset. Distinguish live/delayed/stale/illustrative.
- Import and verify existing RL Pullback logic from Personal Desk; preserve EMA 5/10/20/40/50/200, HMA32, VWAP, RSI, MACD, Stoch. Proposed 14 groups also include SMA, CCI, ATR, volume/RVOL, support/resistance, squeeze momentum, Fibonacci. Confirm exact formulas and additional presets rather than substituting unapproved signals.
- Execution planner: bullish, bearish, wait; show conditional entry, stop, targets, position sizing, invalidation, 1R/2R and runner. Stop distance 1/2/3/5/7/10/15/20/25/30% separate from account risk. Tap RL signal for explanation, automatically navigate to chart. Hypothetical future-space overlay, not predicted candles. Paper only. Historical play/pause/rewind/fast-forward/step, speed/date, no look-ahead, ambiguous same-bar fills flagged, fees and slippage. Asset-specific sizing for options, futures, crypto.
- Public audience sections: traders, investors, contractors, real estate investors, entrepreneurs, auction buyers, affiliate marketers, technology learners, readers and partners. Consultation first, preliminary underwriting, strategy, documents, lender placement; final approval by lender. Owner-provided audio and verified booking links only.
- Atlas contextual help and local fallback; Gemini server-side if configured. Shared versioned components, preserve personal workspace/authentication, no private data on public page. Regression test both before rollout.

## Release gates
1. Initial responsive navigation and research directory.
2. Verify government API adapters and timestamped results.
3. Import verified existing watchlists and chart contracts; confirm licensed historical candle feed.
4. Implement and test actual RL, replay, execution and scanner workflow.
5. Integrate news, media, contextual Atlas/Gemini and consultation sections.
6. Mobile/tablet/desktop/device checks, data entitlement/security audit, release to both workspaces with rollback.

## Phase 0.2 — tablet feedback and destination policy
- Owner's tablet screenshots confirmed v0.1 rendered. v0.2 committed with larger typography/A+, left navigation drawer and right symbol drawer, symbol sector descriptions, BOIL/KOLD/UNG, dark TradingView chart/technical analysis/screener/Top Stories embeds, optional Schwab broadcast replay with live-site fallback, external app-capable links, local explain/read-aloud popup and source explanations. Device/browser tests and provider playback remain pending.
- Do not route clients through the expired rootoflyfe.com domain or its obsolete redirects/forms. Use verified current connected Jotform public funding routes (252063354378055 and 261416399941062); consultation first, not loan approval. Keep old Private Money Exchange/Jotform routes disabled pending ownership and notification audit. Do not publish private account or notification details. Preserve approved Systeme.io referral parameter and disclose affiliate compensation. Agent builder URLs are not public chat links; verify a public share/embed link before publishing.
- Silk selection menus and edge gestures are browser/OS controls, not application drawers. Use explicit buttons; avoid disabling ordinary text selection. Test larger text, focus exit, fullscreen, portrait/landscape and app handoffs.
- Local guide is not connected to Gemini or live government data. Next gate: secure government gateway and per-provider test results, then exact watchlist import and native RL chart/replay. Do not present embedded widget data as an API feed or imply third-party screener selection controls the native chart.

## Phase 0.3 — provider-data connection and native trading workspace
- Imported original library, market metrics/RL and future-plan validation from Personal Desk unchanged (matching GitHub blob SHAs). Core directory expanded to 100 equities/ETFs and 50 crypto. Provider availability and exchange mappings remain unverified.
- Manual symbol entry, sticky selected quote, original scanner endpoint (25 matched symbols/request), synchronized selection from native scanner, independent TradingView frame, native candlesticks with overlay toggles, replay, conditional risk/target lines and RL checks. During replay use only revealed bars and historical close. No order placement or full fill/backtest engine. Oscillator values and squeeze proxy are readings rather than full separate indicator panes.
- New authenticated Supabase function rol-global-market-intelligence v1 with 8 fixed source adapters; on-page report tables, explanations, retrieval dates and errors. Initial FDIC and SEC reports are fixed examples, not full searchable databases. SEC requires SEC_USER_AGENT contact configuration. All eight provider responses and authenticated browser integration remain unverified. Keep existing functions and Personal Desk unchanged. Sign-in callback allowlist and entitlement checks may be needed.
- Static verification: JS parse checks, DOM ID matching, library counts, deterministic synthetic RL and future-plan validator tests. Physical tablet, provider data, deployed page, Gemini, full replay fill accounting and shared release remain unverified/pending.

## Phase 0.4.2 — RL markers, report previews, replay fill model and Gemini
- Historical confirmed RL transitions plotted on native chart using only bars available at each marker; tap marker or always-visible RL status badge for rule preview. No markers manufactured for mixed or insufficient data. TradingView iframe remains independent.
- On-page official report modal with source notes, reporting rows and read-summary control; eight-source authenticated diagnostic button. No gateway requests found in the queried logs yet. Existing market-data logs showed HTTP 200 for SPY Tickerbot candles and row requests; Massive snapshot HTTP 502. Added Tickerbot scanner snapshot quote fallback; new path not tested with a user session.
- Replay single-position frozen plan with subsequent-bar entry, stop/2R exit, gap stop at open, fixed per-side fees and ambiguous-bar handling; 5 synthetic fixture tests passed. No partials, derivative sizing, persistent journal, full portfolio accounting or modeled non-gap slippage. Results previews only; no broker execution.
- Separate Gemini endpoint rol-gmi-gemini v1 deployed active with JWT and confirmed owner-email allowlist. GMI_GEMINI_ALLOWED_EMAILS required; uses configured GEMINI_API_KEY, GOOGLE_GEMINI_API_KEY or GOOGLE_AI_API_KEY; default model gemini-3.5-flash-lite can be overridden with GMI_GEMINI_MODEL. Requests user-triggered only, sends selected context and last official report; no public paid AI access. Instance limit is not a guaranteed global spending cap. Provider response not verified. Existing login only; OTP does not auto-create accounts. Device testing, callback allowlist, authenticated provider and Gemini tests remain pending.

## Phase 0.5.3 — tablet feedback and trading workflow
- Owner screenshots demonstrate v0.4.x native chart with 500 historical bars, RL BUY/SELL markers, overlays, Tickerbot snapshot prices and TradingView chart. Delay/market entitlements remain unverified; physical device verification applies to those screenshots, not the new version.
- Scanner opens with automatic bounded scan when signed in, directory/sector changes trigger scans, focus lists for banking/energy/AI/index/growth, paged 25-symbol requests, expandable library, result previews. Core 100 equity/ETF and 50 crypto library retained. No new exchange entitlements assumed.
- Chart horizontal pointer drag, zoom and reset, human-readable Eastern timestamps, synchronized interval from Chart B to A using widget reload (reverse changes inside iframe cannot be observed), replay transport and seek directly below chart, playback state, conditional price legend. Provider brand reduced on main quote line with data-source popup retained; TradingView attribution preserved.
- Execution preview: long/short, stop distance, 1–5R targets, account equity/risk, fee-aware quantity and notional cap, conditional chart application, historical marker-to-replay selection, hypothetical 1/2/3-year fixed-fractional compounding. Long and short arithmetic and invalid target tests passed. No promise of future return. Current fill model remains single-position with full exit and no derivatives or partials; no broker execution.
- Floating radio defaults to existing Just Listening player, minimizes without unloading, stop closes; sports and movies selectable. Seven existing third-party classic games from EMG, not proprietary games, load individually. Playback/third-party embedding/new tablet rendering untested.
- Gemini still requires approved email and valid configured API key/model; existing server-side owner restrictions preserved. Government authenticated responses remain pending unless user runs diagnostics. No other repositories or existing functions modified in this phase.
