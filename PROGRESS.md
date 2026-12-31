# OFA-NEW — Build Progress & Step-by-Step Log

**Repository:** 	heproptraderacquila-boop/OFA-NEW  
**Goal:** Build a clean-room Order Flow Software suite for NinjaTrader 8 from scratch using NinjaTrader's public NinjaScript API.

---

## Step-by-Step Checklist

### Phase 0: Environment & Tracking Setup
- [x] Install .NET SDK (11.0.101)
- [x] Install ilspycmd (11.3.0.10298) and ILSpyMcp.Server (1.0.1)
- [x] Create PROGRESS.md in 	heproptraderacquila-boop/OFA-NEW to track every step

### Phase 1: Specification & Architecture (Up Next)
- [ ] Define target NinjaTrader 8 features (e.g., Order Flow / Footprint bars, Volume Profile, Cumulative Delta, DOM / Chart Tools, AddOns)
- [ ] Confirm NinjaTrader 8 target framework & delivery format (.csproj AddOn vs. in/Custom .cs files)
- [ ] Design clean-room module & namespace architecture

### Phase 2: Project Scaffolding
- [ ] Initialize C# / NinjaScript project structure in OFA-NEW
- [ ] Add build/export scripts and documentation

### Phase 3: Core Implementation
- [ ] Implement tick/volume/bid-ask data aggregation
- [ ] Implement core indicators & chart styles
- [ ] Implement UI / AddOn windows & drawing tools

### Phase 4: Verification & Packaging
- [ ] Compile cleanly against NinjaTrader 8 references
- [ ] Test on historical & live/replay market data
- [ ] Package release build

---

## Running Log
- **2026-12-31:** Initialized PROGRESS.md in 	heproptraderacquila-boop/OFA-NEW.