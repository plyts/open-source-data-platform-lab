# Architecture

How the platform fits together. Diagrams are written as code (Mermaid) so they render on
GitHub and can be reviewed in a diff like any other change.

## Target architecture

```mermaid
flowchart LR
    src["Sources<br/>CSV seeds, public APIs"] --> dagster["Dagster<br/>assets, schedules, asset checks"]
    dagster -->|"runs"| dbt["dbt Core<br/>models and tests"]
    dbt --> duckdb[("DuckDB<br/>analytical warehouse")]
    dagster --> pg[("PostgreSQL<br/>Dagster run and event storage")]
    duckdb --> api["FastAPI<br/>serving layer"]
    ci["GitHub Actions<br/>lint, tests, dbt build"] -.-> dagster
```

## What goes here

- One file per view: data flow, deployment, CI/CD
- Each decision that shapes the platform, written as a short note: context, decision, consequences

**Status:** first diagram above; detailed views arrive with the first labs (W3 and W4).
