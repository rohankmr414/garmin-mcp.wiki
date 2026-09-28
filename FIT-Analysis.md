# FIT Analysis

Download and parse FIT files: power analysis, power-duration curve, W/kg, raw file export.

4 tools. Back to [[Home]].

- [`get_activity_fit_data`](#get_activity_fit_data)
- [`get_power_duration_curve`](#get_power_duration_curve)
- [`download_activity_file`](#download_activity_file)
- [`set_fit_download_dir`](#set_fit_download_dir)

---

### `get_activity_fit_data`

Download and parse the FIT file for an activity: session and lap data plus power analysis (normalized power, variability index, power duration curve, W/kg). Remote port: advanced Di2 shift/climb/HRV analytics from the original local server are not included; use include_records for downsampled raw records.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `activity_id` | string,number | yes | — | Activity/entity id |
| `include_records` | boolean | no | `false` | Include up to 500 downsampled records |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_power_duration_curve`

Season-best power duration curve across recent cycling activities, with an FTP estimate (95% of best 20min). Remote port: num_activities capped at 15 (was 20) for the serverless request budget.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `num_activities` | integer | no | `10` |  |
| `activity_type` | string | no | `"cycling"` | Only cycling-type activities are analyzed |

_Returns structured output (declares an MCP `outputSchema`)._

### `download_activity_file`

Download an activity file. Remote port: instead of writing to disk, returns the file inline — fit as base64, gpx/tcx/csv as text. Large files are refused with their size.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `activity_id` | string,number | yes | — | Activity/entity id |
| `format` | `fit` \| `gpx` \| `tcx` \| `csv` | no | `"fit"` |  |

_Returns structured output (declares an MCP `outputSchema`)._

### `set_fit_download_dir`

**Writes to your Garmin account.**

Set the default download directory (no-op on this remote deployment; kept for compatibility with the original local server)

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `path` | string | yes | — |  |

_Returns structured output (declares an MCP `outputSchema`)._

