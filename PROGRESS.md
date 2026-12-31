# OFA-NEW — Build Progress & Step-by-Step Log

**Repository:** 	heproptraderacquila-boop/OFA-NEW  
**Goal:** Clean-room Order Flow Software platform for NinjaTrader 8 (Level 2 enabled) combining a local NT8 Bridge + GPU-accelerated desktop app (Flow Trade Pro architecture) with OFA-style order-flow tools.

---

## Step-by-Step Checklist

### Phase 0: Environment & Tracking Setup
- [x] Install .NET SDK (11.0.101)
- [x] Install ilspycmd (11.3.0.10298) and ILSpyMcp.Server (1.0.1)
- [x] Verify local NinjaTrader 8 installation (C:\Program Files\NinjaTrader 8\bin\NinjaTrader.Core.dll)
- [x] Create PROGRESS.md in 	heproptraderacquila-boop/OFA-NEW

### Phase 1: Solution Scaffolding
- [ ] Set up local OFA-NEW git/solution folder (OFA.Protocol, OFA.Bridge.NT8, OFA.Core, OFA.Desktop, OFA.Tests)
- [ ] Verify clean build of empty solution

### Phase 2: NinjaTrader 8 Bridge (OFA.Bridge.NT8)
- [ ] Implement AddOnBase + localhost WebSocket server
- [ ] Stream Level 1 ticks, Level 2 DOM depth, and historical BarsRequest
- [ ] Implement order routing & multi-account execution events

### Phase 3: Core Order Flow Engine & OFA Bar Types (OFA.Core)
- [ ] Tick-to-bar & Bid x Ask footprint aggregator (POC, VAH/VAL, Delta, CVD, imbalances)
- [ ] Bar types (Time 1-9, Tick, Volume, Range, Renko/UniRenko, Reversal P&F, Probe & Rotation)
- [ ] Level 2 heatmap history buffer & Volume Profile engine

### Phase 4: Unified GPU Chart & Drawing Tools (OFA.Desktop)
- [ ] SkiaSharp GPU chart with zoom-to-footprint transitions
- [ ] Level 2 Heatmap layer (Slate/Thermal/Arctic palettes)
- [ ] Drawing tools (Magnet, 50%, R:R Lines, Bar Volume Profile box) + hotkeys (S, D, Q)

### Phase 5: OFA-Style Indicators, Smart DOM & Tape
- [ ] Cumulative Delta, Delta Wave, Wave Volume, Alert Histograms, VWAP, Absorption/Iceberg markers
- [ ] Smart DOM & Smart Tape
- [ ] Bar & Profile Strategy/Alert engine

### Phase 6: Chart Trading, Multi-Account Copier & Journal
- [ ] Chart Trader + risk-based position sizing
- [ ] Local multi-account copy trader
- [ ] SQLite auto-syncing trade journal & analytics

---

## Running Log
- **2026-12-31:** Initialized PROGRESS.md and locked in clean-room architecture (NT8 Bridge + WPF/SkiaSharp Desktop + Level 2 + OFA-style tools).