# Project Issues

## 🔗 [View Live Dashboard](https://lynxoskar.github.io/rpg_sim-pages/)

## 📊 Executive Summary

**128** total issues | **58%** complete | **18** ready to work | **36** blocked

⚠️ **Health Warning:** More issues are blocked than actionable. Focus on clearing blockers.

## 🎯 Top Priorities

The graph analysis identified these as the highest-impact items to work on:

### 1. 2.5 Wire Scores into app.py — trigger detection, prep → resolve → results flow
**ID:** `bd-1hv.12` | **Impact Score:** 0.62 | **Unblocks:** 4 issues

**Why this matters:**
- 🎯 Completing this unblocks 4 downstream issues (bd-1hv.13, bd-1hv.14, +2 more)
- 🔀 Critical path bottleneck (betweenness: 100%)
- 📊 High centrality in dependency graph (PageRank: 78%)
- ⚡ Low effort, high impact - good starting point
- ✅ Currently unclaimed - available for work
- 🚨 High priority (P1) - prioritize this work

### 2. Phase 0: WSL2/cross-platform audio probe — detect PulseAudio/PipeWire, test playback, graceful fallback to silent mode
**ID:** `bd-o67.28.1` | **Impact Score:** 0.43 | **Unblocks:** 3 issues

**Why this matters:**
- 🎯 Completing this unblocks 3 downstream issues (bd-o67.28.2, bd-o67.28.3, bd-o67.28.7)
- 📊 High centrality in dependency graph (PageRank: 93%)
- ⚡ Low effort, high impact - good starting point
- ✅ Currently unclaimed - available for work
- 🚨 High priority (P1) - prioritize this work

### 3. persistence/sqlite_store.py — open_database, schema creation, save/load with sqlite3.backup()
**ID:** `bd-o67.25.1` | **Impact Score:** 0.34 | **Unblocks:** 3 issues

**Why this matters:**
- 🎯 Completing this unblocks 3 downstream issues (bd-o67.25.2, bd-o67.25.3, bd-o67.25.4)
- 📊 High centrality in dependency graph (PageRank: 52%)
- ✅ Currently unclaimed - available for work
- 🚨 High priority (P1) - prioritize this work

## 🚧 Critical Bottlenecks

These issues are blocking the most downstream work. Clearing them has outsized impact:

| Issue | Title | Unblocks | Status |
|-------|-------|----------|--------|
| `bd-1hv.12` | 2.5 Wire Scores into app.py — trigger... | **4** issues | Ready |
| `bd-o67.25.1` | persistence/sqlite_store.py — open_da... | **3** issues | Ready |
| `bd-o67.28.1` | Phase 0: WSL2/cross-platform audio pr... | **3** issues | Ready |
| `bd-o67.28.4` | Phase 1C: SFX playback — trigger one-... | **3** issues | Blocked by 2 |
| `bd-1hv.17` | 3.3 Beat loop interaction — directive... | **2** issues | Blocked by 2 |

## 📈 Graph Analysis

- **Dependency Density:** 0.008 (🟢 Healthy) — Issues are well-isolated and can be parallelized
- **Graph Size:** 128 issues with 123 dependencies
- **Cycles:** None detected ✓

## 🏃 Quick Wins

Low-effort items that clear the path forward:

- **bd-o67.25.1**: persistence/sqlite_store.py — open_database, schema creation, save/load with sqlite3.backup() (unblocks 3)
  - *Unblocks 3 items, high priority*
- **bd-o67.28.1**: Phase 0: WSL2/cross-platform audio probe — detect PulseAudio/PipeWire, test playback, graceful fallback to silent mode (unblocks 3)
  - *Unblocks 3 items, high priority*
- **bd-1hv.12**: 2.5 Wire Scores into app.py — trigger detection, prep → resolve → results flow (unblocks 4)
  - *Unblocks 4 items, high priority*
- **bd-1hv.17**: 3.3 Beat loop interaction — directive → resolve → narrate → repeat (unblocks 2)
  - *Unblocks 2 items, high priority*
- **bd-1hv.19**: 3.5 Wire major scores into interactive mode (unblocks 2)
  - *Unblocks 2 items, high priority*

## 📋 Status Summary

**By Priority:** P1: 89 | P2: 34 | P3: 5

**By Type:** epic: 10 | task: 118

---

*Generated Feb 8, 2026 at 7:41 PM CET by [bv](https://github.com/Dicklesworthstone/beads_viewer)*

**[Open Interactive Dashboard](https://lynxoskar.github.io/rpg_sim-pages/)** for full details, dependency graph, search, and time-travel.
