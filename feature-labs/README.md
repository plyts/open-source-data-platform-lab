# Feature labs

New Dagster and dbt features, tested as soon as they ship: what they do, how they behave
on a real project, and where they stop.

| Folder | Purpose |
| --- | --- |
| [`dagster-releases/`](dagster-releases/) | New Dagster features |
| [`dbt-releases/`](dbt-releases/) | New dbt features |
| [`benchmarks/`](benchmarks/) | Reproducible performance comparisons |

Naming: `<version>-<feature>/`, for example `1.13-partitioned-asset-checks/`.

Each lab links to the release notes or pull request that introduced the feature, and
states clearly what was observed and what was not tested.
