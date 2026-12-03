# Pharmaceutical Safety Data Engineering Platform

An end-to-end data engineering project that builds a pharmaceutical safety analytics platform using real-world FDA Adverse Event Reporting System (FAERS) data.

## Project Overview

This project implements a reproducible ELT pipeline using Snowflake, dbt, Apache Airflow and Docker, following the Medallion Architecture pattern.

The platform is designed to demonstrate practical data engineering concepts, including:

- Batch data ingestion
- Medallion architecture
- Data cleaning and standardization
- Dimensional modeling
- Incremental data processing
- Data quality testing
- Workflow orchestration
- Containerization
- Dependency management
- CI/CD automation

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.12 | Data ingestion and processing |
| uv | Environment and dependency management |
| Snowflake | Cloud data warehouse |
| dbt Core | Data transformation, modeling and testing |
| Apache Airflow | Workflow orchestration |
| Docker | Containerization |
| Docker Compose | Container service management |
| PostgreSQL | Airflow metadata storage |
| Streamlit | Interactive analytics dashboard |
| Apache Parquet | Local analytical data storage |
| GitHub Actions | Continuous integration |
| GitHub Pages | Project and dbt documentation |

## Data Source

The project uses publicly available historical data from the FDA Adverse Event Reporting System (FAERS).

The dataset contains real-world reports submitted by pharmaceutical manufacturers, healthcare professionals and consumers.

- [FDA Quarterly Data Extracts](https://fis.fda.gov/extensions/FPD-QDE-FAERS/FPD-QDE-FAERS.html)
- [FAERS Dataset Overview](https://open.fda.gov/data/faers/)

## Planned Architecture

- **Bronze:** Raw source data and ingestion metadata.
- **Silver:** Cleaned, standardized and validated data using dbt.
- **Gold:** Analytics-ready dimensional models and fact tables.
- **Audit:** Batch processing history and pipeline monitoring.

Apache Airflow will orchestrate ingestion, transformation, validation and export operations.

## Project Structure

| Directory | Responsibility |
|---|---|
| `src/` | Reusable Python pipeline modules |
| `snowflake/` | Warehouse configuration and SQL scripts |
| `dbt/` | Transformation models, macros and tests |
| `airflow/` | DAGs and orchestration configuration |
| `app/` | Analytics dashboard |
| `data/raw/` | Original source datasets |
| `data/batches/` | Prepared ingestion batches |
| `data/gold/` | Exported analytical datasets |
| `tests/` | Python unit tests |
| `docs/` | Technical documentation |
| `.github/workflows/` | CI/CD workflows |

## Environment Setup

Prerequisites:

- Git
- Python 3.12
- uv

Clone the repository:

```bash
git clone https://github.com/vasif-asadov1/faers-data-platform.git
cd faers-data-platform
```

Synchronize the Python environment:

```bash
uv sync --locked
```

## Project Roadmap

- [x] Project initialization
- [ ] Dataset acquisition and profiling
- [ ] Snowflake infrastructure configuration
- [ ] Bronze layer ingestion
- [ ] dbt project configuration
- [ ] Silver layer transformations
- [ ] Gold layer dimensional modeling
- [ ] dbt documentation and lineage
- [ ] Docker configuration
- [ ] Airflow orchestration
- [ ] Incremental pipeline processing
- [ ] Analytical data exports
- [ ] Streamlit dashboard
- [ ] CI/CD and final documentation

## Data Disclaimer

FAERS contains reported adverse events. The existence of a report does not establish a causal relationship between a pharmaceutical product and an adverse event.

This project is intended for data engineering and educational purposes, not clinical decision-making.

## Project Status

Under active development.