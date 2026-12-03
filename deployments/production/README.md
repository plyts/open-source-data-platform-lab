# Production-like deployment

The same platform, deployed the way a team would run it.

## Planned

- Dagster deployed with its official Helm chart on a local Kubernetes cluster (kind)
- PostgreSQL for Dagster storage, secrets kept out of the repository
- CI/CD with GitHub Actions: lint, tests, `dbt build`, image build
- A runbook: deploy, roll back, upgrade Dagster and dbt

## Done when

- The deployment is reproducible from this folder and its README
- Every manual step is either scripted or written down

**Status:** empty, planned for W9.
