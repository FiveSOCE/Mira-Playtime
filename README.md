# ValkyriaPlaytime

AFK-aware player playtime tracking with persistent totals, milestones, PlaceholderAPI values and optional leaderboard integration.

## Downloads and compatibility

| Server target | Java | Final JAR name | Download |
| --- | --- | --- | --- |
| **Paper 1.18.2** | 17 | `MiraPlaytime_1.18.2.jar` | [Download 1.18.2 JAR](https://github.com/FiveSOCE/Valkyria-Playtime/releases/download/dev-1.18.2/MiraPlaytime_1.18.2.jar) |
| **Paper 1.21.11–26.3** | Java 21 baseline; Paper 26.3 requires Java 25 | `ValkyriaPlaytime_1.21.11-26.3.jar` | [Download modern ValkyriaPlaytime JAR](https://github.com/FiveSOCE/Valkyria-Playtime/releases/download/valkyria-modern-1.21.11-26.3/ValkyriaPlaytime_1.21.11-26.3.jar) |

**Build status:** Modern compatibility jobs, baseline build and release download verification passed in CI. In-game testing remains outstanding.

**Installation:** Back up plugin data, remove older JAR copies and install only the build matching your server. Never install both builds together.

[Legacy source](https://github.com/FiveSOCE/Valkyria-Playtime/tree/compat/1.18.2) · [Modern source](https://github.com/FiveSOCE/Valkyria-Playtime) · [All releases](https://github.com/FiveSOCE/Valkyria-Playtime/releases)

## Dependencies and installation

- **Paper and Java:** Use Paper 1.18.2 with Java 17 for the legacy build; modern releases target Paper 1.21.11–26.3 with the runtime required by that server.
- MiraCore 0.2.0 or newer
- PlaceholderAPI optional
- MiraLeaderboards optional

## How ValkyriaPlaytime Works

Players accumulate active playtime while online. After the configured AFK timeout, tracking pauses until the player performs activity such as movement, interaction or command use. The plugin keeps separate daily, weekly and all-time counters and can rank players in each period.

v0.1.1 makes day/week boundaries use a configurable IANA timezone, prunes old per-day/per-week history using configurable retention windows, exposes player rank alongside time, and awards configurable MiraCore milestones such as `miraplaytime.hours_100`. Offline players are no longer reported as AFK simply because they have no live activity timestamp.

Playtime is persisted in `plugins/MiraPlaytime/playtime.yml`. When MiraLeaderboards is present, ValkyriaPlaytime publishes stable UUID-backed scores into `playtime_daily`, `playtime_weekly` and `playtime_all`. Daily and weekly boards are cleared exactly when their authoritative playtime period rolls over, while all-time remains persistent. A restart performs an initial backfill from stored playtime so offline players do not disappear from rankings.

## Commands

| Command | Permission | What it does |
| --- | --- | --- |
| `/playtime` | None required | Shows your own active playtime totals. |
| `/playtime <player>` | `miraplaytime.others` | Shows another player's active playtime. |
| `/playtimetop daily [page]` | None required | Shows the daily active-playtime leaderboard using MiraCore pagination. |
| `/playtimetop weekly [page]` | None required | Shows the weekly active-playtime leaderboard. |
| `/playtimetop all [page]` | None required | Shows the all-time active-playtime leaderboard. |
| `/playtimetop` | None required | Shows the default playtime leaderboard view. |

## Permissions

| Permission | Default | What it does |
| --- | --- | --- |
| `miraplaytime.others` | OP | Allows viewing another player's playtime with `/playtime <player>`. |


## MiraLeaderboards Integration

When available, ValkyriaPlaytime publishes these boards using each player's UUID as the stable entry ID and current username as the display name:

- `playtime_daily`
- `playtime_weekly`
- `playtime_all`

Board IDs and sync cadence are configurable. MiraLeaderboards remains a display/ranking mirror only; ValkyriaPlaytime's AFK-aware counters in `playtime.yml` remain authoritative.

## Milestones

Configured hour thresholds award idempotent MiraCore milestones using:

`miraplaytime.hours_<hours>`

The default thresholds are 1, 10, 100, 500 and 1000 hours.

## PlaceholderAPI

Existing formatted/raw placeholders remain supported. v0.1.1 adds:

- `%miraplaytime_daily_rank%`
- `%miraplaytime_weekly_rank%`
- `%miraplaytime_all_rank%`
- `%miraplaytime_day_key%`
- `%miraplaytime_week_key%`

## API

`MiraPlaytimeApi` is registered with Bukkit services and MiraCore. In addition to seconds, AFK state and Top N, it exposes rank, last activity, configured timezone and the active day/week keys.

## Migration compatibility

Legacy API, permission nodes, placeholders, timezone settings and playtime records remain supported. Existing data is copied without overwriting destination files. Back up both data directories and never install both JARs.
