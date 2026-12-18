# Security & Privacy Policy

## Supported Versions

Only the latest release in the `2.x` series is actively supported with fixes and updates.

| Version | Supported |
| :--- | :--- |
| `2.x` | Yes |

## Network Connections & Outbound Hosts

Because `ghcr.io/klausholstjacobsen/mercedes_logger` is distributed as a pre-built, closed-source container image, this section documents every network connection it makes and how you can independently verify it on your own host.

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

## Enforced Egress Allowlist (`egress_proxy`)

Rather than relying on trust alone, [`docker-compose.yaml`](docker-compose.yaml) enforces the host table above at the Docker network layer:

1. **No direct internet or external DNS for `mb-logger`**: `mercedes_logger` is attached **only** to the `mercedes_internal` network (`internal: true`), which has no default gateway and does not forward external DNS queries. Any attempt by `mb-logger` to dial an arbitrary IP or resolve an unlisted domain fails immediately (`Network is unreachable` / DNS error).
2. **Auditable TLS SNI allowlist proxy**: `mercedes_logger` resolves the five official Mercedes-Benz hostnames (via `extra_hosts`) to `egress_proxy` (`nginx:1.28.0-alpine-slim`), configured by the read-only, plain-text [`egress/nginx.conf`](egress/nginx.conf).
3. **End-to-end TLS preserved (no MITM)**: `egress_proxy` uses Nginx's `ngx_stream_ssl_preread_module` (`ssl_preread on`) to inspect only the unencrypted TLS ClientHello SNI header and tunnel encrypted TCP bytes directly to the matching Mercedes-Benz server. `egress_proxy` never decrypts tokens, credentials, or telemetry, and `mb-logger` still verifies the genuine Mercedes-Benz TLS certificates. Any connection with an unlisted or missing SNI is rejected immediately with zero bytes forwarded.
4. **Live connection audit log**: Every connection attempt (allowed or rejected), its SNI hostname, resolved upstream IP, byte counts, and status code are written to `egress_proxy` stdout (`docker compose logs -f egress_proxy`).

If the default internal `/28` subnet (`172.30.240.0/28`) overlaps with your LAN or VPN, override `EGRESS_SUBNET` and `EGRESS_PROXY_IP` in `.env`.

## Credential & OAuth Token Handling

- **No password stored in `.env` or passed to the running logger**: Interactive 2FA login via `mb_cli` (Step 3 of `README.md`) prompts for your Mercedes Me password (with terminal echo disabled) and 6-digit OTP, exchanges them directly with the Mercedes-Benz CIAM endpoint above, and discards them from memory when `mb_cli` exits.
- **Token-only runtime**: The long-running `mb-logger` container authenticates solely with the OAuth2 token file `./mercedes_logger/conf/mb_token.json` (`access_token`, `refresh_token`, `token_type`, `expires_in`, `scope`, `expires_at`), written atomically with `0600` file permissions.
- **No secret logging**: Passwords, OTP codes, and OAuth tokens are never written to stdout or `./mercedes_logger/log/`.
- **Account lockout protection**: `mercedes_logger` tracks consecutive failed login attempts and halts automated authentication after 3 consecutive failures.
- **Scoped container environment variables**: `docker-compose.yaml` passes only the exact environment variables each service requires (no shared `env_file: .env`). `mb-logger` never receives `GRAFANA_ADMIN_PASSWORD` or Mercedes account passwords, and `postgres`/`grafana` never receive Mercedes credentials.

## Container Hardening

In [`docker-compose.yaml`](docker-compose.yaml):

- **`mercedes_logger`** runs with:
  - `networks: [mercedes_internal]` (`internal: true`) — no direct internet access
  - `read_only: true` — immutable root filesystem; only `/app/conf`, `/app/log`, and a bounded `/tmp` (`tmpfs`, `16M`, `noexec,nosuid,nodev`) are writable
  - `cap_drop: [ALL]` — all Linux kernel capabilities dropped
  - `security_opt: [no-new-privileges:true]` — prevents privilege escalation (applied across all services)
- **`egress_proxy`** runs with `read_only: true`, a read-only [`egress/nginx.conf`](egress/nginx.conf) mount, an `8M` `noexec,nosuid,nodev` `/tmp` `tmpfs`, `cap_drop: [ALL]` with only `NET_BIND_SERVICE`, `SETGID`, and `SETUID` added so Nginx can bind `:443` and drop worker processes to the unprivileged `nginx` user, and `no-new-privileges:true`.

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

You do not have to take this document on trust—you can inspect and test `mb-logger`'s network isolation directly on your Docker host:

1. **Stream the built-in egress allowlist audit log** (shows every SNI, upstream IP, byte count, and status):
   ```bash
   docker compose logs -f egress_proxy
   ```
2. **Verify `mb-logger` has no direct internet route** (should fail with `Network is unreachable`):
   ```bash
   docker run --rm --net=container:mb-logger nicolaka/netshoot nc -zv -w 3 1.1.1.1 443
   ```
3. **Inspect active sockets or capture packets inside `mb-logger`'s network namespace**:
   ```bash
   docker run --rm --net=container:mb-logger nicolaka/netshoot ss -tupn
   docker run --rm --net=container:mb-logger nicolaka/netshoot \
     tcpdump -ni eth0 'not (host mosquitto or host postgres)'
   ```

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
