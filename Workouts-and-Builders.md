# Workouts and Builders

Structured workouts: CRUD, scheduling, Garmin Coach, and high-level builders that emit valid workout JSON.

19 tools. Back to [[Home]].

- [`get_workouts`](#get_workouts)
- [`get_workout_by_id`](#get_workout_by_id)
- [`download_workout`](#download_workout)
- [`upload_workout`](#upload_workout)
- [`upload_workouts`](#upload_workouts)
- [`delete_workout`](#delete_workout)
- [`delete_workouts`](#delete_workouts)
- [`get_scheduled_workouts`](#get_scheduled_workouts)
- [`get_garmin_coach_workouts`](#get_garmin_coach_workouts)
- [`get_training_plan_workouts`](#get_training_plan_workouts)
- [`schedule_workout`](#schedule_workout)
- [`schedule_workouts`](#schedule_workouts)
- [`unschedule_workout`](#unschedule_workout)
- [`unschedule_workouts`](#unschedule_workouts)
- [`create_walk_run_workout`](#create_walk_run_workout)
- [`create_run_workout`](#create_run_workout)
- [`create_z2_walk_workout`](#create_z2_walk_workout)
- [`create_strength_workout`](#create_strength_workout)
- [`schedule_week`](#schedule_week)

---

### `get_workouts`

Get all workouts with curated summary list

Returns a count and list of workout summaries with essential metadata only.
For detailed workout information including segments, use get_workout_by_id.

_No parameters._

_Returns structured output (declares an MCP `outputSchema`)._

### `get_workout_by_id`

Get detailed information for a specific workout

Returns workout details including segments and step structure.

Accepts either:
- Numeric workout ID (from get_workouts, get_scheduled_workouts, or training-plan families that expose workout_id)
- Workout UUID (from adaptive Garmin Coach/training-plan workouts)

Rest-day UUIDs can resolve to a minimal record without a workout name or segments.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `workout_id` | number,string | yes | — | Workout ID (numeric) or UUID (for training plan workouts) |

_Returns structured output (declares an MCP `outputSchema`)._

### `download_workout`

Download a workout as a FIT file

Downloads the workout in FIT format. The binary data cannot be returned
directly through the MCP interface, but this confirms the workout is available.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `workout_id` | number | yes | — | ID of the workout to download |

_Returns structured output (declares an MCP `outputSchema`)._

### `upload_workout`

**Writes to your Garmin account.**

Upload a workout from JSON data

Creates a new workout in Garmin Connect from structured workout data.

IMPORTANT: Step types must use Garmin's DTO format:
- Use "ExecutableStepDTO" for regular steps (warmup, interval, cooldown, recovery)
- Use "RepeatGroupDTO" for repeat/interval groups with numberOfIterations.
  Always include endCondition with conditionTypeId 7 and conditionTypeKey
  "iterations"; omitting conditionTypeId causes the API to silently corrupt
  the repeat count.

IMPORTANT: Heart rate targets come in two forms:
- Named zone (e.g. Zone 2): set targetType to "heart.rate.zone" and use "zoneNumber" (1-5).
  Do NOT put the zone number in targetValueOne.
- Custom HR range (e.g. 105-143 bpm): set targetType to "heart.rate.zone" and use
  "targetValueOne" (low bpm) / "targetValueTwo" (high bpm). Do NOT set "zoneNumber".
  This matches Garmin Connect's "Custom" heart rate target.
For non-HR targets (pace, power, cadence), use targetValueOne/targetValueTwo directly.
Target values are fields on the workout step, alongside targetType; do not put
targetValueOne, targetValueTwo, or zoneNumber inside the targetType object.
Use either zoneNumber or targetValueOne/targetValueTwo, not both. Garmin silently
discards a custom range when a named zone is also present.

Note: a safety check converts targetValueOne 1-5 to zoneNumber when zoneNumber is missing,
to catch the common mistake of putting a zone index in targetValueOne. Typical bpm values
(e.g. 105, 143) are not affected.

IMPORTANT: Target type IDs and keys must match Garmin's canonical mapping.
Garmin treats workoutTargetTypeId as authoritative, so mismatches are rejected
before upload. Known mappings:
- workoutTargetTypeId 1  -> "no.target"
- workoutTargetTypeId 2  -> "power.zone"  (cycling power zone 1-7, use zoneNumber)
- workoutTargetTypeId 4  -> "heart.rate.zone"
- workoutTargetTypeId 6  -> "pace.zone" (running/swim) OR "power.between" (cycling)

IMPORTANT: For cycling power targets use the correct target type:
- Power zone (zone 1-7 based on FTP %): use workoutTargetTypeId 2, key "power.zone",
  and "zoneNumber" (1-7).
- Absolute watt range (e.g. 200-250 W): use workoutTargetTypeId 6, key "power.between",
  and "targetValueOne" (low watts) / "targetValueTwo" (high watts).
Using workoutTargetTypeId 2 with key "power.between" is a silent Garmin bug: the
workout uploads but Garmin stores it as "power.zone" and the intent is lost.

Use {"workoutTargetTypeId": 4, "workoutTargetTypeKey": "heart.rate.zone"} with
targetValueOne/targetValueTwo for custom heart-rate ranges.

IMPORTANT: Sport type IDs for workouts (different from activity API!):
- 1 = running, 2 = cycling, 5 = strength_training, 6 = cardio, 11 = walking

IMPORTANT: End condition IDs and keys must match Garmin's canonical mapping.
Garmin treats conditionTypeId as authoritative, so mismatches such as
{"conditionTypeId": 4, "conditionTypeKey": "heart.rate"} are rejected before
upload because Garmin would interpret them as "calories". Use
{"conditionTypeId": 6, "conditionTypeKey": "heart.rate"} for heart-rate
end conditions.

**Available Templates:**
Instead of building workout JSON from scratch, you can use these MCP resources as starting points:
- workout://templates/simple-run - Basic warmup/run/cooldown structure
- workout://templates/interval-running - Interval training with repeat groups
- workout://templates/tempo-run - Tempo run with heart rate zone targets
- workout://templates/strength-circuit - Strength training with exercises, reps, rest
- workout://reference/structure - Complete JSON structure reference with all fields

Access these resources using your MCP client's resource reading capability, modify the template
as needed, and pass the resulting JSON as the workout_data parameter.

**Strength training workouts** require these additional fields on each exercise step:
- "category": exercise category (e.g. "BENCH_PRESS", "PULL_UP", "CURL", "SHOULDER_PRESS",
  "ROW", "SQUAT", "DEADLIFT", "TRICEPS_EXTENSION", "PLANK", "LUNGE", "CARDIO")
- "exerciseName": specific exercise (e.g. "BARBELL_BENCH_PRESS", "PULL_UP",
  "DUMBBELL_BICEPS_CURL", "DUMBBELL_SHOULDER_PRESS", "BENT_OVER_ROW_WITH_DUMBELL",
  "BODY_WEIGHT_DIP", "BARBELL_SQUAT", "BARBELL_DEADLIFT")
- "weightValue" (optional): weight as number (e.g. 24.0)
- "weightUnit" (optional): {"unitId": 8, "unitKey": "kilogram", "factor": 1000.0}
Use endCondition reps (conditionTypeId: 10) for exercises, rest (stepTypeId: 5) between sets.

Example running workout with HR zone target:
{
    "workoutName": "My Workout",
    "sportType": {"sportTypeId": 1, "sportTypeKey": "running"},
    "workoutSegments": [{
        "segmentOrder": 1,
        "sportType": {"sportTypeId": 1, "sportTypeKey": "running"},
        "workoutSteps": [{
            "type": "ExecutableStepDTO",
            "stepOrder": 1,
            "stepType": {"stepTypeId": 3, "stepTypeKey": "interval"},
            "endCondition": {"conditionTypeId": 2, "conditionTypeKey": "time"},
            "endConditionValue": 1200.0,
            "targetType": {"workoutTargetTypeId": 4, "workoutTargetTypeKey": "heart.rate.zone"},
            "zoneNumber": 3
        }]
    }]
}

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `workout_data` | object | yes | — | Dictionary containing workout structure (workoutName, sportType, workoutSegments with workoutSteps, etc.) |

_Returns structured output (declares an MCP `outputSchema`)._

### `upload_workouts`

**Writes to your Garmin account.**

Upload multiple workouts from JSON data in a single call

Creates multiple new workouts in Garmin Connect. Each item in the list
uses the same structure as upload_workout.

IMPORTANT: Step types must use Garmin's DTO format:
- Use "ExecutableStepDTO" for regular steps (warmup, interval, cooldown, recovery)
- Use "RepeatGroupDTO" for repeat/interval groups with numberOfIterations.
  Always include endCondition with conditionTypeId 7 and conditionTypeKey
  "iterations"; omitting conditionTypeId causes the API to silently corrupt
  the repeat count.

IMPORTANT: For named heart rate zone targets, use "zoneNumber" (1-5), NOT targetValueOne/targetValueTwo.
For custom heart-rate ranges, use targetType {"workoutTargetTypeId": 4,
"workoutTargetTypeKey": "heart.rate.zone"} with targetValueOne/targetValueTwo.
Target values belong on the workout step, alongside targetType, not inside it.
For cycling power zone targets (zone-based), use workoutTargetTypeId 2, key "power.zone".
For cycling absolute watt range targets, use workoutTargetTypeId 6, key "power.between",
with targetValueOne (low watts) and targetValueTwo (high watts).
Target type IDs and keys must match Garmin's canonical mapping.

IMPORTANT: End condition IDs and keys must match Garmin's canonical mapping.
Garmin treats conditionTypeId as authoritative, so mismatches are rejected before upload.

Max 40 workouts per call.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `workouts` | array<object> | yes | — | List of workout dictionaries, each containing workout structure (name, sport type, segments, etc.) — same format as upload_workout |

_Returns structured output (declares an MCP `outputSchema`)._

### `delete_workout`

**Writes to your Garmin account.**

Delete a workout from Garmin Connect

Permanently removes a workout from your Garmin Connect workout library.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `workout_id` | number | yes | — | ID of the workout to delete (get IDs from get_workouts) |

_Returns structured output (declares an MCP `outputSchema`)._

### `delete_workouts`

**Writes to your Garmin account.**

Delete multiple workouts from Garmin Connect in a single call

Permanently removes multiple workouts from your Garmin Connect workout library.
Max 40 workout IDs per call.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `workout_ids` | array<number> | yes | — | List of workout IDs to delete (get IDs from get_workouts) |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_scheduled_workouts`

Get scheduled workouts between two dates with curated summary list

Returns workouts that have been scheduled on the Garmin Connect calendar,
including their scheduled dates and completion status.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `start_date` | string | yes | — | Start date in YYYY-MM-DD format |
| `end_date` | string | yes | — | End date in YYYY-MM-DD format |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_garmin_coach_workouts`

Get Garmin Coach workouts around the given date

Returns workouts from the active Garmin Coach/training plan, including
plan metadata, workout identifiers, dates, sport, duration, completion
status, rest days, race days, and workout intent when Garmin provides
them. Adaptive plans expose only Garmin's currently generated window,
typically the current week; future dates may return no workouts even
while a plan is active. The count includes rest-day entries.

Garmin's standalone Daily Suggested Workouts are generated on compatible
devices. As of July 31, 2026, no supported or known Garmin Connect
web/API endpoint returns the device's upcoming DSW schedule. This tool
returns Garmin Coach/training-plan workouts and does not synthesize
device-generated suggestions.

This is the preferred tool for Garmin Coach requests. The legacy
get_training_plan_workouts tool returns the same data; do not call both.

Adaptive Coach plans typically expose workout_uuid; other plan families
may expose numeric workout_id. Pass whichever identifier is present to
get_workout_by_id. Rest-day UUIDs may return minimal detail without
workout segments.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `calendar_date` | string | yes | — | Reference date in YYYY-MM-DD format (returns week's workouts) |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_training_plan_workouts`

Compatibility alias for get_garmin_coach_workouts

Prefer get_garmin_coach_workouts for new requests. This legacy tool
returns the same Garmin Coach/training-plan data; do not call both for
one request. Adaptive plans expose only Garmin's currently generated
window, typically the current week; future dates may return no workouts
even while a plan is active.

Adaptive training plans typically expose workout_uuid; other plan
families may expose numeric workout_id. Pass whichever identifier is
present to get_workout_by_id. The returned count includes rest days.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `calendar_date` | string | yes | — | Reference date in YYYY-MM-DD format (returns week's workouts) |

_Returns structured output (declares an MCP `outputSchema`)._

### `schedule_workout`

**Writes to your Garmin account.**

Schedule a workout to a specific calendar date

This adds an existing workout from your Garmin workout library
to your Garmin Connect calendar on the specified date.

Idempotent: if the workout is already scheduled for that date, this
is a no-op that reports success without creating a duplicate entry.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `workout_id` | number | yes | — | ID of the workout to schedule (get IDs from get_workouts) |
| `calendar_date` | string | yes | — | Date to schedule the workout in YYYY-MM-DD format |

_Returns structured output (declares an MCP `outputSchema`)._

### `schedule_workouts`

**Writes to your Garmin account.**

Schedule multiple workouts to specific calendar dates

This adds workouts to your Garmin Connect calendar in a single call.
Each item can either reference an existing workout by ID, or provide
inline workout_data to upload-and-schedule in one step.

Idempotent per item: an already-scheduled workout is reported as success
without creating a duplicate entry. Max 40 items per call.

Examples:
    Schedule existing workouts by ID:
    [{"workout_id": 123456, "calendar_date": "2024-01-15"},
     {"workout_id": 789012, "calendar_date": "2024-01-17"}]

    Upload and schedule inline:
    [{"calendar_date": "2024-01-15", "workout_data": {"workoutName": "Easy Run", ...}},
     {"workout_id": 789012, "calendar_date": "2024-01-17"}]

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `schedules` | array<object> | yes | — | List of schedules, each with: calendar_date (YYYY-MM-DD, required); workout_id (number, required unless workout_data is provided); workout_data (object, optional inline workout JSON to upload first then schedule — same structure and target-value rules as upload_workout) |

_Returns structured output (declares an MCP `outputSchema`)._

### `unschedule_workout`

**Writes to your Garmin account.**

Remove a scheduled workout from the Garmin Connect calendar

Deletes a calendar entry without deleting the underlying workout
template — the workout stays in your library and can be re-scheduled.

IMPORTANT: scheduled_workout_id is the calendar-entry id, which is
different from the workout's id. Get it from get_scheduled_workouts
(the "scheduled_workout_id" field), not from get_workouts.

Note: the scheduled-workouts listing is an eventually-consistent index.
If you just scheduled this workout, allow a moment before unscheduling
so the id is available.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `scheduled_workout_id` | number | yes | — | Calendar-entry id from get_scheduled_workouts |

_Returns structured output (declares an MCP `outputSchema`)._

### `unschedule_workouts`

**Writes to your Garmin account.**

Remove multiple scheduled workouts from the Garmin Connect calendar

Deletes multiple calendar entries in a single call. The underlying
workout templates are left intact in your library.

IMPORTANT: each id is a calendar-entry id (the "scheduled_workout_id"
field from get_scheduled_workouts), not a workout id.

Max 40 ids per call.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `scheduled_workout_ids` | array<number> | yes | — | List of calendar-entry ids from get_scheduled_workouts |

_Returns structured output (declares an MCP `outputSchema`)._

### `create_walk_run_workout`

**Writes to your Garmin account.**

Create a walk/run interval workout and upload it to Garmin Connect.

Builds the internal Garmin JSON automatically and returns the new workout ID.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `name` | string | yes | — | Workout name (e.g. "W3 Mié 2:2") |
| `run_seconds` | integer | yes | — | Duration of each run interval in seconds |
| `walk_seconds` | integer | yes | — | Duration of each walk/recovery interval in seconds |
| `repeats` | integer | yes | — | Number of run/walk repetitions |
| `warmup_min` | integer | yes | — | Warmup duration in minutes |
| `cooldown_min` | integer | yes | — | Cooldown duration in minutes |
| `hr_zone` | string | no | `"Z3"` | Target heart-rate zone (Z1-Z5, default Z3) |

_Returns structured output (declares an MCP `outputSchema`)._

### `create_run_workout`

**Writes to your Garmin account.**

Create a continuous run workout and upload it to Garmin Connect.

Builds a single uninterrupted run interval with warmup and cooldown walks.

Targets a named Garmin heart-rate zone by default. Named zones (Z1-Z5)
don't line up with every real training target — e.g. a 136-148 bpm
Zone 2 goal straddles Garmin's Z2 (118-137) and Z3 (138-157). Pass
hr_min and hr_max together to target that exact bpm range instead;
the watch will then show "in range" only for the range you actually
want, not a whole zone that over- or under-shoots it.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `name` | string | yes | — | Workout name (e.g. "Step 8 - 30min continuous") |
| `run_seconds` | integer | yes | — | Duration of the run in seconds |
| `warmup_min` | integer | yes | — | Warmup walk duration in minutes |
| `cooldown_min` | integer | yes | — | Cooldown walk duration in minutes |
| `hr_zone` | string | no | `"Z3"` | Target heart-rate zone (Z1-Z5, default Z3). Ignored if hr_min/hr_max are given. |
| `hr_min` | integer | no | — | Optional custom target heart rate range, minimum bpm (must be given with hr_max) |
| `hr_max` | integer | no | — | Optional custom target heart rate range, maximum bpm (must be given with hr_min) |

_Returns structured output (declares an MCP `outputSchema`)._

### `create_z2_walk_workout`

**Writes to your Garmin account.**

Create a steady Z2 walking workout and upload it to Garmin Connect.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `name` | string | yes | — | Workout name |
| `duration_min` | integer | yes | — | Main walking block duration in minutes |
| `hr_min` | integer | yes | — | Minimum heart rate in bpm (used for description; target is Z2) |
| `hr_max` | integer | yes | — | Maximum heart rate in bpm (used for description; target is Z2) |

_Returns structured output (declares an MCP `outputSchema`)._

### `create_strength_workout`

**Writes to your Garmin account.**

Create a strength workout and upload it to Garmin Connect.

Each exercise becomes a reps-based step. The name is kept in the step
description; it is also sent as exerciseName, which Garmin only retains when
it matches one of its own exercise keys (e.g. "FARMERS_CARRY").

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `name` | string | yes | — | Workout name |
| `exercises` | array<object> | yes | — | List of dicts with keys: name, sets, reps, rest_seconds and an optional category. Category is omitted from the payload when not given; Garmin accepts that. When given it must be one of Garmin's exercise categories (e.g. SQUAT, DEADLIFT, PUSH_UP, CARRY, SLED) — anything else, including "UNASSIGNED" and "OTHER", is rejected with 400 Invalid category. Full list: https://connect.garmin.com/web-data/exercises/Exercises.json |

_Returns structured output (declares an MCP `outputSchema`)._

### `schedule_week`

**Writes to your Garmin account.**

Schedule a list of workouts for the week in a single call.

Idempotent: if a workout is already scheduled for that date, it is
reported as already scheduled and the POST is skipped (avoids
duplicating calendar entries).

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `week` | array<object> | yes | — | List of dicts with keys: date (YYYY-MM-DD), workout_id (number) |

_Returns structured output (declares an MCP `outputSchema`)._

