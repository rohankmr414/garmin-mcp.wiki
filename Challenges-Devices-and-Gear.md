# Challenges Devices and Gear

Badges, personal records, challenges, race predictions, device settings and alarms, gear.

18 tools. Back to [[Home]].

- [`get_goals`](#get_goals)
- [`get_personal_record`](#get_personal_record)
- [`get_earned_badges`](#get_earned_badges)
- [`get_adhoc_challenges`](#get_adhoc_challenges)
- [`get_available_badge_challenges`](#get_available_badge_challenges)
- [`get_badge_challenges`](#get_badge_challenges)
- [`get_non_completed_badge_challenges`](#get_non_completed_badge_challenges)
- [`get_race_predictions`](#get_race_predictions)
- [`get_inprogress_virtual_challenges`](#get_inprogress_virtual_challenges)
- [`get_devices`](#get_devices)
- [`get_device_last_used`](#get_device_last_used)
- [`get_device_settings`](#get_device_settings)
- [`get_primary_training_device`](#get_primary_training_device)
- [`get_device_solar_data`](#get_device_solar_data)
- [`get_device_alarms`](#get_device_alarms)
- [`get_gear`](#get_gear)
- [`add_gear_to_activity`](#add_gear_to_activity)
- [`remove_gear_from_activity`](#remove_gear_from_activity)

---

### `get_goals`

Get Garmin Connect goals (active, future, or past)

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `goal_type` | `active` \| `future` \| `past` | no | `"active"` | Type of goals to retrieve. Options: "active", "future", or "past" |

### `get_personal_record`

Get personal records for user

_No parameters._

_Returns structured output (declares an MCP `outputSchema`)._

### `get_earned_badges`

Get earned badges for user

_No parameters._

_Returns structured output (declares an MCP `outputSchema`)._

### `get_adhoc_challenges`

Get user-created social/group challenges (e.g., step competitions with friends). Returns challenges created by users to compete with connections. These are different from official Garmin badge challenges.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `start` | integer | no | `0` | Starting index for pagination (default 0) |
| `limit` | integer | no | `20` | Maximum number of challenges to return (default 20, max 100) |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_available_badge_challenges`

Get official Garmin badge challenges available to join. Returns monthly/seasonal challenges from Garmin that the user can join. These challenges award badges and points upon completion.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `start` | integer | no | `1` | Starting index for pagination (starts at 1) |
| `limit` | integer | no | `20` | Maximum number of challenges to return (default 20, max 100) |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_badge_challenges`

Get all badge challenges the user has joined (completed and in-progress). Returns the user's history of badge challenges including progress, completion status, and earned dates.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `start` | integer | no | `1` | Starting index for pagination (starts at 1) |
| `limit` | integer | no | `20` | Maximum number of challenges to return (default 20, max 100) |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_non_completed_badge_challenges`

Get badge challenges currently in progress (not yet completed). Returns active challenges the user has joined but hasn't completed yet. Useful for tracking current progress toward badge goals.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `start` | integer | no | `1` | Starting index for pagination (starts at 1) |
| `limit` | integer | no | `20` | Maximum number of challenges to return (default 20, max 100) |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_race_predictions`

Get predicted race times based on current fitness level. Returns Garmin's predictions for 5K, 10K, half marathon, and marathon finish times based on the user's recent training data and VO2 max.

_No parameters._

_Returns structured output (declares an MCP `outputSchema`)._

### `get_inprogress_virtual_challenges`

Get in-progress virtual challenges/expeditions. Returns virtual challenges (like walking expeditions on famous trails) that the user is currently participating in.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `start` | integer | no | `1` | Starting index for pagination (default 1, must be >= 1) |
| `limit` | integer | no | `20` | Maximum number of challenges to return (default 20, max 100) |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_devices`

Get all Garmin devices associated with the user account

_No parameters._

_Returns structured output (declares an MCP `outputSchema`)._

### `get_device_last_used`

Get information about the last used Garmin device

_No parameters._

_Returns structured output (declares an MCP `outputSchema`)._

### `get_device_settings`

Get settings for a specific Garmin device. Returns device configuration including time/date format, units, activity tracking settings, and alarm information.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `device_id` | number,string | no | — | Device ID (optional; defaults to the most recently used device when omitted; can be obtained from get_devices or get_device_last_used) |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_primary_training_device`

Get information about the primary training device. Returns details about the device designated as primary for training metrics, along with other wearable devices on the account.

_No parameters._

_Returns structured output (declares an MCP `outputSchema`)._

### `get_device_solar_data`

Get solar data for a specific device. Returns solar charging data for devices with solar panels (e.g., Instinct Solar, Fenix Solar). Only applicable to solar-capable devices.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `device_id` | string | yes | — | Device ID (can be obtained from get_devices) |
| `date` | string | yes | — | Date in YYYY-MM-DD format |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_device_alarms`

Get alarms from all Garmin devices. Returns all configured alarms with their schedules, sounds, and enabled status.

_No parameters._

_Returns structured output (declares an MCP `outputSchema`)._

### `get_gear`

Get all gear registered with the user account. Returns complete gear inventory including usage statistics and default activity associations. No parameters required - user profile is fetched automatically.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `include_stats` | boolean | no | `true` | Include usage statistics for each gear item (default True). Set to False for faster response with large gear collections. |

_Returns structured output (declares an MCP `outputSchema`)._

### `add_gear_to_activity`

**Writes to your Garmin account.**

Associate gear with an activity. Links a specific piece of gear (like shoes, bike, etc.) to an activity.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `activity_id` | integer | yes | — | ID of the activity |
| `gear_uuid` | string | yes | — | UUID of the gear to add (get from get_gear) |

_Returns structured output (declares an MCP `outputSchema`)._

### `remove_gear_from_activity`

**Writes to your Garmin account.**

Remove gear association from an activity. Unlinks a specific piece of gear from an activity.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `activity_id` | integer | yes | — | ID of the activity |
| `gear_uuid` | string | yes | — | UUID of the gear to remove |

_Returns structured output (declares an MCP `outputSchema`)._

