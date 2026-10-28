## Project structure

The backend follows the same layered package layout across all three Luna apps:

- `mcp/app/core/` - configuration, validation models, and domain primitives.
- `mcp/app/data/` - database setup, repositories, and storage adapters.
- `mcp/app/services/` - transport-independent use cases and orchestration.
- `mcp/app/integrations/` - external services, devices, and peer-app clients.
- `mcp/app/transport/` - FastMCP tools, HTTP routes, authentication, and branding.
- `mcp/app/main.py` - the small composition root that wires the layers together.

Luna Vita, Luna Lumia, and Luna Visia share this layout:

```text
.
├── docker-compose.yaml     # services, shared-network membership, and Compose Watch rules
├── README.md
├── UI_STYLE_GUIDE.md       # shared Luna visual reference
├── docs/assets/            # README screenshots
├── mcp/                    # FastMCP server: MCP tools plus UI-facing HTTP routes
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── app/                # main.py composition root, config, database, models,
│   │                       # repositories, services, mcp_tools, http_routes,
│   │                       # and the app's own domain modules
│   ├── scripts/            # one-off maintenance scripts, when needed
│   └── tests/              # python -m unittest discover -s tests
└── ui/                     # Streamlit interface
    ├── Dockerfile
    ├── requirements.txt
    ├── .streamlit/         # Streamlit theme and server settings
    ├── assets/             # logos
    ├── app.py              # entry point and page composition
    ├── config.py           # environment-backed settings
    ├── styles.py           # shared dark theme
    ├── services/           # backend API client, caching, and session state
    ├── domain/             # Streamlit-free logic and view models, when the app has any
    ├── views/              # Streamlit rendering: tabs, sections, dialogs, shared widgets
    └── tests/              # UI logic tests, when the app has any
```

Dependencies point one way: `views/` uses `services/` and `domain/`, and `domain/`
imports neither Streamlit nor the API client, so it can be tested on its own.

## Development workflow

Compose Watch synchronizes source changes while the foreground watcher is running:

- Changes under `mcp/app` sync and restart the API/MCP container.
- Changes under `ui` sync into the Streamlit container.
- Dependency or Dockerfile changes rebuild the affected service.

Use:

```powershell
docker compose up --build --watch
```

or, if the services are already running:

```powershell
docker compose watch --no-up
```

Stopping the foreground watcher also stops automatic source synchronization.

### UI modules

Pure logic lives in `domain/` and is unit tested directly, backend access and caching live in `services/`, and the `views/` package only renders.

- `ui/sso.py` - single sign-on through Luna Sentia: reads the shared `luna_sso` cookie, checks it with Sentia, and applies the allowlist.
- `ui/app.py` - `LunaVitaApp` composition root: styling, header, period navigation, and the daily views; plus the source-reload notice.
- `ui/views/summary_view.py` - recommendation-aware nutrition summary cards.
- `ui/views/food_log_view.py` - editable food log, add-entry dialog, save/PDF actions, and macro donut chart.
- `ui/views/measurements_view.py` - Morning/Night body-measurement table, period deletion, and add dialog.
- `ui/views/monthly_view.py` - renders the backend's monthly analysis: overview, item counts, top contributors, and prefer/avoid lists.
- `ui/views/navigation.py` - Daily/Weekly/Monthly selector that keeps its selection on repeated clicks.
- `ui/views/shared.py` - view base class, the shared section header with its "Add entry" button, and the nutrient cards used by the daily and monthly views.
- `ui/domain/nutrition.py` - nutrient card definitions, target status rules, and macro percentages.
- `ui/domain/food_entries.py` - consumed-time display, ordering, and parsing, plus food-entry payload building.
- `ui/domain/body_measurements.py` - tracked body metrics, Morning/Night tables, and measurement payloads.
- `ui/domain/body_trends.py` - body weight and body fat % per day as Morning/Night bars in one overview card.
- `ui/domain/validation.py` - client-side mirrors of the backend text and number rules for the editable log.
- `ui/services/images.py` - food-photo normalization for uploads and table previews.
- `ui/domain/clock.py` - Asia/Kolkata dates and timestamps.
- `ui/services/api.py` - typed HTTP client for food entries, measurements, recommendations, daily context, summaries, and reports.
- `ui/config.py` - validated UI environment settings, including the Luna Vita API URL and request timeout.
- `ui/styles.py` - shared dark visual system, responsive layout rules, and component styling.
- `ui/assets/` - Luna Vita logo assets used by the desktop and mobile layouts.
- `ui/tests/` - unit tests for UI logic: ordering, validation, macro math, measurement tables, and payloads.
- `ui/.streamlit/config.toml` - Streamlit theme and server settings.
- `ui/requirements.txt` - Python dependencies used by the UI container.
- `ui/Dockerfile` - builds the UI container image.

### MCP modules

Dependencies point one way: transports (`mcp_tools.py`, `http_routes.py`) call services, services call repositories, and only `main.py` knows the concrete wiring.

- `mcp/app/main.py` - `LunaVitaApplication` composition root: builds the database, repositories, and services, then registers the MCP tools and HTTP routes on one FastMCP server.
- `mcp/app/core/config.py` - validated backend settings loaded from the environment.
- `mcp/app/transport/branding.py` - `ServerBranding`, the bundled icon set in `mcp/app/assets/` (favicon plus PNG sizes) exposed as MCP server-info icons and HTTP icon routes.
- `mcp/app/transport/mcp_tools.py` - conversational MCP tools, grouped by food, measurements, day context, and profile.
- `mcp/app/transport/http_routes.py` - UI-facing REST routes with uniform JSON error translation.
- `mcp/app/services/application.py` - transport-independent use cases: `FoodService`, `MeasurementService`, `DayContextService`, `ProfileService`, `ReportService`, and `AnalysisService`, grouped by the `LunaVitaService` facade.
- `mcp/app/data/repositories.py` - PostgreSQL persistence, one repository per table on a shared `Repository` base.
- `mcp/app/core/models.py` - validated food, measurement, recommendation, body-profile, and daily-context request models.
- `mcp/app/data/database.py` - connection-pool management and idempotent schema creation and upgrades.
- `mcp/app/services/analysis.py` - pure period analysis: food-name grouping, macro-quality rules, verdict overrides, and the JSON shared by the UI route and MCP tool.
- `mcp/app/integrations/visia.py` - `VisiaImageCatalog`, which verifies assistant-supplied food images against Luna Visia's catalog.
- `mcp/app/services/body_composition.py` - weight and body fat % series, estimating body fat when it was not recorded.
- `mcp/app/services/reports.py` - pure ReportLab rendering of a collected `DailyReport` into the daily PDF.
- `mcp/app/transport/report_tools.py` - MCP embedded-resource wrapper for the current daily PDF.
- `mcp/app/core/clock.py` - Asia/Kolkata dates and timestamp localization.
- `mcp/app/core/errors.py` - domain errors that the HTTP routes map to status codes.
- `mcp/tests/` - unit tests for schemas, models, services, HTTP error mapping, report formatting, and MCP report delivery.
- `mcp/requirements.txt` - Python dependencies used by the MCP/API container.
- `mcp/Dockerfile` - builds the MCP/API container image.
