# Activity Management

List, inspect, edit, create, upload and delete activities.

24 tools. Back to [[Home]].

- [`get_activities_by_date`](#get_activities_by_date)
- [`get_activities_fordate`](#get_activities_fordate)
- [`get_activity`](#get_activity)
- [`set_activity_name`](#set_activity_name)
- [`set_activity_type`](#set_activity_type)
- [`set_activity_description`](#set_activity_description)
- [`set_activity_event_type`](#set_activity_event_type)
- [`set_perceived_effort`](#set_perceived_effort)
- [`set_activity_feel`](#set_activity_feel)
- [`get_activity_splits`](#get_activity_splits)
- [`get_activity_typed_splits`](#get_activity_typed_splits)
- [`get_activity_split_summaries`](#get_activity_split_summaries)
- [`get_activity_weather`](#get_activity_weather)
- [`get_activity_hr_in_timezones`](#get_activity_hr_in_timezones)
- [`get_activity_power_in_timezones`](#get_activity_power_in_timezones)
- [`get_activity_gear`](#get_activity_gear)
- [`get_activity_exercise_sets`](#get_activity_exercise_sets)
- [`count_activities`](#count_activities)
- [`get_activities`](#get_activities)
- [`create_manual_activity`](#create_manual_activity)
- [`get_activity_types`](#get_activity_types)
- [`upload_activity`](#upload_activity)
- [`create_activity_with_hr`](#create_activity_with_hr)
- [`delete_activity`](#delete_activity)

---

### `get_activities_by_date`

Get activities between specified dates with pagination support.

For accounts with large activity histories, broad date ranges can return thousands of activities in a single response. Use page and page_size to retrieve activities in manageable chunks and avoid "result too large" errors. Activities are ordered newest-first.

Pagination: when has_more is true the response includes next_page — pass that value as page on the next call to retrieve the following page. Repeat until has_more is false.

Note: total_count for a date range is not available from the Garmin API without fetching all results. Use has_more / next_page to walk pages.

Each activity includes an event_type field with values such as:
  - "race"          — explicitly tagged as a race by the user
  - "training"      — explicitly tagged as a training activity
  - "uncategorized" — no event type set; common for Peloton imports and untagged outdoor runs. Distinct from "training": filter for races with event_type == "race" rather than excluding "training", since many non-race activities appear as "uncategorized" not "training"
  - field absent    — API returned no eventType for this activity; not observed in practice in any activity back to 2012 (oldest activities sampled on this account)

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `start_date` | string | yes | — | Start date in YYYY-MM-DD format |
| `end_date` | string | yes | — | End date in YYYY-MM-DD format |
| `activity_type` | string | no | `""` | Optional activity type filter (e.g., cycling, running, swimming) |
| `page` | integer | no | `0` | Zero-based page number (default 0) |
| `page_size` | integer | no | `100` | Number of activities per page, max 200 (default 100) |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_activities_fordate`

Get activities for a specific date

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_activity`

Get detailed information for a single activity.

Returns a comprehensive summary including timing, distance, heart rate, elevation, training effect, and an event_type field. Common event_type values: "race", "training", "uncategorized" (no event type set by the user). The field is omitted for very old activities that pre-date event type support in the Garmin API.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `activity_id` | string,number | yes | — | ID of the activity to retrieve |

_Returns structured output (declares an MCP `outputSchema`)._

### `set_activity_name`

**Writes to your Garmin account.**

Set or update the name of an activity.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `activity_id` | string,number | yes | — | ID of the activity to update |
| `activity_name` | string | yes | — | New activity name |

_Returns structured output (declares an MCP `outputSchema`)._

### `set_activity_type`

**Writes to your Garmin account.**

Change the activity type (sport) of an activity.

Useful for reclassifying a mislabelled activity, e.g. flipping a run logged as 'trail_running' to 'running', or a 'treadmill_running' walk to 'treadmill_walking'. Call get_activity_types to see all valid type keys.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `activity_id` | string,number | yes | — | ID of the activity to update |
| `type_key` | string | yes | — | Target activity type key (e.g. 'running', 'trail_running', 'treadmill_running', 'cycling', 'lap_swimming') |

_Returns structured output (declares an MCP `outputSchema`)._

### `set_activity_description`

**Writes to your Garmin account.**

Set or update the free-text description (notes) of an activity.

This is the notes field shown on the activity page — useful for recording how a session felt, kit used, conditions, niggles, etc. Pass an empty string to clear an existing description.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `activity_id` | string,number | yes | — | ID of the activity to update |
| `description` | string | yes | — | New description text (empty string clears it) |

_Returns structured output (declares an MCP `outputSchema`)._

### `set_activity_event_type`

**Writes to your Garmin account.**

Set the event type of an activity.

Event type categorises the activity's purpose. Valid keys: race, recreation, specialEvent, training, transportation, touring, geocaching, fitness, uncategorized.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `activity_id` | string,number | yes | — | ID of the activity to update |
| `event_type` | string | yes | — | Target event type key (e.g. 'race', 'training') |

_Returns structured output (declares an MCP `outputSchema`)._

### `set_perceived_effort`

**Writes to your Garmin account.**

Set the perceived effort (RPE) for an activity.

Mirrors Garmin Connect's 'Perceived Effort' rating on a 0-10 scale, where 0 clears the rating. Internally Garmin stores this multiplied by 10 (so RPE 7 is stored as 70); this tool handles the conversion.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `activity_id` | string,number | yes | — | ID of the activity to update |
| `rpe` | number | yes | — | Perceived effort from 0 to 10 (0 clears the rating) |

_Returns structured output (declares an MCP `outputSchema`)._

### `set_activity_feel`

**Writes to your Garmin account.**

Set how an activity felt ('How did you feel?').

Mirrors Garmin Connect's 5-point feel rating, stored as one of:
  0   = very tired / poor
  25  = tired
  50  = normal
  75  = good
  100 = strong
Higher is better.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `activity_id` | string,number | yes | — | ID of the activity to update |
| `feel` | integer | yes | — | One of 0, 25, 50, 75, 100 |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_activity_splits`

Get splits for an activity

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `activity_id` | string,number | yes | — | ID of the activity to retrieve splits for |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_activity_typed_splits`

Get typed splits for an activity

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `activity_id` | string,number | yes | — | ID of the activity to retrieve typed splits for |

### `get_activity_split_summaries`

Get split summaries for an activity

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `activity_id` | string,number | yes | — | ID of the activity to retrieve split summaries for |

### `get_activity_weather`

Get weather data for an activity.

Garmin's weather endpoint returns temperatures in Fahrenheit (from the weather-station source) with no unit indicator, regardless of account settings. This tool converts them to the account's display unit: metric accounts get Celsius, statute_us accounts keep Fahrenheit. The temperature_unit field ("F" or "C") states which unit was returned.

Wind speed, unlike temperature, is already returned in the account's display unit (km/h for metric, mph for statute_us), so it is passed through unconverted and labeled via the wind_speed_unit field.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `activity_id` | string,number | yes | — | ID of the activity to retrieve weather data for |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_activity_hr_in_timezones`

Get heart rate data in different time zones for an activity

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `activity_id` | string,number | yes | — | ID of the activity to retrieve heart rate time zone data for |

### `get_activity_power_in_timezones`

Get power distribution across training zones for an activity.

Returns time spent in each power zone with watt thresholds and duration. Requires a power meter. Zones are based on the athlete's FTP configured in Garmin Connect.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `activity_id` | string,number | yes | — | ID of the activity to retrieve power zone data for |

### `get_activity_gear`

Get gear data used for an activity

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `activity_id` | string,number | yes | — | ID of the activity to retrieve gear data for |

### `get_activity_exercise_sets`

Get exercise sets for strength training activities

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `activity_id` | string,number | yes | — | ID of the activity to retrieve exercise sets for |

### `count_activities`

Get total count of activities in the user's Garmin account

Returns the total number of activities recorded.

_No parameters._

_Returns structured output (declares an MCP `outputSchema`)._

### `get_activities`

Get activities with pagination support.

Retrieves a paginated list of activities ordered newest-first. Use this for browsing through large activity lists when you do not need to filter by date range, or as a complement to get_activities_by_date.

Each activity includes an event_type field. Common values: "race", "training", "uncategorized" (no event type set by the user — common for Peloton imports and untagged runs). Filter for races with event_type == "race" rather than excluding "training", as many non-race activities appear as "uncategorized" rather than "training".

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `start` | integer | no | `0` | Starting index (default 0) |
| `limit` | integer | no | `20` | Maximum number of activities to return (default 20, max 100) |

_Returns structured output (declares an MCP `outputSchema`)._

### `create_manual_activity`

**Writes to your Garmin account.**

Log a manual activity in Garmin Connect — useful for activities done without a watch.

The type_key must match a Garmin activity type. Use get_activity_types to see the full list. Common values: yoga, strength_training, meditation, indoor_cycling, pilates, bouldering, fitness_equipment.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `type_key` | string | yes | — | Activity type key (e.g. "yoga", "strength_training") |
| `date` | string | yes | — | Date of the activity in YYYY-MM-DD format |
| `duration_minutes` | integer | yes | — | Duration of the activity in minutes |
| `start_time` | string | no | `"09:00"` | Start time as HH:MM (24-hour, default 09:00) |
| `activity_name` | string | no | `""` | Optional title; defaults to the type_key if not provided |
| `distance_km` | number | no | `0` | Distance in kilometres (default 0.0 for non-distance activities) |
| `time_zone` | string | no | `"UTC"` | IANA time zone for the activity (default UTC) |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_activity_types`

Get all available activity types

Returns a list of all activity types supported by Garmin Connect, useful for filtering activities by type.

_No parameters._

_Returns structured output (declares an MCP `outputSchema`)._

### `upload_activity`

**Writes to your Garmin account.**

Upload an activity file to Garmin Connect (FIT, TCX, or GPX). Garmin ingests the file and creates the activity with its full data — heart rate, GPS, cadence, etc. This is the only way to add time-series data (unlike create_manual_activity, which stores summary numbers only).

For TCX/GPX pass the XML as text in `content`; for FIT pass base64 in `content_base64`.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `filename` | string | yes | — | File name with extension, e.g. "run.tcx", "ride.gpx", "activity.fit" |
| `content` | string | no | — | File content as text (TCX or GPX XML) |
| `content_base64` | string | no | — | File content as base64 (FIT binary) |

_Returns structured output (declares an MCP `outputSchema`)._

### `create_activity_with_hr`

**Writes to your Garmin account.**

Create an activity from heart-rate samples — e.g. backfilling an old workout done without a watch, with real HR data. Builds a TCX with the HR track and uploads it, so Garmin shows an actual HR graph and zones (not just an average).

TCX supports only Running / Biking / Other sport granularity; rename or re-type afterward with set_activity_name / set_activity_type.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `start_time` | string | yes | — | Activity start as ISO 8601, e.g. 2026-08-01T09:00:00Z |
| `sport` | `running` \| `cycling` \| `other` | no | `"other"` |  |
| `samples` | array<object> | yes | — | Heart-rate samples across the activity |
| `distance_meters` | number | no | `0` | Optional total distance in meters |

_Returns structured output (declares an MCP `outputSchema`)._

### `delete_activity`

**Writes to your Garmin account.**

Permanently delete an activity from Garmin Connect by id. Cannot be undone.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `activity_id` | string,number | yes | — | Activity/entity id |

