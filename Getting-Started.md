## Quickstart

On one machine you need no `.env`. Clone Vita beside [Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia),
which runs its database, models, and sign-in, then start both:

```sh
git clone https://github.com/pranjallk1995/Luna_Sentia.git
git clone https://github.com/pranjallk1995/Luna_Vita.git
./Luna_Sentia/luna.sh start vita
```

`start` pulls the release images, starts Sentia and waits until it is healthy, then starts
Vita. Once both are up, it deletes the images their new ones replaced. Open
<http://localhost:18506> and sign in as Sentia's owner with one click. Clone and name Luna Visia too if Vita should store its food images there. To run your
local code instead, use `./Luna_Sentia/luna.sh start --build vita`. Before giving Vita a
public address, set your own secrets as described in [Start](https://github.com/pranjallk1995/Luna_Vita/wiki/Getting-Started#start). Every option of
`luna.sh` is in [Start everything](https://github.com/pranjallk1995/Luna_Sentia/wiki/Getting-Started#start-everything).

<p align="center">
  <a href="https://github.com/pranjallk1995/Luna_Sentia/blob/main/assets/luna-sh-demo.mp4"><img src="https://raw.githubusercontent.com/pranjallk1995/Luna_Sentia/main/assets/luna-sh-demo.webp" alt="A terminal running luna.sh: starting Sentia and every app, showing one app's containers, stopping and starting Lumia alone, listing every app's containers, then watching Lumia while a saved file syncs and restarts its UI" width="900"></a>
</p>

<p align="center"><em>Start everything, check one app, stop and start it alone, list every app, then
develop with <code>--watch</code>. Select it for the sharper video.</em></p>

## Releases

Each release is on the [Releases page](https://github.com/pranjallk1995/Luna_Vita/releases), with what changed and how to
upgrade. The `docker-compose.yaml` on `main` names the images of the latest release, so
`git pull`, then `./Luna_Sentia/luna.sh start`, updates to it. When a release needs a newer
Luna Sentia, its notes say so: upgrade Sentia first. The release of every Luna app is
listed in [Luna Sentia's Releases](https://github.com/pranjallk1995/Luna_Sentia#releases).

## Start

Start [Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia) first and wait until it is healthy. Sentia runs
the PostgreSQL server that holds Vita's `lunavita` database, serves the models,
and creates the shared `luna_sentia_network` every Luna app joins. Vita has no
database of its own: started before Sentia is healthy, it cannot reach its
data and keeps restarting until it can.

```sh
cd ../Luna_Sentia
docker compose up -d --wait postgres ollama adminer
docker compose run --rm postgres-init   # creates the lunavita role and database
docker compose ps                       # postgres and ollama must show (healthy)
```

See [Is Sentia healthy?](https://github.com/pranjallk1995/Luna_Sentia/wiki/Getting-Started#is-sentia-healthy) if they do not.

To start Sentia and every Luna app together, with or without Compose Watch, use
`../luna.sh start [--watch]`; see the
[Sentia README](https://github.com/pranjallk1995/Luna_Sentia/wiki/Getting-Started#start-everything).

A fresh clone needs no `.env`: `luna.sh start` runs Vita with localhost defaults, where only Luna Sentia's owner may use it and the UI-to-backend token is `lunavita-dev-token-for-localhost-only`. Set your own values before giving it a public (https) address; `luna.sh start` refuses a public app that still uses the default token.

To change them, create a private `.env`:

```dotenv
# Must equal LUNAVITA_DB_PASSWORD in Luna_Sentia/.env
POSTGRES_PASSWORD=replace-with-a-private-database-password
LUNAVISIA_API_URL=http://luna-visia-mcp:8000
LUNAVITA_PLACEHOLDER_IMAGE_ID=858eafb0-73ad-4717-8095-8cef43c62d3c
LUNAVITA_ALLOWED_EMAILS=*
LUNAVITA_API_TOKEN=replace-with-a-random-value-of-at-least-32-characters
# Health reports: the same value as LUNALEXIA_API_TOKEN in Luna_Lexia/.env, and Lexia's UI address.
LUNALEXIA_API_TOKEN=the-same-value-as-in-Luna_Lexia
LUNALEXIA_UI_URL=https://lexia.example.com
```

`LUNAVITA_API_TOKEN` is a shared secret between the UI and the MCP server. Generate your own with `openssl rand -hex 32`.
`LUNALEXIA_API_TOKEN` is Lexia's own private token, which lets Vita read each person's health reports from Lexia; without it (or with a
different value than Lexia's) the Health Reports tab says it cannot reach Lexia. `LUNALEXIA_API_URL` defaults to `http://luna-lexia-mcp:8000`.

`*` allows everyone with a Luna account; otherwise separate accounts with commas. Keep `LUNAVISIA_API_URL` on the shared
Docker network. `MCP_PUBLIC_URL` is optional and defaults to `http://localhost:18006`; set it to your public HTTPS origin when the server is exposed (plain HTTP is accepted only for localhost).Replace the placeholder image ID only when Vita should use a
different existing Visia image as its fallback.

### Sign-in

Vita signs people in through Luna Sentia's single sign-on: one Google sign-in at
Sentia opens every Luna app, and **Sign out** in any app signs out of all of them.
Vita needs no Google client of its own. Set in `.env`:

- `LUNA_SSO_URL`: Sentia's public sign-on address (`SENTIA_AUTH_PUBLIC_URL` in
  Sentia's `.env`), for example `https://auth.lunaapps.fyi`.
- `LUNA_SSO_INTERNAL_URL`: `http://luna-sentia-auth:8000`, where Vita checks
  sessions over `luna_sentia_network`.
- `LUNAVITA_ALLOWED_EMAILS`: who may use Vita among the people with a Luna account: blank
  (the default) for Sentia's owner only, `*` for everyone, or a comma-separated list. The owner always may. Checked after Sentia confirms who is signed in.

Sentia's auth service must be healthy before Vita can sign anyone in; see
[Single sign-on](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#single-sign-on) for its setup.

Then start Luna Vita:

```powershell
docker compose up --build
```

Open:

- UI: <http://127.0.0.1:18506>
- Service health: <http://127.0.0.1:18006/health>
- MCP endpoint: <http://127.0.0.1:18006/mcp> (clients sign in; see Connecting an MCP client)
- Favicon and icons: <http://127.0.0.1:18006/favicon.ico> and `/icons/icon-{48,96,192,512}.png`; the 48 and 96 px icons are also embedded in the MCP `initialize` server info so connector clients such as Claude can show them.

The example keeps these development defaults:

| Setting | Default |
| --- | --- |
| Database | `lunavita` |
| Username | `lunavita` |
| Password | `lunavita-dev` |
| Database host inside Docker | `luna-sentia-db` |

The API token and Google-account allowlist have no defaults and must be set in `.env` before
Compose starts the UI.

Docker is not started automatically by repository setup or validation.

## Codex MCP configuration (optional)

Add the following to the Codex `config.toml` in `.codex` directory in root:

```toml
[mcp_servers.lunavita]
url = "https://vita-mcp.example.com/mcp"
enabled = true
required = false
startup_timeout_sec = 20
tool_timeout_sec = 60
```

A task that was already open before a new tool was added may need to be reloaded or reopened for tool discovery.

