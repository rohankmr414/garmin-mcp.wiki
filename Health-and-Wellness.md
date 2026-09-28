# Health and Wellness

Daily stats, sleep, heart rate, stress, SpO2, body battery, steps, respiration — full data and lightweight summaries.

30 tools. Back to [[Home]].

- [`get_stats`](#get_stats)
- [`get_user_summary`](#get_user_summary)
- [`get_body_composition`](#get_body_composition)
- [`get_stats_and_body`](#get_stats_and_body)
- [`get_steps_data`](#get_steps_data)
- [`get_daily_steps`](#get_daily_steps)
- [`get_training_readiness`](#get_training_readiness)
- [`get_body_battery`](#get_body_battery)
- [`get_body_battery_events`](#get_body_battery_events)
- [`get_blood_pressure`](#get_blood_pressure)
- [`get_floors`](#get_floors)
- [`get_rhr_day`](#get_rhr_day)
- [`get_heart_rates`](#get_heart_rates)
- [`get_heart_rates_summary`](#get_heart_rates_summary)
- [`get_hydration_data`](#get_hydration_data)
- [`get_sleep_data`](#get_sleep_data)
- [`get_sleep_summary`](#get_sleep_summary)
- [`get_sleep_range`](#get_sleep_range)
- [`get_stress_data`](#get_stress_data)
- [`get_stress_summary`](#get_stress_summary)
- [`get_respiration_data`](#get_respiration_data)
- [`get_respiration_summary`](#get_respiration_summary)
- [`get_spo2_data`](#get_spo2_data)
- [`get_all_day_stress`](#get_all_day_stress)
- [`get_all_day_events`](#get_all_day_events)
- [`get_lifestyle_logging_data`](#get_lifestyle_logging_data)
- [`get_weekly_steps`](#get_weekly_steps)
- [`get_weekly_stress`](#get_weekly_stress)
- [`get_weekly_intensity_minutes`](#get_weekly_intensity_minutes)
- [`get_morning_training_readiness`](#get_morning_training_readiness)

---

### `get_stats`

Get daily activity stats with curated essential metrics. Returns a summary of daily health and activity data including steps, calories, heart rate, stress, body battery, and sleep metrics.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_user_summary`

Get user summary data (compatible with garminconnect-ha)

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

### `get_body_composition`

Get body composition data for a single date or date range

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `start_date` | string | yes | — | Date in YYYY-MM-DD format or start date if end_date provided |
| `end_date` | string | no | — | Optional end date in YYYY-MM-DD format for date range |

### `get_stats_and_body`

Get stats and body composition data

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

### `get_steps_data`

Get detailed steps data with 15-minute intervals. Note: This returns full interval data (~14KB). For a compact summary, use get_stats() which includes total_steps.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

### `get_daily_steps`

Get steps data for a date range

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `start_date` | string | yes | — | Start date in YYYY-MM-DD format |
| `end_date` | string | yes | — | End date in YYYY-MM-DD format |

### `get_training_readiness`

Get training readiness data with curated metrics. Returns training readiness score and contributing factors.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_body_battery`

Get body battery data with events

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `start_date` | string | yes | — | Start date in YYYY-MM-DD format |
| `end_date` | string | yes | — | End date in YYYY-MM-DD format |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_body_battery_events`

Get body battery events data

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

### `get_blood_pressure`

Get blood pressure data

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `start_date` | string | yes | — | Start date in YYYY-MM-DD format |
| `end_date` | string | yes | — | End date in YYYY-MM-DD format |

### `get_floors`

Get floors climbed data

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

### `get_rhr_day`

Get resting heart rate data

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

### `get_heart_rates`

Get full heart rate time-series data. Note: This returns detailed 2-minute interval data (~25KB). For a compact summary, use get_heart_rates_summary().

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

### `get_heart_rates_summary`

Get heart rate summary with essential metrics (lightweight version). Returns a compact summary (~500 bytes) instead of full time-series data (~25KB). Ideal for daily health checkups and LLM integrations.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_hydration_data`

Get hydration data

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

### `get_sleep_data`

Get full sleep data with all details. Note: This returns detailed sleep data (~50KB). For a compact summary, use get_sleep_summary().

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

### `get_sleep_summary`

Get sleep summary with only essential metrics (lightweight version). This endpoint returns a compact summary of sleep data (~350 bytes) instead of the full granular data (~50KB). Ideal for daily health checkups and LLM integrations where the full time-series data would overwhelm the context window.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_sleep_range`

Get per-night sleep summaries for a date range in ONE call — sleep score, stages (deep/light/REM/awake), duration, resting HR, overnight HRV, respiration, body-battery change. Use this for bulk or trend queries (e.g. the last 30 days) instead of calling get_sleep_data once per day, which returns ~50KB of minute-level detail per night. For a single night's full hypnogram, use get_sleep_data.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `start_date` | string | yes | — | Start date in YYYY-MM-DD format |
| `end_date` | string | yes | — | End date in YYYY-MM-DD format |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_stress_data`

Get full stress time-series data. Note: This returns detailed interval data (~35KB) including body battery. For a compact summary, use get_stress_summary().

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

### `get_stress_summary`

Get stress summary with essential metrics (lightweight version). Returns a compact summary (~400 bytes) instead of full time-series data (~35KB). Ideal for daily health checkups and LLM integrations.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_respiration_data`

Get full respiration time-series data. Note: This returns detailed interval data (~20KB). For a compact summary, use get_respiration_summary().

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

### `get_respiration_summary`

Get respiration summary with essential metrics (lightweight version). Returns a compact summary (~300 bytes) instead of full time-series data (~20KB).

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_spo2_data`

Get SpO2 (blood oxygen) data

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_all_day_stress`

Get all-day stress data

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

### `get_all_day_events`

Get daily wellness events data

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

### `get_lifestyle_logging_data`

Get lifestyle logging data for a specific date. Returns lifestyle logging data which allows users to track behaviors and their impact on health metrics.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

### `get_weekly_steps`

Get weekly step data aggregates. Returns weekly step totals for the specified number of weeks ending at end_date.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `end_date` | string | yes | — | End date in YYYY-MM-DD format |
| `weeks` | integer | no | `4` | Number of weeks to fetch (default 4, max 52) |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_weekly_stress`

Get weekly stress data aggregates. Returns weekly stress values for the specified number of weeks ending at end_date.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `end_date` | string | yes | — | End date in YYYY-MM-DD format |
| `weeks` | integer | no | `4` | Number of weeks to fetch (default 4, max 52) |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_weekly_intensity_minutes`

Get weekly intensity minutes data aggregates. Returns weekly intensity minutes (moderate and vigorous) for the specified number of weeks ending at end_date.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `end_date` | string | yes | — | End date in YYYY-MM-DD format |
| `weeks` | integer | no | `4` | Number of weeks to fetch (default 4, max 52) |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_morning_training_readiness`

Get morning training readiness score. Returns the morning training readiness assessment, which evaluates recovery status and readiness to train based on overnight metrics.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

_Returns structured output (declares an MCP `outputSchema`)._

