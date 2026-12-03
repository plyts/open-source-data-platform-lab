# Local environment (Docker Compose)

The environment every lab runs on, started with `docker compose up`.

## Planned services

- Dagster webserver and daemon, plus a code location for the labs
- PostgreSQL for Dagster run, event and schedule storage
- A DuckDB file as the analytical warehouse, mounted as a volume
- FastAPI, later, to serve curated tables

## Done when

- A fresh clone runs with `docker compose up` and nothing else
- Versions are pinned and listed in this README
- Data is reset with a single documented command

**Status:** empty, planned for W3.
