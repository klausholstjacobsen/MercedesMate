# 0001. Switch Analytics Storage Backend from InfluxDB 3 Core to PostgreSQL 19.0

## Status
Accepted

## Context
The `mercedes_mate` Compose stack previously ran InfluxDB 3 Core (`influxdb:3.12.2-core`), requiring an interactive admin token bootstrap step, two separate Grafana datasources (`mercedes-influxdb-influxql` and `mercedes-influxdb-sql`), and a `-- Mixed --` datasource workaround across dashboards. Because `mercedes_logger` writes sparse delta rows per AppTwin update, 6 of the 7 dashboards rely on `LAST_VALUE(...) IGNORE NULLS` window functions to forward-fill vehicle state—a feature newly supported natively in PostgreSQL 19.0.

## Decision
Replace InfluxDB 3 Core in `docker-compose.yaml` with the official `postgres:19.0` image (using the PostgreSQL 18+/19 volume path `/var/lib/postgresql`, `"${POSTGRES_PORT:-5432}:5432"` port mapping, and a single database user/password/database configured via `POSTGRES_*` variables in `.env`). Consolidate Grafana datasource provisioning into a single default PostgreSQL datasource (`uid: mercedes-postgres`), port all 7 dashboards to PostgreSQL 19 SQL (retaining `LAST_VALUE(...) IGNORE NULLS` and removing InfluxQL/DataFusion-specific syntax), and bump the `mercedes_logger` image tag to `2.0.0`. Treat PostgreSQL as a clean start without automated historical backfill from InfluxDB 3.

## Consequences
- Eliminates the one-time InfluxDB 3 admin token bootstrap step; `postgres:19.0`, `mercedes_logger`, and `grafana` share one set of `POSTGRES_*` credentials from `.env`.
- Collapses two InfluxDB datasources and the `-- Mixed --` panel workaround into a single standard PostgreSQL datasource.
- Requires PostgreSQL 19.0 or newer (earlier PostgreSQL versions lack `LAST_VALUE(...) IGNORE NULLS` and will fail on dashboard queries).
- Existing InfluxDB 3 history is not automatically migrated; switching is a fresh start for telemetry storage.
