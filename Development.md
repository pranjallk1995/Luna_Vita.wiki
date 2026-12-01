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
└── ui/                     # React interface and its gateway
    ├── Dockerfile          # builds the React app, then the gateway image
    ├── requirements.txt
    ├── assets/             # source logo
    ├── config.py           # environment-backed settings
    ├── gateway.py          # serves the app; checks sign-in; fronts the backend
    ├── photos.py           # fits food photos stored in Luna Visia
    ├── sso.py              # single sign-on through Luna Sentia
    ├── tests/              # gateway tests: python -m unittest discover -s tests
    └── web/                # the React app (TypeScript, Vite); npm test runs its logic tests
```

The browser app talks only to the gateway, which checks the shared session and allowlist
on every data request and forwards only the backend routes the UI uses.

## Development workflow

Compose Watch synchronizes source changes while the foreground watcher is running:

- Changes under `mcp/app` sync and restart the API/MCP container.
- Changes to the gateway under `ui` sync and restart it; changes under `ui/web/src` rebuild the UI image (for hot reload, run `npm run dev` in `ui/web`).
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

- `ui/gateway.py` - serves the built app, reports the session and settings at `/auth/session`, fits food photos, and forwards an allowlist of backend routes.
- `ui/config.py` and `ui/sso.py` - validated gateway settings, and single sign-on through Luna Sentia.
- `ui/web/src/nutrition.ts` - nutrient card definitions, target status rules, and macro percentages.
- `ui/web/src/food.ts` - consumed-time display, ordering, and parsing, food-entry payloads, and client-side mirrors of the backend's text and number rules.
- `ui/web/src/body.ts` - tracked body metrics, Morning/Night tables, measurement payloads, and weight and body fat series.
- `ui/web/src/workouts.ts` - workout types, the calendar, and exercise rows.
- `ui/web/src/clock.ts` - Asia/Kolkata dates and timestamps.
- `ui/web/src/health.ts` - health report results: printed values and ranges, panels, filtering, and change since the last report.
- `ui/web/src/api.ts` - the backend routes and hooks, and fitting a chosen food photo in the browser.
- `ui/web/src/components/` - the summary, food log, workout, measurements, Monthly, and Health Reports sections.
- `ui/web/src/domain.test.ts` - unit tests for ordering, validation, macro math, measurement tables, and payloads.
- `ui/requirements.txt` - Python dependencies used by the gateway.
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
- `mcp/app/integrations/lexia.py` - `LexiaHealthReports`, which reads the person's `health_report` documents and their PDFs from Luna Lexia.
- `mcp/app/services/health_reports.py` - `HealthReportService`: each result's status against its printed range, and each test's values across reports.
- `mcp/app/services/body_composition.py` - weight and body fat % series, estimating body fat when it was not recorded.
- `mcp/app/services/reports.py` - pure ReportLab rendering of a collected `DailyReport` into the daily PDF.
- `mcp/app/transport/report_tools.py` - MCP embedded-resource wrapper for the current daily PDF.
- `mcp/app/core/clock.py` - Asia/Kolkata dates and timestamp localization.
- `mcp/app/core/errors.py` - domain errors that the HTTP routes map to status codes.
- `mcp/tests/` - unit tests for schemas, models, services, HTTP error mapping, report formatting, and MCP report delivery.
- `mcp/requirements.txt` - Python dependencies used by the MCP/API container.
- `mcp/Dockerfile` - builds the MCP/API container image.

## Code quality

[Luna Sentia's SonarQube](https://github.com/pranjallk1995/Luna_Sentia/wiki/Operations#sonarqube-code-quality)
analyses this repository as the project `luna-vita`: each night, and through GitHub Actions on every push to `main`
(`.github/workflows/sonar-scan.yml`, which calls Sentia's shared workflow). Each analysis runs the tests under coverage
in the app's own images first, so the dashboard shows test coverage beside bugs, vulnerabilities and code smells. Run
it by hand from the **Actions** tab, or locally with `./Luna_Sentia/luna.sh sonar vita`.

