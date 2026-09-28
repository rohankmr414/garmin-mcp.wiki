# Training and Performance

Training status and load, readiness, HRV, VO2max, endurance and hill scores, trends.

15 tools. Back to [[Home]].

- [`get_progress_summary_between_dates`](#get_progress_summary_between_dates)
- [`get_hill_score`](#get_hill_score)
- [`get_endurance_score`](#get_endurance_score)
- [`get_training_effect`](#get_training_effect)
- [`get_hrv_data`](#get_hrv_data)
- [`get_fitnessage_data`](#get_fitnessage_data)
- [`get_training_status`](#get_training_status)
- [`get_cycling_ftp`](#get_cycling_ftp)
- [`get_lactate_threshold`](#get_lactate_threshold)
- [`request_reload`](#request_reload)
- [`get_training_load_trend`](#get_training_load_trend)
- [`get_training_load_balance`](#get_training_load_balance)
- [`get_hrv_trend`](#get_hrv_trend)
- [`get_vo2max_trend`](#get_vo2max_trend)
- [`get_respiration_trend`](#get_respiration_trend)

---

### `get_progress_summary_between_dates`

Get progress summary for a metric between dates

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `start_date` | string | yes | — | Start date in YYYY-MM-DD format |
| `end_date` | string | yes | — | End date in YYYY-MM-DD format |
| `metric` | string | yes | — | Metric to get progress for (e.g., "elevationGain", "duration", "distance", "movingDuration") |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_hill_score`

Get hill score data between dates

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `start_date` | string | yes | — | Start date in YYYY-MM-DD format |
| `end_date` | string | yes | — | End date in YYYY-MM-DD format |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_endurance_score`

Get endurance score data between dates

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `start_date` | string | yes | — | Start date in YYYY-MM-DD format |
| `end_date` | string | yes | — | End date in YYYY-MM-DD format |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_training_effect`

Get training effect data for a specific activity

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `activity_id` | number | yes | — | ID of the activity to retrieve training effect for |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_hrv_data`

Get Heart Rate Variability (HRV) data

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |
| `return_timeseries` | boolean | no | — | If true, include detailed 5-minute HRV readings (can be large) |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_fitnessage_data`

Get fitness age data

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |
| `details` | boolean | no | — | If true, include component breakdown (BMI, RHR, vigorous activity) with targets and improvement suggestions |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_training_status`

Get training status with curated metrics: load, VO2 max, recovery, and training readiness indicators

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_cycling_ftp`

Get the latest cycling Functional Threshold Power (FTP) estimate available from Garmin

_No parameters._

_Returns structured output (declares an MCP `outputSchema`)._

### `get_lactate_threshold`

Get lactate threshold data (running speed, heart rate, and power at threshold). Omit both dates for the latest values; pass both for history over a range.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `start_date` | string | no | — | Start date in YYYY-MM-DD format (optional, omit for latest) |
| `end_date` | any | no | — | End date in YYYY-MM-DD format (optional, omit for latest) |

_Returns structured output (declares an MCP `outputSchema`)._

### `request_reload`

**Writes to your Garmin account.**

Request reload of epoch data (Garmin offloads older data; this asks it to re-materialize a date)

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

### `get_training_load_trend`

Get the Performance Management Chart (CTL/ATL/TSB) over a date range. Returns Chronic Training Load (CTL, 42-day fitness), Acute Training Load (ATL, 7-day fatigue), Training Stress Balance (TSB = CTL - ATL, form/freshness), and ACWR per day. Recommended range: 4-8 weeks. Maximum: 45 days (reduced from 90: one API call per day, and Cloudflare Workers allows ~50 subrequests per invocation).

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `start_date` | string | yes | — | Start date in YYYY-MM-DD format |
| `end_date` | string | yes | — | End date in YYYY-MM-DD format |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_training_load_balance`

Get Garmin's Load Focus: the trailing-month training load split across Aerobic Low, Aerobic High, and Anaerobic bands with target ranges, a below/within/above status per band, and the system's feedback phrase (e.g. AEROBIC_HIGH_SHORTAGE, BALANCED, ANAEROBIC_SHORTAGE)

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_hrv_trend`

Get HRV (Heart Rate Variability) trend over a date range: daily values plus period average. Single-day HRV is too noisy to act on; use this to spot baseline shifts signalling accumulated fatigue or recovery (a >10ms drop from the 7-day baseline warrants reducing load). Recommended range: 7-21 days. Maximum: 30 days. Fetched via Garmin's HRV range endpoint in a single API call (instead of one call per day) to stay within Cloudflare Workers' ~50 subrequest limit.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `start_date` | string | yes | — | Start date in YYYY-MM-DD format |
| `end_date` | string | yes | — | End date in YYYY-MM-DD format |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_vo2max_trend`

Get VO2 max trend over a date range from Garmin's FirstBeat estimates. Track whether training produces fitness gains over weeks; daily changes of <0.5 are noise, focus on the 4-6 week direction. Maximum: 90 days. Uses the max-metrics range endpoint in one API call; missing dates fall back to per-day training status capped at 30 extra calls (Cloudflare Workers allows ~50 subrequests per invocation). If no historical values exist, the current profile estimate is returned separately and is not represented as a trend point.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `start_date` | string | yes | — | Start date in YYYY-MM-DD format |
| `end_date` | string | yes | — | End date in YYYY-MM-DD format |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_respiration_trend`

Get overnight respiration rate trend over a date range. Elevated resting respiration versus personal baseline is an early warning for overreaching, illness, or poor recovery; use alongside HRV trend. Recommended range: 7-21 days. Maximum: 30 days (one API call per day, kept within Cloudflare Workers' ~50 subrequest limit).

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `start_date` | string | yes | — | Start date in YYYY-MM-DD format |
| `end_date` | string | yes | — | End date in YYYY-MM-DD format |

_Returns structured output (declares an MCP `outputSchema`)._

