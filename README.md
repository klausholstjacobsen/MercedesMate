# MercedesMate

**A self-hosted telemetry logger and Grafana analytics suite for Mercedes-Benz connected vehicles** (focused on EV & plug-in hybrid models), inspired by [TeslaMate](https://github.com/teslamate-org/teslamate).

![MercedesMate Vehicle Status Dashboard](docs/images/vehicle-status.png)

### Highlights

- **Real-time streaming telemetry**: Connects directly to the Mercedes-Benz AppTwin WebSocket API and publishes live updates over **MQTT**.
- **7 ready-to-use Grafana dashboards**: Track live [vehicle status](#1-vehicle-status), [trips & route maps](#2-trips), [driving efficiency](#3-efficiency), [charging curves](#4-charging), [AC/DC charging stats](#5-charging-stats), [battery health & range](#6-battery--range), and [standby parking drain](#7-parking).
- **Own your data**: Everything runs locally via Docker Compose with **PostgreSQL 19** storage — your credentials, OAuth tokens, and driving history stay on your own host.
- **Multi-vehicle ready**: Switch between multiple Mercedes-Benz vehicles from a single dashboard dropdown.

---

## Table of Contents

- [Vehicle Compatibility](#vehicle-compatibility)
- [Architecture](#architecture)
- [Privacy & Security](#privacy--security)
- [Grafana Users Guide](#grafana-users-guide)
  - [Navigation & Common Controls](#navigation--common-controls)
  - [Key Definitions](#key-definitions)
  - [Dashboards](#dashboards)
    - [1. Vehicle Status](#1-vehicle-status)
    - [2. Trips](#2-trips)
    - [3. Efficiency](#3-efficiency)
    - [4. Charging](#4-charging)
    - [5. Charging Stats](#5-charging-stats)
    - [6. Battery / Range](#6-battery--range)
    - [7. Parking](#7-parking)
- [Install Guide](#install-guide)
  - [Prerequisites](#prerequisites)
  - [Step 1: Clone the Repository](#step-1-clone-the-repository)
  - [Step 2: Configure Environment Variables](#step-2-configure-environment-variables)
  - [Step 3: Authenticate with Mercedes Me (2FA / Token Setup)](#step-3-authenticate-with-mercedes-me-2fa--token-setup)
  - [Step 4: Start the Full Stack](#step-4-start-the-full-stack)
  - [Step 5: Open Grafana](#step-5-open-grafana)
- [Operations & Troubleshooting](#operations--troubleshooting)
- [Acknowledgments](#acknowledgments)
- [Disclaimer](#disclaimer)
- [License](#license)

---

## Vehicle Compatibility

MercedesMate works with newer Mercedes-Benz vehicles that connect natively to the official **Mercedes me** / **Mercedes-Benz App** (via factory *Mercedes me connect* / Digital Extras with an active cellular communication module and Remote/Vehicle Status services — generally **MY 2019+** globally, plus select LTE-equipped **2016–2018** European models).

- **Verified vehicle**: Tested and verified with a **Mercedes-Benz CLA (C174)**.
- **Powertrains**: `mercedes_logger` ingests telemetry from EV, plug-in hybrid (PHEV), and combustion (ICE) vehicles, though the included Grafana dashboards are focused on **electric** metrics (SoC, electric range, charging, efficiency, and battery health). Individual fields such as `hv_battery_state_of_health` depend on what your specific vehicle platform reports.
- **Not supported**: Legacy *mbrace* vehicles, older cars using the Bluetooth *Mercedes me Adapter* OBD-II dongle, 3G-only modules without active cellular service, and *smart* vehicles.

---

## Architecture

The stack in [`docker-compose.yaml`](docker-compose.yaml) runs five containers across isolated Docker networks:

| Service | Container | Image | Purpose |
| :--- | :--- | :--- | :--- |
| `mercedes_logger` | `mb-logger` | `ghcr.io/klausholstjacobsen/mercedes_logger:2.0.1` | Runs on an `internal: true` network (no direct internet access). Authenticates with Mercedes-Benz CIAM via `egress_proxy`, streams AppTwin telemetry to MQTT (`mb/vehicle_status_updates`), auto-migrates schema, and writes mapped `vehicle_status` rows to PostgreSQL. |
| `egress_proxy` | `mb-egress-proxy` | `nginx:1.28.0-alpine-slim` | TLS SNI allowlist proxy ([`egress/nginx.conf`](egress/nginx.conf)) permitting outbound traffic from `mercedes_logger` **only** to the five official Mercedes-Benz CIAM & AppTwin hosts—without TLS termination—and logging every connection. |
| `mosquitto` | `mb-mosquitto` | `eclipse-mosquitto:2.0.22` | Local MQTT message broker on the internal network decoupling telemetry ingestion from database writes. |
| `postgres` | `mb-postgres` | `postgres:19.0` | PostgreSQL 19.0 relational database (`mercedes` DB) exposed on `POSTGRES_PORT` (default `5432`). Requires PostgreSQL 19+ for native `LAST_VALUE(...) IGNORE NULLS` window queries. |
| `grafana` | `mb-grafana` | `grafana/grafana:13.3.1-ubuntu` | Visualization UI exposed on `GRAFANA_PORT` (default `3000`) with a pre-provisioned PostgreSQL datasource and 7 dashboards. |

---

## Privacy & Security

Because `ghcr.io/klausholstjacobsen/mercedes_logger` is published as a pre-built, closed-source container image, the stack enforces network isolation and least privilege by default—so you do not have to take its behavior on trust:

- **Enforced egress allowlist**: `mb-logger` is attached **only** to the `mercedes_internal` (`internal: true`) Docker network, so it has no default route to the internet and cannot resolve external DNS. All outbound traffic must pass through [`egress_proxy`](egress/nginx.conf) (a small, auditable Nginx TLS SNI passthrough proxy) that allows **only** Mercedes-Benz CIAM (`id.mercedes-benz.com:443`, `ciam-1.mercedes-benz.com.cn:443`) and AppTwin WebSocket (`websocket.{emea,amap,cn}-prod.mobilesdk.mercedes-benz.com:443`) while keeping end-to-end TLS intact. Every connection attempt is logged (`docker compose logs -f egress_proxy`).
- **No Mercedes password in `.env`**: Your Mercedes Me password and 2FA code are entered interactively once during [Step 3](#step-3-authenticate-with-mercedes-me-2fa--token-setup) via `mb_cli` and are never stored in `.env` or passed into the running logger container. Runtime authentication uses only the OAuth2 token file `./mercedes_logger/conf/mb_token.json` (`0600` permissions).
- **Hardened containers**: `mb-logger` runs with a read-only root filesystem (`read_only: true`), all Linux capabilities dropped (`cap_drop: [ALL]`), `no-new-privileges:true`, and scoped per-service environment variables.

See [`SECURITY.md`](SECURITY.md) for the complete host table, optional non-root setup, and verification commands.

---

## Grafana Users Guide

After logging into Grafana (`http://localhost:3000` by default, or `GRAFANA_PORT`), open **Dashboards → Mercedes** to view all 7 provisioned dashboards.

### Navigation & Common Controls

- **Vehicle (`vin`) selector**: Every dashboard includes a **Vehicle** dropdown at the top left populated from distinct `vin` values in `vehicle_status`. If you monitor more than one Mercedes-Benz vehicle, switch between them here.
- **Cross-dashboard link bar**: Each dashboard header contains quick-navigation buttons (**Vehicle Status**, **Trips**, **Charging**, **Charging Stats**, **Battery / Range**, **Efficiency**, **Parking**) so you can jump between views without leaving the folder.
- **Time range & zoom**: Each dashboard comes with a tailored default window (`24h` for Vehicle Status, `7d` for Charging, `30d` for Trips / Efficiency / Charging Stats / Parking, `90d` for Battery / Range). When inspecting an individual trip or charging session on a wide 30-day window, click-and-drag across the time-series plot to zoom into that episode.

### Key Definitions

The dashboards derive higher-level sessions and metrics directly from raw telemetry using the definitions in [`GLOSSARY.md`](GLOSSARY.md):

- **Trip**: A continuous driving episode bounded by a single ignition-on cycle (`IGNITIONSTATE_ON` / `IGNITIONSTATE_START`) of at least `0.2 km` and at least `1 minute`.
- **Parking Session**: A continuous stationary period with ignition off, not charging, and not preconditioning, lasting at least `15 minutes`, during which standby SoC loss is measured.
- **Charging Session**: A continuous period of energy delivery to the high-voltage battery lasting at least `2 minutes` or gaining at least `1%` SoC, classified as **DC** (peak power `>= 15 kW` or fast/DC charging status) or **AC**.
- **Driving Efficiency**: Energy consumed per `100 km` driven (`kWh/100km`).
- **Standby Drain**: Loss of state of charge (`%`) while parked and not charging or preconditioning (excluding range-estimator changes from occupancy or ambient temperature).
- **Implied Full Range**: Estimated `100%` electric range extrapolated from the vehicle's reported electric range and current SoC (`range_electric / (soc / 100)`).

---

### Dashboards

#### 1. Vehicle Status

**Purpose**: Live at-a-glance overview of your vehicle's current state (refreshes every `1m`, default window `Last 24 hours`).

![Vehicle Status Dashboard](docs/images/vehicle-status.png)

- **EV & Mileage**: State of Charge gauge with your configured charge limit (`max_soc`), current electric range (`km`), odometer (`km`), and relative timestamp of the last received update.
- **Battery & Charging**: 12V starter battery status, HV battery State of Health (`%`) and health status, live charge power (`kW`), and charge port state (flap open/closed, coupler plugged/unplugged, inlet lock).
- **Body & Climate**: Overall door/lock status, window status, ignition state, and climate preconditioning state.
- **Tires & Location**: Per-wheel tire pressures (`bar`) and a live **Location** map centered on the vehicle's last reported GPS coordinates and heading.

---

#### 2. Trips

**Purpose**: Ignition-based trip log, route map, and per-trip telemetry breakdown (default window `Last 30 days`).

![Trips Dashboard](docs/images/trips.png)

- **Trip Filter (`min_distance`)**: Toggle between **Trips (>= 0.2 km & >= 1 min)** (default, filters out brief accessory/ignition toggles) and **All Ignition Cycles** (`0`).
- **Interactive Trip Table**: Lists start/end time, duration, distance, SoC used, efficiency, and start/end odometer.
  - **Click any row** (or use the **Selected Trip** dropdown) to inspect that trip on the map and in the lower chart.
- **Trip Route Map**: Displays all GPS breadcrumbs logged during the selected trip along with start/end markers (`Start`, `End` / `Current`) on the right side of the dashboard.
- **Selected Trip Chart**: Dual-axis plot of **SoC & Electric Range** whose x-axis automatically fits the selected trip's duration and whose y-axes start at `0`.

---

#### 3. Efficiency

**Purpose**: Analyze how speed, trip length, and daily driving patterns affect energy consumption (default window `Last 30 days`).

![Efficiency Dashboard](docs/images/efficiency.png)

- **Summary stats**: Weighted efficiency (`kWh/100km`), total energy consumed (`kWh`), total distance (`km`), best trip, worst trip, and **Range Accuracy** (actual distance driven divided by reported electric range consumed).
- **Efficiency vs. Average Speed** & **Efficiency vs. Trip Distance**: Scatter plots highlighting aerodynamic drag at highway speeds and warm-up penalties on short trips.
- **Efficiency & Distance Over Time**: Daily grouped bar chart comparing daily average `kWh/100km` against total kilometers driven.

---

#### 4. Charging

**Purpose**: Live monitor for an ongoing charging session—or the most recent completed session when unplugged (refreshes every `30s`, default window `Last 7 days`).

![Charging Dashboard](docs/images/charging.png)

- **Session State**: Indicates `Active Charging`, `Idle — Last Session`, or `Idle (No Recent Session)`.
- **Live Metrics**: Current SoC vs. configured charge limit, current & peak charging power (`kW`), range gained (`km`), estimated energy added (`kWh`, trapezoid-integrated from charging power), elapsed duration, and **Predicted End Time** (extrapolated in UTC when actively charging below `max_soc`).
- **Time-Series**: Tracks **SoC & Electric Range** and **Charging Power** throughout the session.

---

#### 5. Charging Stats

**Purpose**: Historical log of AC and DC charging sessions and per-session DC/AC charge curves (default window `Last 30 days`).

![Charging Stats Dashboard](docs/images/charging-stats.png)

- **Filters**: Filter by **Charger Type** (`All`, `DC`, `AC`) and pick a session via the **Session** dropdown or by clicking any row in the **Charging Sessions** table.
- **Session KPIs**: Duration, start → end SoC, range gained, estimated energy added (`kWh`), peak power, and average power.
- **Charge Curve: Power & SoC**: Dual-axis XY scatter/line plot of charging power (`kW`, left axis starting at `0 kW`) and State of Charge (`%`, right axis fixed `0–100%`) over elapsed session time (`min`) for the selected session, making DC fast-charging taper behavior easy to inspect.

---

#### 6. Battery / Range

**Purpose**: Long-term battery health, usable capacity estimation, and range consistency tracking (default window `Last 90 days`).

![Battery / Range Dashboard](docs/images/battery-health.png)

- **Headline Metrics**: Current SoC, **Implied 100% Range** (projected range at 100% SoC), reported **HV Battery SoH** (`%`), **Est. Usable Capacity** (`kWh`, estimated from charging sessions with `>= 20%` SoC gain), total driving energy consumed, overall efficiency, and average standby drain (`%/day`).
- **Long-Term Trends**:
  - **Calculated 100% Range & Reported Range Over Time**
  - **Calculated Battery Capacity & HV SoH Over Time**: Error bars show the worst-case `±1.0% ΔSoC` uncertainty caused by whole-percent SoC reporting (`±0.5%` at both start and end) around each session's calculated capacity alongside reported HV SoH.
  - **SoC Over Time**
  - **Standby Drain Over Time (>= 15 min Parked)**

---

#### 7. Parking

**Purpose**: Quantify standby SoC loss while the vehicle is parked (default window `Last 30 days`).

![Parking Dashboard](docs/images/parking.png)

- **Min Parked (`min_park_minutes`) filter**: Choose minimum parking duration (`>= 15 min`, `>= 30 min`, `>= 1 hour`, `>= 2 hours`, `All idle intervals`) to separate short stops from overnight or multi-day parking.
- **Summary KPIs**: Total parking sessions, cumulative parked time, total SoC lost (`%`), and average drain rate (`%/day`).
- **Parking Sessions Table & Chart**: Per-session start/end time, duration, start/end SoC, SoC lost, and normalized daily drain rate (`%/day`), plus a per-session chart of SoC lost and duration.

---

## Install Guide

Follow these steps to bring up the entire stack from a clean checkout.

### Prerequisites

- **Docker Engine** and **Docker Compose v2** (`docker compose`) on a **`linux/amd64`** or **`linux/arm64`** host
- A **Mercedes Me** account with an active, linked vehicle
- Pull access to the `mercedes_logger` Docker image (`ghcr.io/klausholstjacobsen/mercedes_logger:2.0.1` in [`docker-compose.yaml`](docker-compose.yaml))

> [!NOTE]
> `ghcr.io/klausholstjacobsen/mercedes_logger` is publicly available on GitHub Container Registry as a **pre-built, closed-source** container image (published for `linux/amd64` and `linux/arm64`). If you host your own build or mirror of `mercedes_logger`, update the `image:` field in [`docker-compose.yaml`](docker-compose.yaml) before starting the stack.

### Step 1: Clone the Repository

```bash
git clone https://github.com/klausholstjacobsen/MercedesMate.git mercedes_mate
cd mercedes_mate
```

### Step 2: Configure Environment Variables

Copy [`.env.example`](.env.example) to `.env` and fill in your PostgreSQL password and Grafana admin password:

```bash
cp .env.example .env
```

Edit `.env`:

```dotenv
POSTGRES_HOST=postgres
POSTGRES_PORT=5432
POSTGRES_DB=mercedes
POSTGRES_USER=mercedes
POSTGRES_PASSWORD='some-strong-db-password'
MQTT_BROKER_URI=tcp://mosquitto:1883
GRAFANA_PORT=3000
GRAFANA_ADMIN_PASSWORD='some-strong-password'
```

> [!NOTE]
> You do **not** need to put your Mercedes Me password in `.env`. Step 3 prompts for it interactively once via `mb_cli` and saves only the resulting OAuth2 token to `./mercedes_logger/conf/mb_token.json`.

### Step 3: Authenticate with Mercedes Me (2FA / Token Setup)

The system authenticates with Mercedes using OAuth2. Start `egress_proxy` (so `mb_cli` can reach `id.mercedes-benz.com` through the allowlist proxy) and run the one-time authentication command below:

```bash
docker compose up -d egress_proxy
docker compose run --rm --no-deps --entrypoint /app/bin/mb_cli mercedes_logger \
  -u "your.email@example.com" \
  --auth-only \
  --save-token /app/conf/mb_token.json
```

Enter your password and the 6-digit OTP verification code when prompted. If your Mercedes Me account is outside Europe, add `-r "North America"`, `-r "Asia-Pacific"`, or `-r "China"`.

> [!WARNING]
> To protect your account from lockouts, `mercedes_logger` tracks consecutive failed login attempts and stops attempting automated logins after 3 consecutive failures. Always verify credentials or generate `mb_token.json` with `mb_cli` if login fails.

### Step 4: Start the Full Stack

Bring up all five services (Docker will automatically initialize PostgreSQL 19.0 and create the named volumes for `postgres`, `mosquitto`, and `grafana`, plus `./mercedes_logger/conf` and `./mercedes_logger/log` on the host):

```bash
docker compose up -d
```

Check container health and logs:

```bash
docker compose ps
docker compose logs -f mercedes_logger
```

You should see `postgres_data_service` connect to PostgreSQL, auto-create the `vehicle_status` table, and `mercedes_data_service` connect to the Mercedes-Benz AppTwin WebSocket and begin persisting `vehicle_status` rows.

### Step 5: Open Grafana

1. Navigate to **`http://localhost:3000`** (or `http://<server-ip>:<GRAFANA_PORT>` if you changed `GRAFANA_PORT` in `.env`).
2. Sign in with your Grafana admin credentials:
   - **Username**: `admin`
   - **Password**: the `GRAFANA_ADMIN_PASSWORD` you set in `.env`
3. Go to **Dashboards → Mercedes** and select **Vehicle Status** (or any of the 7 dashboards).

---

## Operations & Troubleshooting

- **PostgreSQL stays `unhealthy`**: Verify `POSTGRES_PASSWORD`, `POSTGRES_USER`, and `POSTGRES_DB` in `.env` and inspect `docker compose logs postgres`.
- **Dashboards show `No data` right after install**: Mercedes-Benz AppTwin pushes vehicle state updates when the vehicle wakes up, locks/unlocks, starts charging, or drives. Once the first `vehicle_status` row arrives in PostgreSQL, the **Vehicle (`vin`)** dropdown and panels populate automatically.
- **Re-authenticating Mercedes Me**: Remove `./mercedes_logger/conf/mb_token.json` (and any `.failures` state file in `./mercedes_logger/conf/`) and re-run the `mb_cli` command from Step 3, then restart `mercedes_logger`:
  ```bash
  docker compose restart mercedes_logger
  ```
- **Backing up data**: PostgreSQL, Mosquitto, and Grafana state live in Docker named volumes (`postgres_data`, `mosquitto_data`, `mosquitto_log`, `grafana_data`), while `mercedes_logger` config/logs live in `./mercedes_logger/conf` and `./mercedes_logger/log`. To take a logical backup of PostgreSQL:
  ```bash
  docker exec mb-postgres pg_dump -U "${POSTGRES_USER:-mercedes}" -Fc "${POSTGRES_DB:-mercedes}" > mercedes_backup.dump
  ```

---

## Acknowledgments

MercedesMate is inspired by these great open-source projects — go check them out and give them some love:

- **[TeslaMate](https://github.com/teslamate-org/teslamate)** — Inspiration for the self-hosted telemetry & Grafana analytics concept (and the name!).
- **[mbapi2020](https://github.com/renenulschde/mbapi2020)** & **[TA2k/ioBroker.mercedesme](https://github.com/TA2k/ioBroker.mercedesme)** — Inspiration and community groundwork for Mercedes-Benz API connectivity.

---

## Disclaimer

- **No affiliation**: MercedesMate is an independent project and is **not affiliated with, endorsed by, or sponsored by Mercedes-Benz Group AG**. "Mercedes-Benz", "Mercedes Me", and related marks are trademarks of their respective owners.
- **Unofficial API**: `mercedes_logger` connects to the unofficial Mercedes-Benz CIAM and AppTwin APIs, which may change, enforce rate limits, or stop working without notice. Use at your own risk.
- **Credentials & privacy**: Your OAuth2 tokens (`./mercedes_logger/conf/mb_token.json`) stay on your own host and are only used by the local `mercedes_logger` container to authenticate with Mercedes-Benz servers — see [`SECURITY.md`](SECURITY.md) for the full host list and verification commands.

---

## License

The contents of this repository (Docker Compose configuration, Grafana provisioning and dashboards, and documentation) are licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

The pre-built `ghcr.io/klausholstjacobsen/mercedes_logger` container image is closed-source and provided free for self-hosting; it is not covered by this repository's MIT License. Third-party open-source license notices for libraries linked into the logger are bundled inside the container image at `/app/licenses/THIRD_PARTY_LICENSES.txt`.
