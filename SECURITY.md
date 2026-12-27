# Security & Privacy Policy

## Supported Versions

Only the latest release in the `2.x` series is actively supported with fixes and updates.

| Version | Supported |
| :--- | :--- |
| `2.x` | Yes |

## Network Connections & Outbound Hosts

The `ghcr.io/klausholstjacobsen/mercedes_logger` container image is built from the open-source [`klausholstjacobsen/MercedesLogger`](https://github.com/klausholstjacobsen/MercedesLogger) repository. This section documents every network connection it makes and how you can independently verify it on your own host.

`mercedes_logger` makes **no** telemetry, analytics, crash-reporting, update-check, or third-party network calls. Its entire network footprint consists of:

| Direction | Host / Service | Port | Protocol | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| Outbound (Internet) | `id.mercedes-benz.com` | `443` | HTTPS (TLS) | Mercedes-Benz CIAM OAuth2 login (Europe, North America, Asia-Pacific) and access-token refresh |
| Outbound (Internet) | `ciam-1.mercedes-benz.com.cn` | `443` | HTTPS (TLS) | Mercedes-Benz CIAM OAuth2 login and refresh (China region only) |
| Outbound (Internet) | `websocket.emea-prod.mobilesdk.mercedes-benz.com` | `443` | WSS (TLS) | Mercedes-Benz AppTwin real-time vehicle telemetry stream (Europe) |
| Outbound (Internet) | `websocket.amap-prod.mobilesdk.mercedes-benz.com` | `443` | WSS (TLS) | Mercedes-Benz AppTwin real-time vehicle telemetry stream (North America / Asia-Pacific) |
| Outbound (Internet) | `websocket.cn-prod.mobilesdk.mercedes-benz.com` | `443` | WSS (TLS) | Mercedes-Benz AppTwin real-time vehicle telemetry stream (China) |
| Local (Docker bridge) | `mosquitto` | `1883` | TCP (MQTT) | Publishes decoded vehicle status messages to `mb/vehicle_status_updates` |
| Local (Docker bridge) | `postgres` | `5432` | TCP (PostgreSQL) | Persists mapped `vehicle_status` rows into the local `mercedes` database |

> [!NOTE]
> Only the **one** CIAM host and **one** AppTwin WebSocket host matching your account region are contacted.

## Credential & OAuth Token Handling

- **Required Mercedes Me credentials for proactive session rotation**: Because Mercedes-Benz AppTwin enforces an ~17.5-hour HTTP 429 rate limit per OAuth2 grant that `refresh_token` alone does not reset, `MERCEDES_USER_NAME` and `MERCEDES_PASSWORD` are configured in `.env` and passed **only** to `mb-logger` to enable proactive 17-hour OAuth2 PKCE relogin.
- **Initial 2FA login & local token storage**: Interactive 2FA login via `mb_cli` (Step 3 of `README.md`) prompts for your Mercedes Me password (with terminal echo disabled) and 6-digit OTP, exchanges them directly with the Mercedes-Benz CIAM endpoint above, and persists the resulting OAuth2 token file to `./mercedes_logger/conf/mb_token.json` (`access_token`, `refresh_token`, `token_type`, `expires_in`, `scope`, `expires_at`) atomically with `0600` file permissions.
- **No secret logging**: Passwords, OTP codes, and OAuth tokens are never written to stdout or `./mercedes_logger/log/`.
- **Account lockout protection**: `mercedes_logger` tracks consecutive failed login attempts and halts automated authentication after 3 consecutive failures.
- **Scoped container environment variables**: `docker-compose.yaml` passes only the exact environment variables each service requires (no shared `env_file: .env`). `mb-logger` never receives `GRAFANA_ADMIN_PASSWORD`, and `postgres`, `mosquitto`, and `grafana` never receive Mercedes credentials.

## Container Hardening

In [`docker-compose.yaml`](docker-compose.yaml), `mercedes_logger` runs with:

- `read_only: true` — immutable root filesystem; only `/app/conf`, `/app/log`, and a bounded `/tmp` (`tmpfs`, `16M`, `noexec,nosuid,nodev`) are writable
- `cap_drop: [ALL]` — all Linux kernel capabilities dropped
- `security_opt: [no-new-privileges:true]` — prevents privilege escalation (applied across all four services)

### Optional: Run `mercedes_logger` as a Non-Root User

To also drop UID 0 inside `mb-logger`, prepare host ownership on the two bind-mounted directories and add a local `docker-compose.override.yaml`:

```bash
mkdir -p ./mercedes_logger/conf ./mercedes_logger/log
sudo chown -R 1000:1000 ./mercedes_logger/conf ./mercedes_logger/log
```

```yaml
# docker-compose.override.yaml
services:
  mercedes_logger:
    user: "1000:1000"
```

## Verifying Outbound Traffic Yourself

You do not have to take this document on trust—you can inspect `mb-logger`'s live network activity directly on your Docker host:

1. **Inspect active sockets inside `mb-logger`'s network namespace**:
   ```bash
   docker run --rm --net=container:mb-logger nicolaka/netshoot ss -tupn
   ```
2. **Capture every non-local packet leaving `mb-logger`** (DNS + TLS handshakes/SNI):
   ```bash
   docker run --rm --net=container:mb-logger nicolaka/netshoot \
     tcpdump -ni eth0 'not (host mosquitto or host postgres)'
   ```
3. **Inspect DNS queries**: Point Docker or your host at a DNS logger (such as Pi-hole, AdGuard Home, or CoreDNS) and verify that `mb-logger` only resolves `mosquitto`, `postgres`, and your regional `*.mercedes-benz.com` endpoints.

## Reporting a Vulnerability

Please **do not** report security vulnerabilities through public GitHub issues.

Instead, report them privately using [GitHub Security Advisories](https://github.com/klausholstjacobsen/MercedesMate/security/advisories/new) with as much detail as possible to reproduce the issue.

## Protecting Your Secrets in Public Issues & Logs

When opening bug reports or discussions, **never** include:

- Your `.env` file or any `POSTGRES_PASSWORD`, `GRAFANA_ADMIN_PASSWORD`, or Mercedes Me credentials
- `./mercedes_logger/conf/mb_token.json` or any OAuth access/refresh tokens
- Raw, unredacted `mercedes_logger` logs containing your real VIN, email address, or GPS coordinates
- Database dumps (`*.dump`) or screenshots showing real VINs or personal locations

If you accidentally expose a Mercedes Me refresh token or password, change your Mercedes Me password immediately and delete `./mercedes_logger/conf/mb_token.json` before re-authenticating with `mb_cli`.
