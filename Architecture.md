## Architecture

### Luna ecosystem

![Luna ecosystem architecture](https://github.com/pranjallk1995/Luna_Vita/raw/main/docs/assets/luna-ecosystem.svg)

Every Luna app is a React UI plus a FastMCP service on Luna Sentia's
`luna_sentia_network`: its data lives in Sentia's PostgreSQL, people sign in
through Sentia's `auth`, and model calls go to Sentia's Ollama. Orange lines are
Visia image URLs that other apps use: food images for Vita, room images for
Lumia, and cover art for Vibia. Grey dashed lines are planned: links into Fiora
(tax details from Lexia, transaction image and icon URLs from Visia). Luna Unia
is the one home for all of them, on port 42069: it checks which Luna stacks are
running and opens each one with the shared sign-in. The purple line is the mood and
beats of the track Vibia plays, which Lumia's lights follow.

| Component | Technology | Purpose |
| --- | --- | --- |
| UI | React + TypeScript (Vite), served by a Starlette gateway | Daily tracker, entry dialogs, editable food log, charts, and PDF download |
| HTTP and MCP | FastMCP custom routes + tools | UI endpoints and conversational tools on one server |
| Database | PostgreSQL 17 in Luna Sentia (`luna-sentia-db`) | Food, health measurements, recommendations, and daily context |
| Network | `luna_sentia_network` (external) | Shared private network created by Luna Sentia and joined by every Luna app |

The services use unique network aliases:

- `luna-vita-mcp`
- `luna-vita-ui`

This avoids collisions with other Luna apps' services such as `postgres` or `mcp` on the shared network.

## Data model

### `food_entries`

Stores the consumed date and timestamp, optional display-time label, food/supplement name, quantity, calories in kcal, protein, carbohydrates, fat, natural sugar, added sugar, optional image, and notes. Luna Visia images are referenced through their immutable image-ID URLs, so renaming a file in Visia does not break its Vita entry.

### `health_measurements`

Stores one metric per row with its value, unit, timestamp, Morning/Night label, and optional notes. Grouped body-measurement submissions therefore remain independently queryable.

### `daily_recommendations`

Stores the current kcal and macro recommendations plus height, sex, date of birth, weight, goal, and notes.

### `workouts`

Stores one record per day: whether the workout was done, optional notes, and the types trained.

### `workout_exercises`

Stores each logged exercise with its date, name, optional type, sets, reps, weight in kg, duration in minutes, and notes.

### `food_verdicts`

Stores explicit prefer/avoid/neutral ratings and their reasons, keyed by the normalized food name so every spelling of a food shares one rating.

### `analysis_range`

A single optional row holding the custom date range the Monthly tab shows. When it is absent, the tab shows the selected date's calendar month.

### `daily_logs`

Stores date-specific goals, reported totals, activity notes, supplement notes, daily notes, and report caveats.

Nutrition fields reject negative values, food names and quantities cannot be blank, and timestamps are stored with time-zone support.

The idempotent schema in `mcp/app/data/database.py` is applied whenever the Luna Vita service starts. It creates a new database structure when needed and applies safe additive upgrades to existing databases.
