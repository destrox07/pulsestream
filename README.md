# PulseStream

### Real-Time Data Intelligence Platform

PulseStream is an end-to-end data engineering and AI platform
designed to ingest, stream, store, transform, and analyse
real-time weather observations from multiple European cities.

## Project Objectives

- Build automated data ingestion pipelines.
- Process real-time events using Apache Kafka.
- Store historical observations in PostgreSQL.
- Implement data transformations using dbt.
- Orchestrate workflows using Apache Airflow.
- Detect weather anomalies using machine learning.
- Expose analytical services through FastAPI.
- Build interactive analytics dashboards.
- Deploy the platform using Docker and cloud infrastructure.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python, SQL |
| Streaming | Apache Kafka |
| Database | PostgreSQL |
| Orchestration | Apache Airflow |
| Transformation | dbt |
| API | FastAPI |
| Machine Learning | Scikit-learn |
| Infrastructure | Docker |
| Object Storage | MinIO / AWS S3 |
| Visualization | Streamlit, Power BI |
| CI/CD | GitHub Actions |

## Data Source

Weather observations will be collected from the
[Open-Meteo API](https://open-meteo.com/).

Initial monitoring locations:

- Trieste, Italy
- Milan, Italy
- Rome, Italy
- Paris, France
- Berlin, Germany

## Architecture

The platform will follow a modular architecture:

API Ingestion -> Kafka -> Storage -> dbt -> Analytics

Airflow will orchestrate scheduled workflows,
while machine learning services will identify
unusual weather conditions.

## Repository Structure

```text
pulsestream/
├── data/
├── src/
│   └── pulsestream/
├── dags/
├── dbt/
├── dashboards/
├── tests/
├── docs/
├── infra/
├── notebooks/
└── .github/
    └── workflows/
```

## Development Status

Currently in Phase 1: Project foundation and environment setup.

## Author

Raed Hammouda

GitHub: https://github.com/destrox07

## License

MIT
