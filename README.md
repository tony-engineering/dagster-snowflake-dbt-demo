# Dagster + Snowflake + dbt Demo

[![Dagger CI](https://github.com/tony-engineering/dagster-snowflake-dbt-demo/actions/workflows/dagger-ci.yml/badge.svg)](https://github.com/tony-engineering/dagster-snowflake-dbt-demo/actions/workflows/dagger-ci.yml)

Demo repository for a small modern data stack:

- `dbt_demo` defines SQL models over Snowflake data
- `dagster-demo` exposes those dbt models as Dagster assets and orchestrates runs
- GitHub Actions runs a Dagger-based CI pipeline to validate the repo

## Architecture

```mermaid
flowchart LR
    sf[(Snowflake source data)]

    subgraph dbt["dbt project: dbt_demo"]
        stg_base["stg_french_data_companies"]
        stg_year["stg_french_companies_by_year<br/>(yearly partitioned model)"]
        summary["french_tech_companies_summary"]
        stg_base --> stg_year
        stg_year --> summary
    end

    subgraph dagster["Dagster project: dagster-demo"]
        orchestration["Dagster orchestration"]
        yearly["Yearly partitioned dbt asset"]
        summary_asset["Summary dbt asset"]
        report["create_french_tech_report asset"]
        orchestration --> yearly
        orchestration --> summary_asset
        yearly --> summary_asset
        orchestration --> report
    end

    subgraph ci["Validation"]
        gha["GitHub Actions"]
        dagger["Dagger CI pipeline"]
        gha --> dagger
    end

    sf --> stg_base
    stg_year --> yearly
    summary --> summary_asset
    stg_base --> report
    summary --> report
    dagger --> orchestration
    dagger --> stg_base
```

## Repository Layout

```text
.
├── dagster-demo/          # Dagster code location, assets, tests, packaging
│   ├── src/dagster_demo/
│   └── tests/
├── dbt_demo/              # dbt project: models, macros, seeds, profiles
├── .dagger/               # Dagger pipeline source used by CI
├── .github/workflows/     # GitHub Actions workflow definitions
├── reports/               # Example generated report output
├── scripts/               # Local helper scripts for CI steps
└── GH_CODESPACES.md       # Codespaces notes
```

## How It Works

1. Snowflake provides the source data used by the dbt project.
2. `dbt_demo` builds standard staging models plus the yearly-partitioned `stg_french_companies_by_year` model and the `french_tech_companies_summary` model.
3. `dagster-demo` loads dbt assets into Dagster, including the partitioned yearly asset and the summary asset.
4. The `create_french_tech_report` asset depends on `stg_french_data_companies` and `french_tech_companies_summary` and writes an HTML report.
5. GitHub Actions runs the Dagger pipeline to lint, test, validate Dagster definitions, compile dbt, and run security checks.

## Getting Started

### GitHub Codespaces

Open the repository in [GitHub Codespaces](https://codespaces.new/tony-engineering/dagster-snowflake-dbt-demo).

See [GH_CODESPACES.md](./GH_CODESPACES.md) for the repo-specific setup notes.

### Local Development

Prerequisites:

- Python 3.9 to 3.13
- dbt profile configuration in [`dbt_demo/profiles.yml`](./dbt_demo/profiles.yml)
- Snowflake credentials via environment variables for the `prod` target

Typical workflow:

```bash
cd dagster-demo
pip install -e .

cd ../dbt_demo
dbt parse --profiles-dir .

cd ../dagster-demo
dagster dev
```

## CI

The workflow in [`.github/workflows/dagger-ci.yml`](./.github/workflows/dagger-ci.yml) calls the Dagger module in [`.dagger/src/dagster_demo/main.py`](./.dagger/src/dagster_demo/main.py) to run:

- linting (`ruff`, `black`, `isort`)
- Dagster tests
- Dagster definition validation
- dbt parse/compile validation
- security scanning (`safety`, `bandit`)
