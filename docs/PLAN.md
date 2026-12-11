# App Blocker — Product & Engineering Plan

## 1. Overview

**App Blocker** is a native Android application that lets users:

1. **View usage statistics** — interesting, visual graphs about how apps are used (daily/weekly usage, most-used apps, trends).
2. **Block access to specific apps** — apps can be blocked entirely or limited by a daily timer.
3. **Per-day overrides** — daily time limits are configurable per day of the week, e.g. 30 minutes on weekdays and 40 minutes on Saturday/Sunday.

## 2. Core Concepts

| Concept | Description |
|---|---|
| **Block rule** | A rule targeting one or more apps. Either "blocked always" or "limited by timer". |
| **Default limit** | The default daily time limit for an app (applies to every day unless overridden). |
| **Day override** | A per-weekday limit that replaces the default for that day (e.g. Sat/Sun = 40 min, weekdays = 30 min). |
| **Usage session** | A period the user spends in a blocked/limited app; counted against the day's limit. |

Example configuration:

- App: `Instagram`
  - Mode: Limited
  - Default: 30 min/day
  - Overrides: Saturday → 40 min, Sunday → 40 min

## 3. Feature Breakdown

### 3.1 Usage Dashboard (Graphs)
- "Today" screen: per-app usage with bar/pie charts.
- Weekly overview: stacked bar chart per day, top-N apps.
- Trends: usage over the last 7/30 days, per-app lines or bars.
- Highlight cards: most used app, biggest change vs. previous week, total screen time in limited apps.

### 3.2 Blocking & Time Limits
- Select apps to block (from installed-app list).
- Block modes:
  - **Always blocked**
  - **Timed**: allowed until the day's limit is exhausted, then blocked for the rest of the day.
- Daily reset at midnight (local time).
- Optional grace/extend action (e.g. one 5-minute extension per day — stretch goal).
- "Take a break" quick toggle for temporarily pausing blocking (with max duration guard — stretch goal).

### 3.3 Day-of-Week Overrides
- When editing a limit, the user sets a **default** value and may add **per-day overrides**.
- UI: default row + 7 weekday rows; each weekday can inherit the default or set its own value.
- Resolution: override for today's weekday if set, otherwise the default.

### 3.4 Enforcement
- Detect foreground app via `UsageStatsManager` / accessibility polling.
- Show a blocking overlay (full-screen "App blocked" activity) when a blocked app is in the foreground or the timer is exhausted.
- Track remaining time in a persistent foreground service so limits survive reboots and process death.
- Recompute limits on date change (midnight) and timezone changes.

## 4. Tech Stack

- **Language:** Kotlin
- **UI:** Jetpack Compose, Material 3
- **Architecture:** MVVM + repository pattern, single-module to start (multi-module if it grows)
- **Charts:** Compose-based charting (custom Canvas or `Vico` library)
- **Persistence:** Room
- **DI:** Hilt
- **Async:** Coroutines + Flow
- **Testing:** JUnit, Turbine (Flow), Compose UI tests

## 5. Data Model (initial sketch)

```
BlockedApp
  id, packageName, appName, mode (BLOCKED_ALWAYS | LIMITED)
  defaultLimitMinutes (nullable; null = unlimited when LIMITED)

DayOverride
  id, blockedAppId, dayOfWeek (MON..SUN), limitMinutes

UsageSession
  id, packageName, dayEpoch, startedAt, endedAt, durationMs
```

## 6. Permissions

- `PACKAGE_USAGE_STATS` (special access — `UsageStatsManager`): required for usage data & foreground detection.
- `SYSTEM_ALERT_WINDOW` (if overlay approach is used) or launch blocking activity on foreground detection.
- `POST_NOTIFICATIONS` (Android 13+): for the persistent service notification and "time running out" warnings.
- `RECEIVE_BOOT_COMPLETED`: restart enforcement after reboot.
- Onboarding must explain **why** each permission is needed and link to the settings screen.

## 7. Milestones

| # | Milestone | Contents |
|---|---|---|
| M1 | Project setup | Gradle/Kotlin/Compose skeleton, Hilt, Room, CI build |
| M2 | App list & rules | List installed apps, create/edit block rules (always/limited), Room persistence |
| M3 | Enforcement v1 | Usage access permission flow, foreground detection, block overlay, timer countdown, midnight reset |
| M4 | Day overrides | Per-weekday limit editing + resolution logic |
| M5 | Usage tracking | Record UsageSessions, aggregate queries (today/week/month) |
| M6 | Dashboard graphs | Today screen, weekly chart, trend charts, highlight cards |
| M7 | Polish | Theming, empty states, onboarding, notifications ("5 min left"), localization prep, tests |

## 8. Risks & Mitigations

- **UsageStats polling reliability across OEMs** → abstract behind a `ForegroundAppMonitor` interface; allow two implementations (UsageStats polling vs. AccessibilityService) if needed.
- **Battery drain from polling** → adaptive polling interval; rely on session deltas rather than continuous high-frequency checks.
- **OEM task-killer services** → foreground service + documentation/help screen on "ignore battery optimizations".
- **Clock/timezone manipulation** → derive usage from system usage events, not just internal timers; recompute on `ACTION_TIME_CHANGED`.

## 9. Out of Scope (v1)

- Strict mode / accountability partner
- Focus mode / schedules per time-of-day (e.g. block after 22:00)
- Cloud sync or backup
- iOS

---

See [PLAN-DETAILED.md](PLAN-DETAILED.md) for the full step-by-step build plan with all technical choices and alternatives.
