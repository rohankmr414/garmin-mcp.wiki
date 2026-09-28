# User Profile and Passthrough

Profile and settings reads, plus garmin_get — a raw GET escape hatch to any Garmin Connect endpoint.

5 tools. Back to [[Home]].

- [`get_full_name`](#get_full_name)
- [`get_unit_system`](#get_unit_system)
- [`get_user_profile`](#get_user_profile)
- [`get_userprofile_settings`](#get_userprofile_settings)
- [`garmin_get`](#garmin_get)

---

### `get_full_name`

Get user's full name from profile

_No parameters._

_Returns structured output (declares an MCP `outputSchema`)._

### `get_unit_system`

Get user's preferred unit system from profile

_No parameters._

_Returns structured output (declares an MCP `outputSchema`)._

### `get_user_profile`

Get user profile information

_No parameters._

### `get_userprofile_settings`

Get user profile settings

_No parameters._

### `garmin_get`

Raw GET against any Garmin Connect API path on connectapi.garmin.com. Escape hatch when no dedicated tool fits.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `path` | string | yes | — | API path starting with / |
| `params` | object | no | — | Query parameters |

