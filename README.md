# Open Source Data Platform Lab

A self-hosted analytics platform built with **Dagster**, **dbt Core**, **DuckDB** and **PostgreSQL**.
It is the single, reproducible sandbox behind everything I do around the Dagster and dbt
open-source projects: reproducing issues, testing new releases, writing tutorials and
running benchmarks.

> **Status:** skeleton, December 2026. Content lands week by week, see the [roadmap](#roadmap).

## Why this repository exists

| Use case | Where it lives |
| --- | --- |
| Reproduce a reported bug before proposing a fix, with a minimal runnable example linked from the GitHub issue | [`reproductions/`](reproductions/) |
| Test a new Dagster or dbt feature as soon as it ships, with the version tested and its limits | [`feature-labs/`](feature-labs/) |
| Learn and teach the building blocks with step-by-step tutorials | [`tutorials/`](tutorials/) |
| Publish benchmarks anyone can rerun | [`feature-labs/benchmarks/`](feature-labs/benchmarks/) |
| Run the whole platform locally or in a production-like setup | [`deployments/`](deployments/) |
| Describe how the pieces fit together | [`architecture/`](architecture/) |
| Long-form guides, from local development to production | [`documentation/`](documentation/) |

One rule for every folder: **someone who has never talked to me must be able to reproduce it.**

## Stack

Dagster · dbt Core · DuckDB · PostgreSQL · Python (uv) · Docker · FastAPI · GitHub Actions

## Repository layout

```text
open-source-data-platform-lab/
├── architecture/              how the platform fits together (diagrams as code)
├── deployments/
│   ├── docker/                local, reproducible environment (Docker Compose)
│   └── production/            production-like setup (Helm on Kubernetes, CI/CD)
├── tutorials/
│   ├── dagster/               assets, partitions, asset checks, components
│   ├── dbt/                   layered models, incremental models, snapshots, data tests
│   └── integrations/          dagster-dbt, dagster-duckdb
├── feature-labs/
│   ├── dagster-releases/      new Dagster features, tested on release
│   ├── dbt-releases/          new dbt features, tested on release
│   └── benchmarks/            reproducible performance comparisons
├── reproductions/             minimal reproductions of reported issues
├── documentation/             long-form guides and the lab template
└── README.md
```

## Lab standard

Every lab (tutorial, feature lab, reproduction or benchmark) ships with:

1. A README that explains the need
2. The exact versions tested
3. A short technical architecture
4. A reproducible Docker environment
5. A demonstration
6. Observations and limits
7. A link to the original feature, issue or pull request

Start from the [lab template](documentation/lab-template.md).

## Roadmap

| Week (from 30 Nov 2026) | Milestone |
| --- | --- |
| W1 | Repository skeleton |
| W3 | First Dagster lab: assets, partitions and asset checks on DuckDB |
| W4 | First dbt lab: incremental models, snapshots and tests, orchestrated by Dagster |
| W5 to W6 | First external contribution, documentation first |
| W7 | First reproducible benchmark |
| W9 | Dagster + dbt guide, from local development to production |
| W12 | Review and plan the next quarter |

## Upstream projects I follow

- [dagster-io/dagster](https://github.com/dagster-io/dagster), especially the `dagster-dbt` library
- [dbt-labs/dbt-core](https://github.com/dbt-labs/dbt-core) and [dbt-labs/dbt-adapters](https://github.com/dbt-labs/dbt-adapters)
- [duckdb/dbt-duckdb](https://github.com/duckdb/dbt-duckdb)
- [dbt-labs/dbt-mcp](https://github.com/dbt-labs/dbt-mcp)

## License

[MIT](LICENSE)
