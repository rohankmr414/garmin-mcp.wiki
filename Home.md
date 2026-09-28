# Garmin MCP — Tool Reference

Every tool exposed by the [garmin-mcp](https://github.com/rohankmr414/garmin-mcp) server: **144 tools** across 10 modules (43 of them write to your Garmin account), plus 5 workout template/reference resources.

Tools are grouped by module. Each entry lists its parameters exactly as MCP clients see them (name, type, required, default). Tools that declare an MCP `outputSchema` also return validated structured content.

| Module | Tools | What it covers |
|---|---|---|
| [[Daily Review]] | 1 | One-call composite for reviewing a day; fans out to the other tools in parallel server-side. |
| [[Activity Management]] | 24 | List, inspect, edit, create, upload and delete activities. |
| [[Health and Wellness]] | 30 | Daily stats, sleep, heart rate, stress, SpO2, body battery, steps, respiration — full data and lightweight summaries. |
| [[Training and Performance]] | 15 | Training status and load, readiness, HRV, VO2max, endurance and hill scores, trends. |
| [[Workouts and Builders]] | 19 | Structured workouts: CRUD, scheduling, Garmin Coach, and high-level builders that emit valid workout JSON. |
| [[Nutrition]] | 14 | Food logs, meals, custom foods, macro goals, quick-add logging. |
| [[Challenges Devices and Gear]] | 18 | Badges, personal records, challenges, race predictions, device settings and alarms, gear. |
| [[Weight Body and Courses]] | 14 | Weigh-ins, body composition, blood pressure, hydration, women's health, GPX courses. |
| [[FIT Analysis]] | 4 | Download and parse FIT files: power analysis, power-duration curve, W/kg, raw file export. |
| [[User Profile and Passthrough]] | 5 | Profile and settings reads, plus garmin_get — a raw GET escape hatch to any Garmin Connect endpoint. |

## Resources

Static MCP resources (workout templates and a structure reference):

- `workout://templates/simple-run` — get_simple_run_template
- `workout://templates/interval-running` — get_interval_template
- `workout://templates/tempo-run` — get_tempo_template
- `workout://templates/strength-circuit` — get_strength_template
- `workout://reference/structure` — get_structure_reference

## Usage notes

- Reviewing a day? Use `get_daily_review(date)` — one round-trip instead of 6-15 calls.
- Bulk sleep trends: `get_sleep_range(start_date, end_date)` (one call, compact per-night stats) rather than `get_sleep_data` per day.
- `garmin_get(path)` reaches any Garmin Connect endpoint when no dedicated tool fits.
- Dates are `YYYY-MM-DD`. Activity ids come from `get_activities` / `get_activities_by_date`.

_This wiki is generated from the source by `npm run wiki -- <wiki-checkout>` — edit the tool definitions in [`src/tools/`](https://github.com/rohankmr414/garmin-mcp/tree/main/src/tools), not these pages._
