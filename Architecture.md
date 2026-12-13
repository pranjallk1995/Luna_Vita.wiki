## Architecture

### Luna ecosystem

![Luna ecosystem architecture](https://github.com/pranjallk1995/Luna_Vita/raw/main/docs/assets/luna-ecosystem.svg)

<!-- luna-models:start -->
**Which app uses which model.** All of them run on Luna Sentia, which keeps Socia's chat model on the GPU and lets the others visit; see its [Models](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#models) and [Changing a model](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#changing-a-model).

| Model | Served by | Used by | Before changing it |
| --- | --- | --- | --- |
| `huihui_ai/qwen3-vl-abliterated:8b-instruct` (Qwen3-VL 8B, uncensored) | Ollama, at 16k context for every app; in Socia's chat model's place while Luna looks at a photo | Lexia (`DOCUMENT_MODEL`), Visia (`VISION_MODEL`), Vibia (`CAPTION_MODEL`), Fiora (`OLLAMA_MODEL`), Socia's photo replies (`LUNASOCIA_VISION_MODEL`) | `model_checks/check_model.py`, then Lexia's, Visia's and Vibia's `model_evaluations/` and Socia's cat game |
| `huihui_ai/qwen3-abliterated:8b` (Qwen3 8B, uncensored) | Ollama, resident at `SENTIA_RESIDENT_CONTEXT` | Socia's chat (`LUNASOCIA_CHAT_MODEL`) | `model_checks/check_model.py --context 8192`, then Socia's `model_evaluations/` |
| `qwen3-embedding:0.6b` (Qwen3-Embedding 0.6B) | Ollama, resident beside Socia's chat model (1 GB, at 4k) | Lexia's semantic search and Scientia's search (`EMBEDDING_MODEL` in each); what Socia remembers by herself, and the lines of her memory a message is about (`LUNASOCIA_EMBED_MODEL`) | Re-embed with Lexia's `reindex_semantic_search`; train Socia's neurons again (her notebook 03, Part B) |
| Qwen-Image 2.1 Turbo (4-bit text encoder, int8 diffusion model) | Sentia's imagegen (diffusers), GPU, one picture at a time | Socia's pictures of Luna; pictures drawn on request in Vita (food), Vibia (covers), Visia (new images) and Scientia (entries) | A few pictures by hand |
| SigLIP 2 (`google/siglip2-base-patch16-224`) | Visia itself, GPU only | Visia's meaning search | Pinned in Visia's image; `backfill_metadata` re-embeds |
| CLAP (`laion/clap-htsat-unfused`) | Vibia itself, GPU or CPU | Vibia's listening and search | Pinned in Vibia's image; every track is heard again |
| Docling (layout, tables, OCR) | Lexia itself, GPU or CPU | Lexia's page reading | Pinned in Lexia's image |
| Whisper `large-v3-turbo`, Kokoro 82M | Socia itself, GPU (about 1.5 GB, and 0.2 GB for CUDA, loaded at start) or CPU | Socia's voice messages and Luna's voice (`LUNASOCIA_STT_MODEL`, `LUNASOCIA_TTS_VOICE`, `LUNASOCIA_VOICE_DEVICE`) | Listen to a few replies; downloaded on first use |
| InsightFace `buffalo_l` (SCRFD, ArcFace) | Socia itself, GPU (about 0.4 GB, loaded with the vision model for a photo) or CPU | Whose faces are in a photo, Luna's or the owner's, told to her vision model | Socia's `model_evaluations/self_recognition.py`; non-commercial licence |
<!-- luna-models:end -->

Every Luna app but Luna Socia is a React UI plus a FastMCP service on Luna Sentia's
`luna_sentia_network`; Socia, the owner's chat with Luna, is one service with no MCP
server of its own. Each app's data lives in Sentia's PostgreSQL (Lexia's documents and their extracted details in
Sentia's Neo4j graph), people sign in through Sentia's
`auth`, and model calls go through Sentia's model monitor, which times each one, samples
the GPU and keeps Socia's chat model resident, to its Ollama. Socia's pictures come from
Sentia's image service (Qwen-Image 2.1 with diffusers), which takes turns with Ollama on the GPU. Visia's SigLIP 2, Vibia's CLAP
and Lexia's Docling run inside those apps instead, each in a process that exits when idle.
Orange lines are Visia image URLs that other apps use: food images for Vita, room images
for Lumia, and cover art for Vibia. The rose line is lab reports: Vita reads the health reports Lexia stores,
with their results and PDFs, for its Health reports page. Grey dashed lines are planned: links into Fiora (tax
details from Lexia, transaction image and icon URLs from Visia). Luna Unia is the one home
for the other apps, on port 42069: it checks which Luna stacks are running and opens each
one with the shared sign-in. Luna Scientia keeps
chapters of AI conversations: a LangGraph workflow asks the assistant for each part over MCP, and
Sentia's embedding model makes them searchable by meaning. The purple line is the mood and beats of the track Vibia
plays, which Lumia's lights follow. The green line is Socia using the other apps' MCP tools (Scientia's not yet)
and Sentia's, as the owner: it signs in to them with OAuth like any MCP client, so Luna can
play music, dim the lights or find a photo from the chat.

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

### Database diagram

Each person's schema (`u_<id>` in the `lunavita` database) holds these tables, drawn from the live database. Lines are foreign keys; a table without one is joined by value (a name, a date, an ID kept as text). `PK` marks primary keys, `FK` foreign keys, `UK` unique columns.

```mermaid
erDiagram
    analysis_range {
        int2 range_id PK
        date start_date
        date end_date
        timestamptz updated_at
    }
    daily_logs {
        date log_date PK
        int4 calorie_goal
        numeric protein_goal_g
        numeric carbs_goal_g
        numeric fat_goal_min_g
        numeric fat_goal_max_g
        numeric added_sugar_goal_g
        numeric added_sugar_max_g
        int4 reported_calories
        numeric reported_protein_g
        numeric reported_carbs_g
        numeric reported_fat_g
        numeric reported_natural_sugar_g
        numeric reported_added_sugar_g
        text activity_notes
        text supplement_notes
        text daily_notes
        text report_caveats
        timestamptz updated_at
    }
    daily_recommendations {
        int2 profile_id PK
        int4 calories_kcal
        numeric protein_g
        numeric carbs_g
        numeric fat_g
        numeric sugars_g
        numeric height_cm
        text sex
        date birth_date
        numeric weight_kg
        text goal
        text notes
        timestamptz updated_at
        numeric body_fat_target_percent
    }
    food_aliases {
        text alias_key PK
        text canonical_name
        timestamptz updated_at
    }
    food_entries {
        int8 id PK
        timestamptz consumed_at
        date consumed_date
        text time_label
        text food_name
        text quantity
        text meal_type
        int4 calories
        numeric protein_g
        numeric carbs_g
        numeric fat_g
        numeric natural_sugar_g
        numeric added_sugar_g
        text image_url
        text notes
        timestamptz created_at
    }
    food_images {
        text food_key PK
        text food_name
        text image_url
        timestamptz updated_at
    }
    food_verdicts {
        text food_key PK
        text food_name
        text verdict
        text reason
        timestamptz updated_at
    }
    health_measurements {
        int8 id PK
        timestamptz measured_at
        text time_label
        text metric
        numeric value
        text unit
        text notes
        timestamptz created_at
    }
    water_entries {
        int8 id PK
        date drank_on
        timestamptz drank_at
        int4 amount_ml
        text notes
        timestamptz created_at
    }
    water_goal {
        int2 goal_id PK
        int4 goal_ml
        timestamptz updated_at
    }
    workout_exercises {
        int8 id PK
        date workout_date
        text exercise
        text type
        int4 sets
        int4 reps
        numeric weight_kg
        numeric duration_min
        text notes
        timestamptz created_at
        timestamptz updated_at
    }
    workouts {
        date workout_date PK
        bool done
        text notes
        timestamptz updated_at
        text_array types
    }
```

### `food_entries`

Stores the consumed date and timestamp, optional display-time label, food/supplement name, quantity, calories in kcal, protein, carbohydrates, fat, natural sugar, added sugar, optional image, and notes. Luna Visia images are referenced through their immutable image-ID URLs, so renaming a file in Visia does not break its Vita entry.

### `health_measurements`

Stores one metric per row with its value, unit, timestamp, Morning/Night label, and optional notes. Grouped body-measurement submissions therefore remain independently queryable.

### `water_entries` and `water_goal`

`water_entries` stores one row per drink: its amount in ml, its local day, when it was drunk if known, and an optional note. `water_goal` holds the single daily goal in ml.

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

## Users and separate storage

Each person signs in with Google and has their own space in Luna Vita: the schema `u_<id>` in the `lunavita` database. It is created the first time they use the app. The owner adds, disables, and deletes people at Luna Sentia's `/admin`, and can hide this app from everyone else there; see [Users and separate storage](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#users-and-separate-storage).

### Connecting an MCP client

Add `https://<your vita MCP host>/mcp` to your client, such as Claude or ChatGPT, as a custom connector using OAuth. The client signs you in with Google and shows an approval page; check the return address, then allow it. Its tools then act only on your data. A request without a valid token gets 401.

Food photos are stored in the person's own Luna Visia gallery. The food placeholder image is one shared image in the owner's gallery.

In the code, `mcp/app/core/tenancy.py` holds who the current request or job acts for, `mcp/app/data/tenants.py` creates and removes each person's schema, and `mcp/app/transport/luna_mcp.py` checks connector tokens and the private token on `/api/` routes. Code that does not say who it acts for raises `NoUserError` rather than reading anyone's data.

