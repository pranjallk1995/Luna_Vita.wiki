![Docker required](https://img.shields.io/badge/Docker-required-2496ED?logo=docker&logoColor=white)
![Docker Compose v2](https://img.shields.io/badge/Docker_Compose-v2-2496ED?logo=docker&logoColor=white)
![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Luna Sentia required](https://img.shields.io/badge/Luna_Sentia-required-6C5CE7?logo=docker&logoColor=white)
![PostgreSQL in Luna Sentia](https://img.shields.io/badge/PostgreSQL-in_Luna_Sentia-4169E1?logo=postgresql&logoColor=white)
![Status: v3.0](https://img.shields.io/badge/Status-v3.0-2EA043)

> **Work in progress:** Luna Vita is a local-first and desktop-first nutrition and body-measurement tracker under active development.

## Track, Analyze, and Manage your Nutrition, Calories, Macros, and Fitness Goals using LLMs

Luna Vita combines a responsive React interface, one FastMCP service for conversational tools and UI-facing HTTP routes, and persistence in Luna Sentia's shared PostgreSQL. It is designed to run beside [Luna Visia](https://github.com/pranjallk1995/Luna_Visia) on the shared private Docker network created by [Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia) while keeping its service names, host ports, and database separate.

> **Requires Luna Sentia, running and healthy:** Luna Vita keeps its data in Luna Sentia's PostgreSQL (`luna-sentia-db`) and joins Sentia's `luna_sentia_network`; it has no database of its own. Start [Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia) first and wait until its `postgres` and `ollama` services report healthy, as described under [Start](https://github.com/pranjallk1995/Luna_Vita/wiki/Getting-Started#start). Food-image matching also needs Luna Visia running on the same network, and the Health Reports tab needs [Luna Lexia](https://github.com/pranjallk1995/Luna_Lexia).

<p align="center">
  <img src="https://github.com/pranjallk1995/Luna_Vita/raw/main/docs/assets/luna-vita-dashboard.png" alt="Luna Vita daily nutrition dashboard" width="1200">
</p>

[Luna Visia](https://github.com/pranjallk1995/Luna_Visia) provides the private image-vault workflow, while Luna Vita records food, nutrition, consumed time, and the matching food images. Their separate services share the private `luna_sentia_network`, allowing both applications to remain independently managed while participating in the same conversational workflow.

<p align="center">
  <img src="https://github.com/pranjallk1995/Luna_Vita/raw/main/docs/assets/luna-vita-monthly.png" alt="Luna Vita monthly tracking page with daily averages, a per-day chart, and a workout calendar" width="1200">
</p>

The active ChatGPT/Codex model (or the LLM of your choice) performs nutrition estimation before calling Luna Vita. For example:

> I had 4 parathas of 40 g each right now.

The model should infer the complete-quantity values for kcal, protein, carbohydrates, fat, natural sugar, and added sugar, then call `log_consumed_food`. Food name and quantity are always mandatory. The model searches Luna Visia for a representative image and passes its public image-ID URL (`.../api/public/images/<image-id>`). Luna Vita checks the URL against Visia's catalog before saving and stores the canonical URL Visia publishes, so filename URLs, data URIs, unknown or hidden images, and invented URLs are rejected. When the model finds no suitable image and omits the URL, the entry shows the Luna Vita food placeholder, an image stored in Visia itself (set with `LUNAVITA_PLACEHOLDER_IMAGE_ID`). If Luna Visia is unreachable the entry is refused rather than saved without an image. Photos uploaded through the Luna Vita UI remain optional and are not affected.

### Generated food images

**Draw it:** a food's image tile offers **Upload a photo** or **Draw it**. Luna Sentia's image model draws it on this machine's GPU, in one to four minutes, in the background; the picture is stored in Luna Visia like a generated one and shown on every entry of that food. In chat, `draw_food_image` does the same for an assistant that cannot generate images. It needs [Luna Sentia 2.3.0](https://github.com/pranjallk1995/Luna_Sentia/releases/tag/v2.3.0) or later; `SENTIA_IMAGEGEN_URL` blank turns it off.

On the page, a food still showing the placeholder (or no photo) has a **+** on its photo: choose a picture and Vita stores it in Luna Visia, captioned and tagged like a generated one, and shows it on every entry of that food. Storing waits while Visia captions it, up to a minute or so.

A food can have its own image, shown on every entry of that food, past and future, under any of its spellings and aliases. Ask for one in chat:

> Generate and update the image for schezuan rice.

A model that can generate images (for example ChatGPT) creates a photo of the dish and passes it to `update_food_image` in one call. Luna Vita sends the image to Luna Visia, which stores, captions, and tags it (`food`, `luna vita`, the food's name), then links Visia's stable public URL to the food and updates its existing entries. If Visia cannot store the image, nothing in Vita changes. Visia returns the image it already has when it gets the same bytes again, so a retried call never makes a duplicate. A model that cannot generate images passes a Visia `public_url` instead. Every Visia image Vita uses, the placeholder included, is tagged `luna vita` and `food` in Visia, and Luna Vibia's cover art (tagged `luna vibia` or `cover art`, with a song title written on it) is refused. Entries logged with the placeholder include an `image_hint` that asks the model to generate one. Renames and aliases carry the image to the new name. Storing images needs `LUNAVISIA_COMPANION_TOKEN`, set to the same value here and in Luna Visia; without it, only existing Visia images can be linked.

A food with no image in Luna Visia gets one when it is logged, as Luna Vibia does for covers. Vita's MCP server tells connecting clients to log the food first, since generating an image can end the model's turn. When the result carries an `image_hint`, the model tells you the food is logged, then generates an appetizing, realistic photo of the dish: plated, no text, landscape with a 3:2 aspect ratio (4.5 x 3, e.g. 1536x1024). It passes the photo to `update_food_image`, which stores it in Visia and shows it on every entry of that food. If the turn ends first, the model finishes it on your next message without logging the food again. `log_consumed_foods` logs a whole meal or day in one call and lists the foods that need an image once each, so the model makes one image per food. `update_food_images` can store several generated images at once.

Inference happens in the active AI conversation. Luna Vita stores the supplied structured values and does not require a separate API key for this workflow.

## Current features

### Daily nutrition

- Date-based daily log with running totals for calories in kcal, protein, carbohydrates, fat, and sugar.
- Recommendation-aware status cards with neutral, warning, exceeded, and protein-target states.
- Editable food table backed by PostgreSQL.
- Time and image columns remain pinned during horizontal scrolling.
- Food name and quantity are required.
- **Sort** the log by time (the default), calories, protein, protein per 100 g, carbs, fat, or name; the total stays at the bottom. Protein per 100 g uses the grams the quantity gives ("300 g", "4 × 25 g each (100 g total)", "4 parathas (~50 g each)"); a quantity without a weight ("1 bowl") shows *no weight* and sorts last.
- Optional consumed time; historical or free-form time labels remain supported.
- Optional image upload from the device. Images are resized before being stored with the entry.
- Click a food photo to zoom it.
- Row deletion through the final **Delete** column.
- Save and daily PDF actions on one row.
- Daily, Weekly, and Monthly navigation; Daily and Monthly are implemented and Weekly is a placeholder.
- Persistent navigation selection, including repeated clicks on the active segment.

### Monthly tracking

The Monthly tab analyses the calendar month containing the selected date, however many days have been logged so far. The assistant can instead save a custom date range with `set_monthly_range`; the tab then shows that range (marked "range set through the assistant") until `reset_monthly_range` is called.

- **Overview** - entries, distinct foods, days logged, and daily-average nutrient cards against your targets. Averages use logged days only, so unlogged or future days don't dilute them. Below each card, a per-day column chart in the card's color shows that nutrient for every day of the range against its target line; hover or tap a column for the exact value, and unlogged days stay empty.
- **What you had** - a photo collage of every food in the month, with the foods you had most often shown biggest. Each tile shows how many times you had it and a thumbs up or down for its verdict. Tap a tile to see the photo large, with how many days you had it and its totals for the month. Spelling variants such as "Paratha" and "parathas" are grouped. **Sort** the collage by times had (the default), days had, calories, protein, protein per 100 g, or name; tiles keep their size, and each tile's badge shows the value it is sorted by.
- **Top contributors** - the three foods that supplied the most calories, protein, carbs, fat, and added sugar, as a share of the month's total.
- **Food choices** - foods to prefer and to avoid, rated on macros unless you set a rating through the assistant (shown as "Your rating"). Shares are of each food's logged calories (4 kcal/g protein and carbs, 9 kcal/g fat); foods under 50 kcal per serving, such as supplements, are not rated.
  - *Prefer*: at least 20% of calories from protein, at most 40% from carbs, and under 5% from added sugar. Ranked by macro score.
  - *Avoid*: 10% or more of calories from added sugar (the WHO free-sugar guideline), or under 10% from protein. Ranked by calories consumed, so the biggest wins come first.

### Macro distribution

The donut chart displays:

- Protein
- Carbohydrates
- Fat
- Natural sugar
- Added sugar

Each percentage is calculated from the raw displayed macro values:

```text
macro percentage = macro value × 100 / sum of all displayed macro values
```

Hovering a segment shows its name, percentage, and value in grams. The donut center shows the day's total energy in kcal.

### Body measurements

Morning and night weigh-ins support:

- Weight in kg
- BMR in kcal/day
- Health score out of 100
- Body age in years
- BMI
- Water ratio in percent

Weight and Morning/Night are required. Measured time is optional and controlled by a toggle. The daily viewer shows the latest morning and night values side by side. Separate controls delete all morning or all night measurements for the selected date.

### Workouts

- Mark each day done or skipped, and pick what it trained: legs, back, chest, shoulders, biceps, triceps, forearms, core, cardio, or full body.
- Log each exercise with its type, sets, reps, weight, duration, and notes.
- Monthly tracking shows every recorded day on a workout calendar.

### Water

The daily view's Water card tracks what you drink against a daily goal (3 L until you set your own):

- One tap adds 250, 500, or 750 ml; any other amount up to 5 L goes in the box below them.
- A bar fills toward the goal and turns green once it is reached; the line above it says how much is left.
- Each drink is listed with its time and can be deleted, with Undo. Drinks added to a past day keep that day, without a time.
- Select "left" (or "Goal reached") to change the goal, between 500 ml and 10 L.

An assistant logs water the same way: "I just had a bottle of water" becomes `log_water`, which answers with the day's total and what is left.

### Health reports

The **Health Reports** tab shows your lab reports (blood tests, full-body check-ups) from
[Luna Lexia](https://github.com/pranjallk1995/Luna_Lexia). Upload a report's PDF to Lexia,
which reads it into its `health_report` schema; it appears here at once:

<p align="center">
  <img src="https://github.com/pranjallk1995/Luna_Vita/raw/main/docs/assets/luna-vita-health-reports.png" alt="Luna Vita's Health Reports tab: a sample full-body check-up with every test in range, each panel listing results against their reference intervals, the change since the previous report, and a trend line" width="1200">
</p>

- **Report** picks a report by the day its sample was collected (the arrows step to the one before or after); it opens on the newest.
- Each report shows its lab, collection and report dates, package, patient, and how many results are in range, low, high, or abnormal.
- Its results are grouped by panel (blood count, lipids, liver, kidney, thyroid, vitamins, hormones, urine), each against the range its report prints, with how it moved since the previous report and a small trend line. A report with results out of range opens on **Out of range**; **All results** shows the rest.
- **Find a test** searches every panel. Each panel folds away, and **Collapse all** folds them all.
- **Trend over** sets the trends' period: the last 3, 5, or 10 reports, all of them, or a **Date range** of collection dates.
- Select a test for its trend over that period, with the reference band, and what the test measures, once Luna Lexia has explained it. Hovering the test's name shows the same explanation.
- Point at any trend line, in the table or the large trend, for the nearest value with its date and unit; on a phone, tap it.
- **View PDF** opens the report itself, drawn on the page so it opens on phones too.
- A report Lexia marked for review shows Lexia's reasons, so you can check those values against the PDF.

Nothing is copied into Vita's database: the backend reads Lexia over `luna_sentia_network`
with Lexia's private `LUNALEXIA_API_TOKEN`, naming the signed-in person, so each person sees
only their own reports. The PDF passes through Vita's backend and gateway, so the browser
never needs Lexia's address. Without the token, or with Lexia stopped, the tab says so and the
rest of Vita works as before. Status compares a result with its printed interval; it is not a
diagnosis.

### Bulk corrections

Assistants can correct many records at once across a range of dates: food entries by food and meal, body measurements by metric, workout days by done or skipped, and logged exercises by name and type.

- Only the values given change, and only records inside the range.
- Values that describe one thing, such as calories, a weight, or an exercise's reps, need a food, metric, or exercise name.
- Overwritten values can't be recovered, so each tool has a `dry_run` preview, and assistants are told to confirm with you first.

### Responsive interface

- Luna Visia-inspired dark, monochrome styling and Luna Vita branding.
- The mobile logo and title remain on one line.
- Daily/Monthly/Health Reports navigation becomes icon-only on mobile.
- Morning and Night deletion controls use compact one-line mobile buttons.
- Dialogs are centered and inputs are arranged responsively.
- Daily/Weekly/Monthly navigation becomes icon-only on mobile.

### Daily PDF

The generated PDF contains:

1. Daily nutrition totals and the food log.
2. Activity, supplement, daily-note, and report-caveat content when present.
3. A second page containing Morning and Night body measurements.

All user-facing energy values are labeled in kcal.

## In this wiki

- [Getting Started](https://github.com/pranjallk1995/Luna_Vita/wiki/Getting-Started)
- [Architecture](https://github.com/pranjallk1995/Luna_Vita/wiki/Architecture)
- [MCP tools](https://github.com/pranjallk1995/Luna_Vita/wiki/MCP-Tools)
- [Operations](https://github.com/pranjallk1995/Luna_Vita/wiki/Operations)
- [Development](https://github.com/pranjallk1995/Luna_Vita/wiki/Development)
