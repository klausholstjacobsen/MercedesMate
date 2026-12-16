# Contributing to MercedesMate

Thank you for your interest in contributing to **MercedesMate**! Contributions to Grafana dashboards, SQL queries, Docker Compose configuration, and documentation are welcome.

## Ways to Contribute

- **Bug reports**: Use the [Bug Report](.github/ISSUE_TEMPLATE/bug_report.yml) template and redact any personal data (VINs, emails, GPS coordinates, tokens, passwords) before posting logs.
- **Dashboard & query improvements**: Open a pull request against `main` with clear notes on what changed and why.
- **Feature ideas**: Use the [Feature Request](.github/ISSUE_TEMPLATE/feature_request.yml) template.

## Dashboard & Stack Guidelines

- **Terminology & thresholds**: Follow the definitions in [GLOSSARY.md](GLOSSARY.md) (`Trip`, `Parking Session`, `Charging Session`, `Driving Efficiency`, `Standby Drain`, `Implied Full Range`).
- **Datasource & variables**: Keep all dashboards aligned with the provisioned PostgreSQL datasource UID (`mercedes-postgres`), the `vin` vehicle selector variable, and the cross-dashboard navigation links.
- **PostgreSQL 19.0 SQL**: Dashboards rely on PostgreSQL 19.0 features such as `LAST_VALUE(...) IGNORE NULLS` (see [docs/adr/0001-postgres-analytics-backend.md](docs/adr/0001-postgres-analytics-backend.md)).
- **Environment variables**: If you add or rename any variable in [docker-compose.yaml](docker-compose.yaml) or Grafana provisioning, update [.env.example](.env.example) and [README.md](README.md) in the same PR.
- **Screenshots & privacy**: Any updated screenshots in `docs/images/` **must** use synthetic demo data only (e.g., `W1K000000DEMO0001`, generic demo coordinates). Never commit screenshots, SQL examples, or logs containing a real VIN or personal location.

## Local Validation

Before opening a pull request, verify that Docker Compose and all Grafana dashboard JSON files validate cleanly:

```bash
# Validate docker-compose.yaml (requires .env; copy .env.example first on a fresh clone)
docker compose config --quiet

# Validate all Grafana dashboard JSON files
python3 -c '
import glob, json
for path in sorted(glob.glob("grafana/dashboards/*.json")):
    with open(path) as f:
        json.load(f)
    print("OK:", path)
'
```
