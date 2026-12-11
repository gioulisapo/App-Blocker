# App Blocker — Detailed Build Plan

This document expands [PLAN.md](PLAN.md) into concrete, step-by-step work packages: every phase, every task, and the key technical choices with their alternatives and the reasoning.

## Table of Contents

1. [Overview](#1-overview)
2. [Decisions Ledger (choices & alternatives)](#2-decisions-ledger)
3. [Phase 1 — Project Skeleton (M1)](#phase-1--project-skeleton)
4. [Phase 2 — Data Layer & Rule Engine (M2)](#phase-2--data-layer--rule-engine)
5. [Phase 3 — Blocking Enforcement (M3)](#phase-3--blocking-enforcement)
6. [Phase 4 — Day-of-Week Overrides (M4)](#phase-4--day-of-week-overrides)
7. [Phase 5 — Usage Tracking (M5)](#phase-5--usage-tracking)
8. [Phase 6 — Dashboard & Graphs (M6)](#phase-6--dashboard--graphs)
9. [Phase 7 — Polish & Release Prep (M7)](#phase-7--polish--release-prep)
10. [Test Strategy](#test-strategy)
11. [Open Questions](#open-questions)

---

## 1. Overview

**Product in one sentence:** A native Android app that shows visual usage statistics and blocks apps by rule — always, or after a per-day time limit — with per-weekday limit overrides (e.g. 30 min weekdays, 40 min Sat/Sun).

**Screens (final shape):**

| Screen | Purpose |
|---|---|
| Dashboard | Usage graphs: today, this week, trends, highlight cards |
| Rules list | All block rules with mode + remaining time today |
| Rule editor | Pick apps, choose mode (always blocked / limited), set default limit, add per-weekday overrides |
| Onboarding | Welcome + permission explanations (usage access, notifications) |
| Settings | Theme, data export/reset, "don't kill my app" help |

**Architecture at a glance:**

```
UI (Compose, MVVM ViewModels)
   │  StateFlow / events
Repositories (RulesRepository, UsageRepository, EnforcementRepository)
   │
Room DB            UsageStatsManager (system)      Foreground Service
(BlockedApp,        (daily per-app usage events)    (BlockerService:
 DayOverride,                                       limit countdown +
 UsageSession)                                      block overlay trigger)
```

**Build order rationale:** enforcement (Phase 3) is the riskiest, most OEM-dependent part, so it's built early behind an interface (M3) before investing in UI polish and graphs. Data model includes `DayOverride` from day one so Phase 4 is pure UI/logic work.

---

## 2. Decisions Ledger

| # | Decision | Choice | Alternatives rejected | Why |
|---|---|---|---|---|
| D1 | Platform | Native Android, Kotlin | Flutter/React Native | User asked for native; best access to UsageStats, services, overlays |
| D2 | UI toolkit | Jetpack Compose + Material 3 | XML Views | Modern default, easier theming/animations; charts integrate via Canvas |
| D3 | Architecture | MVVM + repository | MVI, Clean multi-module | Right weight for this size; can extract modules later |
| D4 | Persistence | Room | DataStore, SQLDelight | Structured relational data (rules ↔ overrides ↔ sessions), Flow support |
| D5 | Charts | Vico (Compose) | MPAndroidChart, custom Canvas | Native Compose, maintained, customizable; fall back to custom Canvas for any chart Vico can't do |
| D6 | Foreground detection | `UsageStatsManager` polling | AccessibilityService | No accessibility permission needed; simpler UX. Accessibility kept as fallback interface impl (see D7) |
| D7 | Abstraction | `ForegroundAppMonitor` interface | Direct calls | Lets us swap in an AccessibilityService-based implementation per OEM without touching callers |
| D8 | Blocking UX | Launch full-screen "blocked" activity when foreground app is blocked | Overlay via SYSTEM_ALERT_WINDOW | No overlay permission needed; full-screen activity is cleaner and reliable. Overlay optional later |
| D9 | Timer runtime | Foreground service (`foregroundServiceType=specialUse`), persistent notification with remaining time | WorkManager periodic | Limits need second-precision countdown and must survive process death; WorkManager minimum period is 15 min — unsuitable |
| D10 | Day resolution | "Most specific wins": weekday override > default; midnight local-time reset | Per-rule schedules | Matches user's mental model ("weekdays 30, weekends 40"); time-of-day schedules deferred to v2 |
| D11 | DI | Hilt | Koin, manual | Standard, compile-time checked, ViewModel/Service injection |
| D12 | Time source | System usage events (`UsageEvents`) as source of truth; internal accumulation for live countdown | Trust own timers only | Users can change the clock to cheat timers; usage events are harder to fake |
| D13 | Min SDK | 26 (Android 8.0) | 21/24 | Foreground services with channels (26+), covers ~98% of devices; keeps code paths simple |
| D14 | Target SDK | Latest stable (34/35) | Older | Play Store requirement + behavior test on modern Android |
| D15 | Charts data | Derived queries over `UsageSession` table | Read UsageStats on the fly for graphs | Consistent with what was enforced; works even if UsageStats window trimmed; one aggregation path for dashboard + enforcement |

---

## 3. Phase-by-Phase Steps

### Phase 1 — Project Skeleton

1. `gradle init` Android app module `:app`, Kotlin 2.x, Compose BOM, Material 3.
2. Enable `ksp` (Room, Hilt), `kotlinx-coroutines`, `kotlinx-serialization` (for any config export later).
3. Set `minSdk 26`, `targetSdk` latest; enable R8 defaults; add baseline `proguard-rules.pro`.
4. Add `core-ktx`, `lifecycle-runtime-compose`, `lifecycle-viewmodel-compose`, `activity-compose`, `navigation-compose`.
5. Create package layout:
   ```
   data/ (db, dao, entities, repository)
   domain/ (model, rule engine, limit resolver)
   service/ (BlockerService, ForegroundAppMonitor, UsageStatsMonitor)
   ui/ (dashboard, rules, ruleeditor, onboarding, settings, theme)
   ```
6. App scaffold: `MainActivity`, `AppNavHost` with bottom nav (Dashboard / Rules / Settings), empty placeholder screens, Material 3 theme (dynamic color).
7. CI: GitHub Actions workflow — `assembleDebug` + `testDebugUnitTest` on every push.
8. Baseline unit test to prove CI runs.

**Exit criteria:** app installs, bottom-nav navigates, CI green.

### Phase 2 — Data Layer & Rule Engine

1. Room entities + DAOs + `AppDatabase` (schema v1, exportSchema on):
   - `BlockedApp(id, packageName, appName, mode, defaultLimitMinutes)`
   - `DayOverride(id, blockedAppId, dayOfWeek, limitMinutes)` unique on `(blockedAppId, dayOfWeek)`
   - `UsageSession(id, packageName, dayEpoch, startedAt, endedAt, durationMs)` + index on `(packageName, dayEpoch)`
2. Converters/enum: `BlockMode { ALWAYS, LIMITED }`, `DayOfWeek` mapped to `java.time.DayOfWeek`.
3. Domain model separate from entities: `Rule`, `ResolvedLimit(app, minutes | unlimited | blocked)`.
4. `LimitResolver`: given rule + today's date → effective limit (D10). Pure function → unit-testable.
5. `RulesRepository`: CRUD via Flow; `UsageRepository`: insert sessions, aggregation queries (`todayTotalFor(pkg)`, `weekTotals()`, `topApps(days)`).
6. ViewModel + rules list UI (placeholder data), rule editor form with validation.
7. Tests: LimitResolver truth table (default-only, with overrides, unlimited, always-blocked), DAO tests with in-memory Room.

**Exit criteria:** rules persist across restarts; resolver fully tested.

### Phase 3 — Blocking Enforcement

1. `AppListProvider`: query `PackageManager` for launchable apps (icon, label, packageName).
2. Permission flow: check `UsageStatsManager` permission (`AppOpsManager.checkOp(USAGE_STATS)`); onboarding screen with explanation + `ACTION_USAGE_ACCESS_SETTINGS` intent.
3. `UsageStatsMonitor : ForegroundAppMonitor` (D6/D7):
   - Poll `UsageStatsManager.queryEvents(...)` every N seconds (start at 2s; tune in M7).
   - Detect `MOVE_TO_FOREGROUND` events → current package.
4. `BlockerService` (foreground, `specialUse`):
   - Start when any active rule exists (observe rules table).
   - State machine per blocked app: `UNBLOCKED → COUNTING (limited) → BLOCKED`; `ALWAYS` apps go straight to blocked.
   - Countdown against `UsageRepository.todayTotalFor(pkg)`; on limit reached → set blocked, notify.
   - On blocked app in foreground: launch `BlockedActivity` (D8) with remaining time / "blocked always" message and a 5s delay before re-arming (prevents activity-loop flicker).
   - Midnight reset: schedule exact alarm (`setAlarmClock` or `setExactAndAllowWhileIdle`) for next local midnight; recompute. Also handle `ACTION_TIME_CHANGED` / timezone changes (D12).
   - Boot receiver: restart service after reboot.
5. Notification: persistent "X min left in Y" (channel `enforcement`); optional warning at 5 min remaining (channel `warnings`).
6. Battery-optimization help: settings screen card linking to ignore-optimization when manufacturer detected.
7. Tests: state machine transitions (fake clock, fake monitor), midnight/timezone edge cases.

**Exit criteria:** a limited app blocks after its daily time on a real device; survives reboot and app swipe; always-blocked app blocked instantly.

### Phase 4 — Day-of-Week Overrides

1. Rule editor: default-limit row + weekday selector grid (Mon…Sun chips with per-day values, default "inherit").
2. UX choice: tap a day chip → opens number picker; long-press/X → back to inherit. Show resolved values in rule list ("30 min · Sat/Sun 40").
3. `LimitResolver` already handles resolution (Phase 2) — verify with tests, no service changes needed.
4. Tests: each weekday resolves to its override; missing override falls back to default; editor round-trip.

**Exit criteria:** full user scenario works: 30 min weekdays, 40 min weekend, verified across a date change.

### Phase 5 — Usage Tracking

1. While a limited app is in the foreground, write/extend an open `UsageSession`; close it on background/other app.
2. Reconciliation: on service start (and daily), compare Room sessions with `UsageStatsManager` daily totals for blocked apps; adjust if clock was changed (D12).
3. Aggregate queries for dashboard: `Flow<DayTotal>` for last 7/30 days, top-N apps by range, per-app daily series.
4. Tests: session open/close, aggregation math, reconciliation fakes.

**Exit criteria:** usage numbers match the system's usage screen within a small tolerance.

### Phase 6 — Dashboard & Graphs

1. "Today" tab: donut/bar of today's usage in limited apps + list per app with progress toward limit.
2. "Week" tab: stacked bar chart (7 days), top 5 apps legend; tapping a bar → that day's breakdown (bottom sheet).
3. "Trends" range selector (7/30 days): per-app line/bar; highlight cards:
   - most used app this week
   - % change vs previous week
   - total blocked-app time
   - number of times blocked
4. Vico for bar/line charts (D5); donut as custom Canvas composable if needed.
5. All charts take `Flow` data; loading/empty states required.
6. UI tests: snapshot-ish assertions on chart data mapping (chart data built in ViewModel → unit-testable; Composables stay dumb).

**Exit criteria:** dashboard renders live data; charts legible on small screens and dark theme.

### Phase 7 — Polish & Release Prep

1. Theming pass: dynamic color, dark mode, larger-font support.
2. Onboarding polish with permission rationale; re-check permissions on every app start.
3. Settings: notification prefs, data export (JSON), "reset today's timer" (debug/hidden initially), reset all data.
4. Error surfaces: service-killed detection ("protection inactive" banner), permission-revoked detection.
5. Performance: poll-interval tuning, DB indices review, baseline profiles.
6. Tests green: unit + integration + instrumented smoke (block flow on emulator).
7. Internal testing track (Play Console) → feedback → iterate on OEM quirks ("Don't kill my app!" guidance per manufacturer).
8. Versioning: semver, `versionCode` automation, changelog in repo.

**Exit criteria:** feature-complete v1 distributed to testers.

---

## 4. Test Strategy

- **Unit (fast, CI):** LimitResolver, countdown state machine (fake clock), aggregation queries (Robolectric + in-memory Room), chart-data ViewModels.
- **Instrumented:** permission flow, service lifecycle (start/kill/reboot via `adb reboot` on emulator), BlockedActivity launch, Compose UI smoke tests.
- **Manual matrix:** Pixel (stock), Samsung (One UI), Xiaomi (MIUI) — the three most likely to differ on background-app killing.

## 5. Open Questions

1. Should exceeding a limit log the user out immediately or after leaving the app? (Plan: block on next foreground check — less disruptive.)
2. Grace extension ("+5 min once a day") — include in v1 or v2? (Plan: v2.)
3. Time-of-day schedules (e.g. block after 22:00) — v2, alongside day overrides.
4. Widget with remaining time — v2 candidate.
5. Block the App Blocker app itself from being uninstalled mid-block? (Not possible without device-owner; plan: document limitation.)
