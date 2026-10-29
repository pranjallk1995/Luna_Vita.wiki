## MCP tools

### Food

- `record_food` — store a completed food entry with a Visia-verified image URL, or the placeholder image when none is given.
- `log_consumed_food` — store food described conversationally after the active model infers missing nutrition and finds its image in Luna Visia, falling back to the placeholder image.
- `get_food_log` — list food entries, optionally over an inclusive date range.
- `update_food` — replace an existing food entry.
- `set_food_image` — set or replace a food image with a Luna Visia image, or the food placeholder when none fits.
- `remove_food` — delete a food entry, optionally guarded by its expected date.

### Measurements and summaries

- `record_health_measurement` — store weight, BMI, BMR, water ratio, or another measurement.
- `get_health_measurements` — list recent measurements, optionally filtered by metric.
- `update_health_measurement` — replace an entire measurement entry by its database ID.
- `remove_health_measurement` — delete an entire measurement entry by its database ID.
- `get_daily_nutrition_summary` — return daily totals in kcal and grams.
- `get_current_log_pdf` — generate and return today's complete log as a PDF.

### Monthly analysis

- `get_food_analysis` - return the Monthly Tracking data: counts, macro totals, verdicts, top contributors, and prefer/avoid lists. Without dates it returns exactly what the tab shows; with dates it analyses that range or month without changing the tab.
- `set_monthly_range` - choose the date range the Monthly tab shows (up to 366 days).
- `reset_monthly_range` - return the Monthly tab to the calendar month of the selected date.
- `get_monthly_range` - report the range the Monthly tab shows and whether it is saved.
- `rename_food` - rename or merge a food across its entries (matching ignores case, punctuation, and a trailing plural "s"), optionally within dates. Counts, totals, and computed verdicts follow automatically.
- `set_food_verdict` - rate a food prefer, avoid, or neutral with a reason, replacing its macro-based rating in every period.
- `clear_food_verdict` - remove a rating so the food is judged on its macros again.
- `list_food_verdicts` - list every rating set this way.

### Daily context and recommendations

- `get_day_context` — read goals, reported totals, activity, supplements, and notes.
- `save_day_context` — store the day's context.
- `update_daily_recommendations` — replace calorie, protein, carbohydrate, fat, and sugar recommendations together with the body profile.
- `get_daily_recommendations` — return the current recommendations and profile.
- `update_body_profile` — update height, date of birth, sex, or weight while preserving other profile fields.

Age is calculated dynamically from the stored date of birth, so it changes automatically on the birthday.
