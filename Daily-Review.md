# Daily Review

One-call composite for reviewing a day; fans out to the other tools in parallel server-side.

1 tools. Back to [[Home]].

- [`get_daily_review`](#get_daily_review)

---

### `get_daily_review`

One-call daily review for a date: stats, sleep summary, training readiness, stress summary, HRV, and the day's activities — each activity with its splits, weather and gear (up to 3 activities). Everything is fetched in parallel server-side, so this is one round-trip instead of the 6-15 separate calls it replaces. Prefer it over calling those tools one by one when reviewing a day.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

_Returns structured output (declares an MCP `outputSchema`)._

