# Nutrition

Food logs, meals, custom foods, macro goals, quick-add logging.

14 tools. Back to [[Home]].

- [`get_nutrition_daily_food_log`](#get_nutrition_daily_food_log)
- [`get_nutrition_daily_meals`](#get_nutrition_daily_meals)
- [`get_nutrition_daily_settings`](#get_nutrition_daily_settings)
- [`set_nutrition_daily_settings`](#set_nutrition_daily_settings)
- [`search_foods`](#search_foods)
- [`get_custom_foods`](#get_custom_foods)
- [`get_custom_food_serving_units`](#get_custom_food_serving_units)
- [`create_custom_food`](#create_custom_food)
- [`update_custom_food`](#update_custom_food)
- [`delete_custom_food`](#delete_custom_food)
- [`log_custom_food`](#log_custom_food)
- [`log_food`](#log_food)
- [`delete_food_log`](#delete_food_log)
- [`upsert_and_log`](#upsert_and_log)

---

### `get_nutrition_daily_food_log`

Get daily food consumption records for a date. Returns food items logged throughout the day including calories, macronutrients, and meal associations.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

### `get_nutrition_daily_meals`

Get daily meal summaries for a date. Returns meal-level summaries (breakfast, lunch, dinner, snacks) with nutritional totals for each meal. Each meal includes a mealId needed for logging food items to that meal.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

### `get_nutrition_daily_settings`

Get nutrition plan/settings for a date. Returns the user's nutrition goals and targets including calorie targets, macronutrient goals, and plan configuration.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format |

### `set_nutrition_daily_settings`

**Writes to your Garmin account.**

Update daily nutrition goals (calorie target and macronutrient targets). Reads the current settings for the date, applies the supplied overrides, and writes the merged result back. Only the fields you provide are changed; omitted fields keep their existing values. Garmin stores macros as grams. The calorie goal should match 4*carbs + 4*protein + 9*fat to within a small rounding margin — Garmin accepts minor mismatches but will silently correct large discrepancies.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `date` | string | yes | — | Date in YYYY-MM-DD format (settings are typically set once and inherited across days, but Garmin accepts per-day overrides) |
| `calorie_goal` | integer | no | — | Daily calorie target in kcal |
| `carbs_grams` | integer | no | — | Daily carbohydrate target in grams |
| `fat_grams` | integer | no | — | Daily fat target in grams |
| `protein_grams` | integer | no | — | Daily protein target in grams |

_Returns structured output (declares an MCP `outputSchema`)._

### `search_foods`

Search Garmin's general food catalog (FatSecret + Garmin custom foods). Searches across the entire food catalog including FatSecret-sourced branded and generic foods, not just the user's Garmin custom foods. Use this to find branded packaged foods by name before logging them. Returns food_id, source, name, brand, and all available servings with macros. The source field ("FATSECRET" or "GARMIN") and food_id together identify the right routing for log_custom_food — pass both to log_custom_food's food_id and source parameters respectively. For the user's own custom foods only, use get_custom_foods instead.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `query` | string | yes | — | Food name or brand to search for (e.g. "Cheerios", "Greek yogurt") |
| `start` | integer | no | `0` | Starting index for pagination (default 0) |
| `limit` | integer | no | `20` | Maximum number of results per page (default 20) |

_Returns structured output (declares an MCP `outputSchema`)._

### `get_custom_foods`

Search or list user's custom foods. Returns custom foods the user has created. Use the search parameter to find existing foods by name before creating duplicates — the response includes foodId and servingId needed for log_custom_food. For branded catalog foods (FatSecret), use search_foods instead.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `search` | string | no | `""` | Search term to filter foods by name (default: list all) |
| `start` | integer | no | `0` | Starting index for pagination (default 0) |
| `limit` | integer | no | `20` | Maximum number of results (default 20) |

### `get_custom_food_serving_units`

Get available serving units for custom foods. Returns the list of valid serving units (e.g. G, ML, OZ) that can be used when creating custom foods.

_No parameters._

### `create_custom_food`

**Writes to your Garmin account.**

Create a custom food in the user's Garmin nutrition library. Creates a new food item with nutritional information per serving. On success the response includes foodId and servingId needed for log_custom_food. If the API returns no data (204), use get_custom_foods(search=food_name) to retrieve those IDs. All nutrient amounts are ABSOLUTE values per serving, not %DV. Nutrition labels often print %DV for calcium/iron/vitamin D — convert to absolute units before passing.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `food_name` | string | yes | — | Name of the custom food (e.g. "Homemade Chocolate Cookies") |
| `calories` | number | yes | — | Calories per serving |
| `serving_unit` | string | no | `"G"` | Unit for serving size (e.g. "G", "ML", "OZ"). Default "G" |
| `number_of_units` | number | no | `100` | Serving size in the specified unit. Default 100 |
| `brand_name` | string | no | — | Brand or vendor name (e.g. "Three Bridges") |
| `carbs` | number | no | — | Carbohydrates in grams per serving |
| `protein` | number | no | — | Protein in grams per serving |
| `fat` | number | no | — | Total fat in grams per serving |
| `fiber` | number | no | — | Fiber in grams per serving |
| `sugar` | number | no | — | Sugar in grams per serving |
| `saturated_fat` | number | no | — | Saturated fat in grams per serving |
| `sodium` | number | no | — | Sodium in mg per serving |
| `cholesterol` | number | no | — | Cholesterol in mg per serving |
| `potassium` | number | no | — | Potassium in mg per serving |
| `trans_fat` | number | no | — | Trans fat in grams per serving |
| `calcium` | number | no | — | Calcium in mg per serving (NOT %DV) |
| `iron` | number | no | — | Iron in mg per serving (NOT %DV) |
| `vitamin_d` | number | no | — | Vitamin D in mcg per serving (NOT %DV) |

### `update_custom_food`

**Writes to your Garmin account.**

Update an existing custom food in the user's Garmin nutrition library. Fetches the food's current record before writing so that omitted optional fields (brand, carbs, protein, fat, micros, etc.) preserve their existing values rather than being cleared. Only the fields you explicitly pass are changed; everything else is carried forward from the current record. All nutrient amounts are ABSOLUTE values per serving, not %DV. Nutrition labels often print %DV for calcium/iron/vitamin D — convert to absolute units before passing. Use get_custom_foods first to find the foodId and servingId.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `food_id` | string | yes | — | ID of the custom food to update (from get_custom_foods) |
| `serving_id` | string | yes | — | Serving ID of the food (from get_custom_foods) |
| `food_name` | string | yes | — | Name of the custom food |
| `calories` | number | yes | — | Calories per serving |
| `serving_unit` | string | no | `"G"` | Unit for serving size (e.g. "G", "ML", "OZ"). Default "G" |
| `number_of_units` | number | no | `100` | Serving size in the specified unit. Default 100 |
| `brand_name` | string | no | — | Brand or vendor name; omit to preserve the existing value |
| `carbs` | number | no | — | Carbohydrates in grams per serving |
| `protein` | number | no | — | Protein in grams per serving |
| `fat` | number | no | — | Total fat in grams per serving |
| `fiber` | number | no | — | Fiber in grams per serving |
| `sugar` | number | no | — | Sugar in grams per serving |
| `saturated_fat` | number | no | — | Saturated fat in grams per serving |
| `sodium` | number | no | — | Sodium in mg per serving |
| `cholesterol` | number | no | — | Cholesterol in mg per serving |
| `potassium` | number | no | — | Potassium in mg per serving |
| `trans_fat` | number | no | — | Trans fat in grams per serving |
| `calcium` | number | no | — | Calcium in mg per serving (NOT %DV) |
| `iron` | number | no | — | Iron in mg per serving (NOT %DV) |
| `vitamin_d` | number | no | — | Vitamin D in mcg per serving (NOT %DV) |

### `delete_custom_food`

**Writes to your Garmin account.**

Delete a custom food from the user's Garmin nutrition library. Permanently removes a custom food entry. The food must not be actively referenced in a logged meal to be deleted. Use get_custom_foods to find the foodId.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `food_id` | string | yes | — | ID of the custom food to delete — a 32-char hex string (from get_custom_foods or create_custom_food) |

_Returns structured output (declares an MCP `outputSchema`)._

### `log_custom_food`

**Writes to your Garmin account.**

Log a food item to a meal on a date. Adds a food entry to the nutrition log. The meal is determined automatically by matching meal_time against each meal's startTime/endTime window; falls back to SNACKS if no window matches. Food sources: "GARMIN" (default) is the user's custom food library — use get_custom_foods to find food_id and serving_id; "FATSECRET" is branded/catalog food from FatSecret — use search_foods to find food_id and serving_id, and pass the source value from the search_foods result. Garmin custom food IDs are 32-char hex UUIDs; FatSecret IDs are numeric strings (e.g. "4132350"). Passing the wrong source for a given food_id returns a 400 from Garmin.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `meal_date` | string | yes | — | Date in YYYY-MM-DD format |
| `meal_time` | string | yes | — | Time in HH:MM:SS format (e.g. "12:30:00", account timezone); used to determine the meal automatically |
| `food_id` | string | yes | — | Food ID from get_custom_foods (GARMIN) or search_foods (FATSECRET) |
| `serving_id` | string | yes | — | Serving ID from get_custom_foods or search_foods |
| `serving_qty` | number | no | `1` | Number of servings (default 1) |
| `source` | string | no | `"GARMIN"` | Food namespace — "GARMIN" (default) or "FATSECRET" |

### `log_food`

**Writes to your Garmin account.**

Quick-add a food entry with macro values to the nutrition log. Logs food directly by name and macros without requiring a food ID. Uses Garmin's Quick Add feature. The meal is determined automatically by matching meal_time against each meal's startTime/endTime window; falls back to SNACKS if no window matches.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `meal_date` | string | yes | — | Date in YYYY-MM-DD format |
| `meal_time` | string | yes | — | Time in HH:MM:SS format (e.g. "12:30:00", account timezone); used to determine the meal automatically |
| `name` | string | yes | — | Display name for the food entry |
| `calories` | number | yes | — | Calories (kcal) |
| `carbs` | number | yes | — | Carbohydrates in grams |
| `protein` | number | yes | — | Protein in grams |
| `fat` | number | yes | — | Fat in grams |

### `delete_food_log`

**Writes to your Garmin account.**

Delete a food log entry. Permanently removes a logged food item from the nutrition log. Works for both QUICK_ADD and REGULAR_LOG entry types. Use get_nutrition_daily_food_log to find the logId and date.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `log_id` | string | yes | — | Log entry ID to delete — a 32-char hex UUID (from get_nutrition_daily_food_log) |
| `meal_date` | string | yes | — | Date of the log entry in YYYY-MM-DD format |

_Returns structured output (declares an MCP `outputSchema`)._

### `upsert_and_log`

**Writes to your Garmin account.**

Find-or-create a custom food then log it in one step. Searches the user's custom food library for food_name. If found, logs it immediately. If not found, creates it with the provided nutrition data and then logs it. This avoids duplicate food entries and removes the need for separate search → create → log round-trips.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `meal_date` | string | yes | — | Date in YYYY-MM-DD format |
| `meal_time` | string | yes | — | Time in HH:MM:SS format (e.g. "12:30:00", account timezone); used to determine the meal automatically |
| `food_name` | string | yes | — | Name of the food to find or create |
| `calories` | number | yes | — | Calories per serving |
| `carbs` | number | no | — | Carbohydrates in grams per serving |
| `protein` | number | no | — | Protein in grams per serving |
| `fat` | number | no | — | Total fat in grams per serving |
| `serving_unit` | string | no | `"G"` | Unit for serving size (e.g. "G", "ML", "OZ"). Default "G" |
| `number_of_units` | number | no | `100` | Serving size in the specified unit. Default 100 |
| `serving_qty` | number | no | `1` | Number of servings to log (default 1) |

