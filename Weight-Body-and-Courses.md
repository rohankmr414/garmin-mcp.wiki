# Weight Body and Courses

Weigh-ins, body composition, blood pressure, hydration, women's health, GPX courses.

14 tools. Back to [[Home]].

- [`get_weigh_ins`](#get_weigh_ins)
- [`get_daily_weigh_ins`](#get_daily_weigh_ins)
- [`delete_weigh_ins`](#delete_weigh_ins)
- [`add_weigh_in`](#add_weigh_in)
- [`add_weigh_in_with_timestamps`](#add_weigh_in_with_timestamps)
- [`add_body_composition`](#add_body_composition)
- [`set_blood_pressure`](#set_blood_pressure)
- [`add_hydration_data`](#add_hydration_data)
- [`get_pregnancy_summary`](#get_pregnancy_summary)
- [`get_menstrual_data_for_date`](#get_menstrual_data_for_date)
- [`get_menstrual_calendar_data`](#get_menstrual_calendar_data)
- [`get_courses`](#get_courses)
- [`upload_course`](#upload_course)
- [`delete_course`](#delete_course)

---

### `get_weigh_ins`

Get weight measurements between specified dates

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `start_date` | string | yes | — | Start date in YYYY-MM-DD format |
| `end_date` | string | yes | — | End date in YYYY-MM-DD format |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_daily_weigh_ins`

Get weight measurements for a specific date

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

_Returns structured output (declares an MCP `outputSchema`)._

### `delete_weigh_ins`

**Writes to your Garmin account.**

Delete weight measurements for a specific date

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |
| `delete_all` | boolean | no | `true` | Whether to delete all measurements for the day |

_Returns structured output (declares an MCP `outputSchema`)._

### `add_weigh_in`

**Writes to your Garmin account.**

Add a new weight measurement

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `weight` | number | yes | — | Weight value |
| `unit_key` | `kg` \| `lbs` | no | `"kg"` | Unit of weight ('kg' or 'lbs') |

_Returns structured output (declares an MCP `outputSchema`)._

### `add_weigh_in_with_timestamps`

**Writes to your Garmin account.**

Add a new weight measurement with specific timestamps

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `weight` | number | yes | — | Weight value |
| `unit_key` | `kg` \| `lbs` | no | `"kg"` | Unit of weight ('kg' or 'lbs') |
| `date_timestamp` | string | no | — | Local timestamp in format YYYY-MM-DDThh:mm:ss |
| `gmt_timestamp` | string | no | — | GMT timestamp in format YYYY-MM-DDThh:mm:ss |

_Returns structured output (declares an MCP `outputSchema`)._

### `add_body_composition`

**Writes to your Garmin account.**

Add body composition data

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |
| `weight` | number | yes | — | Weight in kg |
| `percent_fat` | number | no | — | Body fat percentage |
| `percent_hydration` | number | no | — | Hydration percentage |
| `visceral_fat_mass` | number | no | — | Visceral fat mass |
| `bone_mass` | number | no | — | Bone mass |
| `muscle_mass` | number | no | — | Muscle mass |
| `basal_met` | number | no | — | Basal metabolic rate |
| `active_met` | number | no | — | Active metabolic rate |
| `physique_rating` | integer | no | — | Physique rating |
| `metabolic_age` | number | no | — | Metabolic age |
| `visceral_fat_rating` | integer | no | — | Visceral fat rating |
| `bmi` | number | no | — | Body Mass Index |

### `set_blood_pressure`

**Writes to your Garmin account.**

Set blood pressure values

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `systolic` | integer | yes | — | Systolic pressure (top number) |
| `diastolic` | integer | yes | — | Diastolic pressure (bottom number) |
| `pulse` | integer | yes | — | Pulse rate |
| `notes` | string | no | — | Optional notes |

### `add_hydration_data`

**Writes to your Garmin account.**

Add hydration data

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `value_in_ml` | integer | yes | — | Amount of liquid in milliliters (negative to subtract) |
| `cdate` | string | yes | — | Date in YYYY-MM-DD format |
| `timestamp` | string | yes | — | Timestamp in YYYY-MM-DDThh:mm:ss.sss format |

### `get_pregnancy_summary`

Get pregnancy summary data

_No parameters._

### `get_menstrual_data_for_date`

Get menstrual data for a specific date

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

### `get_menstrual_calendar_data`

Get menstrual calendar data between specified dates. Automatically chunks requests longer than 92 days, Garmin's server-side limit, and stitches the responses together.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `start_date` | string | yes | — | Start date in YYYY-MM-DD format |
| `end_date` | string | yes | — | End date in YYYY-MM-DD format |

### `get_courses`

List all courses saved on Garmin Connect. Returns a curated list of courses with id, name, distance, activity type and creation date.

_No parameters._

_Returns structured output (declares an MCP `outputSchema`)._

### `upload_course`

**Writes to your Garmin account.**

Upload a GPX course to Garmin Connect. The course can then be loaded onto the watch (sync or "Send to Device") and used as a navigation course or to build a PacePro strategy.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `gpx_content` | string | yes | — | The GPX file content as XML text. This server is remote and cannot read files from disk, so pass the full GPX XML here. |
| `course_name` | string | no | — | Override the course name. Defaults to the name parsed from the GPX file. |
| `activity_type` | string | no | `"running"` | One of running, cycling, hiking, walking, trail_running, mountain_biking, road_biking, gravel_cycling. Defaults to running. |
| `description` | string | no | — | Optional description shown on the course detail page. |

_Returns structured output (declares an MCP `outputSchema`)._

### `delete_course`

**Writes to your Garmin account.**

Delete a course from Garmin Connect.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `course_id` | integer | yes | — | ID of the course to delete (get IDs from get_courses) |

_Returns structured output (declares an MCP `outputSchema`)._

