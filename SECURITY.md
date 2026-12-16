# Security Policy

## Supported Versions

Only the latest release in the `2.x` series is actively supported with fixes and updates.

| Version | Supported |
| :--- | :--- |
| `2.x` | Yes |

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
