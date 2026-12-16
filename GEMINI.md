# MercedesMate

Self-hosted Docker Compose telemetry and Grafana analytics stack for Mercedes-Benz connected vehicles.

## Reference Pointers

- [GLOSSARY.md](GLOSSARY.md) — Read before editing dashboard titles, queries, docs, or session thresholds (`Trip`, `Parking Session`, `Charging Session`, `Driving Efficiency`, `Standby Drain`, `Implied Full Range`).
- [README.md](README.md) — Read for PostgreSQL setup, one-time 2FA (`mb_cli`), and backup/troubleshooting runbooks.
- [docker-compose.yaml](docker-compose.yaml) & [.env.example](.env.example) — Authoritative definitions for services, ports, volumes, and environment variables.
- [docs/adr/0001-postgres-analytics-backend.md](docs/adr/0001-postgres-analytics-backend.md) — Why the stack requires PostgreSQL 19.0 (`LAST_VALUE(...) IGNORE NULLS`).

## Invariants & Gotchas

- **Bind-mount directory**: `./mercedes_logger/` here holds runtime container state (`conf/mb_token.json`, `log/`) only, not the C++ logger source repo.
- **PostgreSQL 19.0 requirement**: Dashboards rely on SQL-standard `LAST_VALUE(...) IGNORE NULLS` window functions introduced in PostgreSQL 19.0. Also mount the `postgres:19.0` volume at `/var/lib/postgresql` (not `/var/lib/postgresql/data`).
- **Grafana provisioning alignment**: Keep datasource UID in `grafana/provisioning/datasources/postgres.yaml` (`mercedes-postgres`, default, type `grafana-postgresql-datasource`) matching `grafana/dashboards/*.json`.
- **Dashboard consistency**: Keep cross-dashboard links, the `vin` selector variable, and glossary thresholds (`min_distance`, `min_park_minutes`, AC/DC classification) consistent across `grafana/dashboards/*.json` and `README.md`.
- **Dashboard screenshots**: Whenever modifying panels, layout, or visual styling in `grafana/dashboards/*.json`, regenerate the corresponding `1680x1024` PNG in `docs/images/` using the ephemeral demo workflow in [Updating Grafana Screenshots](#updating-grafana-screenshots) and update `README.md` if needed; if Docker or headless Chrome is unavailable, explicitly report that the screenshot still needs regeneration.
- **Environment template sync**: Update `.env.example` whenever adding or renaming variables referenced by `docker-compose.yaml` or Grafana provisioning.
- **Mercedes Me login lockout**: `mercedes_logger` halts automated logins after 3 consecutive failures—avoid repeated restart loops and re-authenticate via `mb_cli` per `README.md`.
- **Secrets**: Never commit `.env`, `POSTGRES_PASSWORD`, `GRAFANA_ADMIN_PASSWORD`, Mercedes Me credentials, or `mercedes_logger/conf/mb_token.json`.

## Updating Grafana Screenshots

Capture screenshots against an **ephemeral, isolated** PostgreSQL 19.0 + Grafana pair using synthetic demo data (`vin=W1K000000DEMO0001`, Stuttgart-Mitte `48.7760, 9.1800`). Never write demo rows into the live `mb-postgres` container and never commit screenshots showing a real VIN or GPS location.

### Dashboard Mapping

| Dashboard JSON | UID (`<uid>`) | Screenshot (`docs/images/`) |
| :--- | :--- | :--- |
| `mercedes_vehicle_status.json` | `mercedes-vehicle-status` | `vehicle-status.png` |
| `mercedes_trips.json` | `mercedes-trips` | `trips.png` |
| `mercedes_efficiency.json` | `mercedes-efficiency` | `efficiency.png` |
| `mercedes_charging.json` | `mercedes-charging` | `charging.png` |
| `mercedes_charging_stats.json` | `mercedes-charging-stats` | `charging-stats.png` |
| `mercedes_battery_health.json` | `mercedes-battery-health` | `battery-health.png` |
| `mercedes_parking.json` | `mercedes-parking` | `parking.png` |

### Ephemeral Capture Workflow

Run from the `mercedes_mate/` repository root:

1. **Start an isolated PostgreSQL 19.0 instance** (aliased as `postgres` so `grafana/provisioning/datasources/postgres.yaml` works unmodified):
   ```bash
   docker network create mb-screenshot-net
   docker run -d --name mb-screenshot-postgres --network mb-screenshot-net --network-alias postgres \
     -e POSTGRES_DB=mercedes -e POSTGRES_USER=mercedes -e POSTGRES_PASSWORD=demo_password \
     postgres:19.0
   until docker exec mb-screenshot-postgres pg_isready -U mercedes -d mercedes >/dev/null 2>&1; do sleep 1; done
   ```
2. **Create `vehicle_status` and seed synthetic `W1K000000DEMO0001` telemetry** via `docker exec -i mb-screenshot-postgres psql -U mercedes -d mercedes` (include multi-day trip, AC/DC charging, parking, and SoH history when regenerating the historical/session dashboards, plus a recent live point 3 minutes before `NOW()`).
3. **Start an ephemeral Grafana container** mounting the local provisioning and dashboards on a temporary port (e.g., `13001`):
   ```bash
   docker run -d --name mb-screenshot-grafana --network mb-screenshot-net -p 13001:3000 \
     -e GF_USERS_ALLOW_SIGN_UP=false \
     -e GF_AUTH_ANONYMOUS_ENABLED=true \
     -e GF_AUTH_ANONYMOUS_ORG_ROLE=Viewer \
     -e POSTGRES_HOST=postgres \
     -e POSTGRES_PORT=5432 \
     -e POSTGRES_DB=mercedes \
     -e POSTGRES_USER=mercedes \
     -e POSTGRES_PASSWORD=demo_password \
     -v "$PWD/grafana/provisioning:/etc/grafana/provisioning:ro" \
     -v "$PWD/grafana/dashboards:/etc/grafana/dashboards:ro" \
     grafana/grafana:13.3.1-ubuntu
   ```
   Wait for `http://localhost:13001/api/health` to succeed (Grafana also reloads edited dashboard JSONs automatically every `10s`).
   - **Running inside a devcontainer**: Because `-p 13001:3000` binds on the Docker host rather than the devcontainer's `localhost`, attach the devcontainer to `mb-screenshot-net` and address `http://mb-screenshot-grafana:3000` instead:
     ```bash
     docker network connect mb-screenshot-net "$(hostname)"
     until curl -sf http://mb-screenshot-grafana:3000/api/health >/dev/null; do sleep 1; done
     ```
4. **Capture the `1680x1024` screenshot** with headless Chrome:
   ```bash
   google-chrome --headless --no-sandbox --disable-gpu --window-size=1680,1024 --virtual-time-budget=15000 \
     --screenshot="docs/images/<image>.png" \
     "http://localhost:13001/d/<uid>?orgId=1&var-vin=W1K000000DEMO0001"
   ```
   - **Sidebar & map-tile gotchas**: On a fresh anonymous session at `1680x1024`, Grafana opens the left navigation sidebar (`~320px`), which squeezes wide tables (like `Trips`) and clips columns. For dashboards matching the repo's existing screenshots (top bar + variable selectors visible, left sidebar closed), use Chrome DevTools Protocol (`--remote-debugging-port`) to click `button[aria-label="Close menu"]` (do not use `&kiosk`, which hides the dashboard links and variable selectors) and wait ~6–8s after resizing before `Page.captureScreenshot` so remote OpenStreetMap tiles on `geomap` panels finish loading.
   - **Synthetic trip seeding**: Trip queries require `ignition_state` transitions (`'IGNITIONSTATE_ON'` → `'IGNITIONSTATE_LOCK'`) alongside `odo`, `distance_start`, `average_speed_start`, `electric_consumption_start`, `soc`, `range_electric`, `position_lat`, and `position_long` within the last 30 days (`<= NOW()`), with distance `>= 0.2 km` and duration `>= 60 s` to pass the default `min_distance=1` filter.
5. **Verify & clean up**: Inspect the PNG to confirm `1680x1024` dimensions, closed sidebar, populated panels, fully loaded map tiles, and demo-only data, then remove the temporary containers and network (disconnecting the devcontainer first if attached):
   ```bash
   docker network disconnect mb-screenshot-net "$(hostname)" 2>/dev/null || true
   docker rm -f mb-screenshot-grafana mb-screenshot-postgres
   docker network rm mb-screenshot-net
   ```
