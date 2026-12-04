## MCP tools

### Web UI

- `get_ui_link` - the link to open this app's web UI, to give the user; they sign in with their Luna account.

### Food

- `record_food` — store a completed food entry with a Visia-verified image URL, or the placeholder image when none is given.
- `log_consumed_food` — store food described conversationally after the active model infers missing nutrition and finds its image in Luna Visia, falling back to the placeholder image.
- `log_consumed_foods` — log up to 50 foods from one message, each saved on its own under `saved` or `failed`, with the foods that still need an image listed once under `foods_needing_images`.
- `get_food_log` — list food entries, optionally over an inclusive date range.
- `update_food` — replace an existing food entry.
- `update_food_entries` — set the same values on every matching food entry in a date range, by food and meal, with a `dry_run` preview. Quantity and nutrition need a food name.
- `set_food_image` — set or replace one entry's image with a Luna Visia image, or the food placeholder when none fits.
- `update_food_image` — store a generated or attached image in Luna Visia and show it on every entry of that food, now and later.
- `update_food_images` — give up to 50 foods their image at once, as Visia `public_url`s or generated images (data URLs or HTTPS links), each entry reported under `updated` or `failed`.
- `draw_food_image` — have Luna Sentia's image model draw a food's image on this machine, with optional `details`; it is stored and shown like `update_food_image`. `get_food_image_drawing` says how it is going.
- `search_food_images` — find foods by name or alias, by whether they have their own image, or by the Visia image they use.
- `remove_food` — delete a food entry, optionally guarded by its expected date.

### Food names and aliases

- `list_food_names` — list the canonical food names in use, most logged first, with their entry counts and aliases.
- `resolve_food_name` — show the canonical name a food would be saved under, without changing anything.
- `suggest_duplicate_foods` — suggest foods that look like duplicates of each other.
- `set_food_alias` — make another name for a food resolve to its canonical name.
- `remove_food_alias` — stop an alias resolving to another food.

### Measurements and summaries

- `record_health_measurement` — store weight, BMI, BMR, water ratio, or another measurement.
- `get_health_measurements` — list recent measurements, optionally filtered by metric.
- `update_health_measurement` — replace an entire measurement entry by its database ID.
- `update_health_measurements` — set the same values on every measurement in a date range, optionally of one metric, with a `dry_run` preview. Value and unit need a metric.
- `remove_health_measurement` — delete an entire measurement entry by its database ID.
- `get_daily_nutrition_summary` — return daily totals in kcal and grams.
- `get_current_log_pdf` — generate and return today's complete log as a PDF.
- `get_body_composition` — get weight and body fat % for every weigh-in in a date range, estimating body fat when it was not recorded, plus the target.
- `set_body_fat_target` — set the body fat % target shown on the monthly body chart.
- `get_running_averages` — get running averages of daily macros, weight, and body fat % over several window lengths, 7, 14, and 30 days by default.
- `get_running_average_series` — get the trailing running average for every day in a date range.

### Workouts

- `update_workouts` — set the same values on every workout day already recorded in a date range, with a `dry_run` preview. Marking days skipped clears their types.
- `update_workout_exercises` — set the same values on every logged exercise in a date range, by name and type, with a `dry_run` preview. Sets, reps, weight, and duration need an exercise name.
- `record_workout` — record whether a day's workout was done or skipped, with what it trained and optional notes.
- `record_workouts` — record several days at once; all save together or none do.
- `get_workouts` — list workout records in a date range.
- `get_workout_summary` — return done, skipped, and unrecorded counts, done rate, streaks, and days per workout type.
- `remove_workout` — remove a day's workout record, keeping its logged exercises.
- `add_workout_exercises` — log up to 50 exercises at once; each marks its day done and adds its type to the day.
- `get_workout_exercises` — list logged exercises in a date range.
- `update_workout_exercise` — replace one logged exercise by its id.
- `remove_workout_exercise` — delete one logged exercise by its id.

Workout types are `legs`, `back`, `chest`, `shoulders`, `biceps`, `triceps`, `forearms`, `core`, `cardio`, and `full_body`.

### Water

- `log_water` — log a drink in ml (a glass is about 250 ml), today by default, with an optional day, time, and note; returns the day's total, goal, and what is left.
- `get_water_intake` — one day's drinks, total, goal, and what is left.
- `get_water_history` — each day's total between two dates (30 days by default), with days logged, days the goal was reached, and the average.
- `set_water_goal` — the daily goal in ml (500 to 10000; 3000 until set).
- `delete_water_entry` — delete one drink by its id.

### Health reports

- `get_health_reports` - the user's lab reports from Luna Lexia, newest first (3 by default, up to 20): lab, dates, package, review flags, and results with their unit, printed range, status (low, high, abnormal, normal, or unknown), and earlier values. `test_name` (e.g. "ldl", "hba1c") keeps matching tests; `only_out_of_range` keeps low, high, and abnormal results.
- `get_lab_test_trend` - one test's dated values across every report, oldest first, with its latest reference range.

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

