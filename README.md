# Job Market Analytics & Automation Pipeline

**An End-to-End Automated Data Engineering Pipeline Using Apache Airflow, KNIME, n8n, and Docker**

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-2.x-017CEE)
![KNIME](https://img.shields.io/badge/KNIME-5.8.3-orange)
![n8n](https://img.shields.io/badge/n8n-Automation-EA4B71)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1)

## Overview

The **Job Market Analytics & Automation Pipeline** is an end-to-end automated data engineering project developed to collect, process, analyse, and monitor job market information from multiple public APIs.

The system extracts remote job listings from four different sources, standardises and merges the collected data, performs data cleaning and transformation through a KNIME workflow, and orchestrates the complete pipeline using Apache Airflow.

After successful execution, an n8n workflow automatically generates pipeline notifications containing important analytical metrics.

The entire architecture is containerised using Docker Compose, allowing the complete system to run through a single deployment command.

## Project Objectives

- Collect job listings from four public job APIs.
- Standardise data into a unified schema.
- Merge multiple datasets into a consolidated CSV file.
- Clean and transform job data using KNIME.
- Extract salary information and normalise values into USD.
- Identify required experience levels and technical skills.
- Analyse job categories, salary distributions, and remote opportunities.
- Automate pipeline execution using Apache Airflow.
- Generate automated notifications using n8n.
- Validate output data through automated quality checks.
- Deploy the complete system using Docker Compose.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.11 | Data extraction, processing, and analytics |
| Apache Airflow 2.x | Pipeline orchestration and scheduling |
| KNIME 5.8.3 | Data cleaning and transformation |
| Flask 3.x | KNIME API integration and execution service |
| n8n | Workflow automation and notifications |
| Docker Compose | Containerisation and deployment |
| PostgreSQL 16 | Database management |
| Redis 7.2 | Airflow task queue and message broker |
| Pandas | Data manipulation and analysis |
| Requests | API communication |
| Regular Expressions | Salary and experience extraction |
| Visual Studio Code | Development and project management |

## Data Sources

The pipeline integrates four public job listing APIs:

| Source | Raw Job Records | Description |
|---|---:|---|
| Himalayas | 54 | Remote technology job listings |
| RemoteJobs.org | 30 | Remote employment opportunities |
| Arbeitnow | 4 | Technology and European job listings |
| RemoteOK | 4 | Remote-first job opportunities |
| **Total** | **92** | **Combined raw records** |

Each source has a dedicated Python extraction script that retrieves job information and stores it in an independent CSV file.

### Data Extraction Process

1. Send HTTP requests to the selected public APIs.
2. Retrieve job listings in JSON format.
3. Standardise the extracted fields.
4. Save individual source datasets in CSV format.
5. Merge all source files into one consolidated dataset.
6. Remove duplicate records using job URLs as the primary key.

If an API is unavailable, the pipeline supports sample-data fallback through environment configuration.

## Pipeline Architecture

The project follows an automated extraction, transformation, orchestration, and notification architecture.

```mermaid
flowchart TD
    A[Public Job APIs] --> B1[Himalayas]
    A --> B2[RemoteJobs.org]
    A --> B3[Arbeitnow]
    A --> B4[RemoteOK]

    B1 --> C[Python Extraction Scripts]
    B2 --> C
    B3 --> C
    B4 --> C

    C --> D[Raw CSV Files]
    D --> E[Merge and Deduplication]
    E --> F[KNIME / Python Transformation]
    F --> G[Data Quality Validation]
    G --> H[Analytics and Metrics]

    H --> I[Apache Airflow]
    I --> J[n8n Automation]
    J --> K[Pipeline Notifications]
```

## KNIME Data Cleaning & Transformation

KNIME is used as the primary data transformation platform.

The project includes a 14-node KNIME workflow designed to clean, filter, enrich, and prepare the collected job listings for analysis.

### Key Processing Operations

- Remove HTML tags and unnecessary whitespace.
- Standardise text fields.
- Filter relevant AI, ML, Data Science, Analytics, SQL, and ETL positions.
- Remove duplicate job listings.
- Extract salary ranges from unstructured descriptions.
- Convert salary values into USD.
- Identify minimum and maximum experience requirements.
- Classify experience into standardised brackets.
- Extract technical skills.
- Generate cleaned datasets and analytical summaries.

### Python Equivalent

For containerised environments where KNIME Desktop is unavailable, a Flask microservice executes the equivalent Python transformation implementation using Pandas.

This provides a headless execution alternative while preserving the intended transformation logic.

## Apache Airflow Orchestration

Apache Airflow manages the execution order and dependencies of the complete pipeline.

**DAG ID:** `job_market_analytics_pipeline`

**Schedule:** Daily (`@daily`)

### Main Airflow Tasks

1. Extract job listings from Himalayas.
2. Extract job listings from RemoteJobs.org.
3. Extract job listings from Arbeitnow.
4. Extract job listings from RemoteOK.
5. Merge and deduplicate source datasets.
6. Execute the KNIME transformation service.
7. Validate cleaned output files.
8. Calculate analytical metrics.
9. Trigger the n8n notification workflow.
10. Archive generated outputs.

The four extraction tasks execute in parallel before the remaining dependent processing stages.

Airflow also manages retries, task execution, scheduling, monitoring, and pipeline history.

## n8n Workflow Automation

n8n provides the notification and automation layer of the project.

After the Airflow pipeline completes, a webhook receives the execution status and analytical metrics.

### Workflow Operations

- Receive pipeline status through a webhook.
- Retrieve updated metrics from the Flask API.
- Map important analytical values.
- Generate a structured notification message.
- Check whether the pipeline completed successfully or failed.
- Return an appropriate response.
- Support optional email notifications.

### Example Notification

```text
JOB MARKET ANALYTICS PIPELINE

Pipeline Status: SUCCESS

Total Clean Jobs: 83
Average Salary: $128,845
Remote Jobs: 81
Hybrid Jobs: 2

Top Skill: SQL
Top Source: Himalayas

Data Quality: 10/10 PASSED
```

## Docker Architecture

The complete application is deployed through Docker Compose using 10 services.

| Service | Purpose |
|---|---|
| PostgreSQL | Airflow metadata storage |
| Redis | Celery message broker |
| n8n Database | n8n workflow persistence |
| n8n | Workflow automation |
| n8n Import | Workflow initialisation |
| KNIME API | Flask transformation service |
| Airflow Init | Database initialisation |
| Airflow Webserver | Workflow monitoring interface |
| Airflow Scheduler | DAG scheduling |
| Airflow Worker | Task execution |

### Main Docker Features

- Multi-container application architecture.
- Internal Docker networking.
- Persistent database volumes.
- Shared data directories.
- Environment-based configuration.
- Health-check-based service startup.
- Reproducible deployment.

## Analytical Results

The reported pipeline execution produced the following results:

| Metric | Result |
|---|---:|
| Total Raw Jobs Collected | 92 |
| Duplicates Removed | 1 |
| Clean AI/ML/Data Jobs | 83 |
| Data Quality Checks Passed | 10/10 |
| Average Advertised Salary | $128,845 |
| Highest Source by Relevant Jobs | Himalayas (47) |
| Top Technical Skill | SQL (33 postings) |
| Remote Jobs | 81 |
| Hybrid Jobs | 2 |

### Top Technical Skills

| Skill | Job Postings |
|---|---:|
| SQL | 33 |
| Python | 23 |
| Tableau | 16 |
| Snowflake | 15 |
| Power BI | 15 |
| ETL | 13 |
| R | 13 |
| Looker | 11 |
| AWS | 10 |
| Excel | 10 |

### Remote Work Distribution

- Remote: 81 jobs (97.6%)
- Hybrid: 2 jobs (2.4%)

These figures represent the collected dataset and should not be interpreted as a complete representation of the global job market.

## Data Quality Validation

The pipeline includes 10 automated data quality checks.

| Validation | Expected Result |
|---|---|
| Output file exists | Passed |
| Output is not empty | Passed |
| Mandatory schema columns | Passed |
| Missing job titles | Zero |
| Missing company names | Zero |
| Valid remote status values | Passed |
| Duplicate records after cleaning | Zero |
| Zero salary treatment | Passed |
| Valid experience brackets | Passed |
| Valid job URLs | Passed |

**Reported validation result: 10 out of 10 checks passed.**

Validation reports are generated in CSV and JSON formats for traceability.

## Output Files

The pipeline generates the following major outputs:

| File | Description |
|---|---|
| `merged_raw_jobs.csv` | Combined raw job dataset |
| `clean_ai_ml_data_jobs.csv` | Final cleaned dataset |
| `metrics_summary.csv` | Analytical metrics |
| `metrics_summary.json` | Metrics in JSON format |
| `data_quality_checks.csv` | Validation results |
| `data_quality_checks.json` | Validation results in JSON |
| `n8n_payload.json` | Notification payload |
| `sample_accepted_jobs.csv` | Accepted job records |
| `sample_removed_jobs.csv` | Filtered-out job records |

## Project Structure

```text
job-market-analytics-pipeline/
│
├── dags/
│   └── job_market_analytics_pipeline.py
│
├── knime_api/
│   └── app.py
│
├── knime_workflow/
│   ├── job_market_cleaning_workflow.knwf
│   ├── KNIME_NODE_PLAN.csv
│   ├── production_equivalent_clean_transform.py
│   └── README_KNIME_WORKFLOW.md
│
├── data/
│   ├── raw/
│   ├── merged/
│   ├── processed/
│   └── archive/
│
├── scripts/
│   ├── extract_himalayas.py
│   ├── extract_remotejobs.py
│   ├── extract_arbeitnow.py
│   └── extract_remoteok.py
│
├── docker-compose.yml
├── Dockerfile.airflow
├── Dockerfile.knime-api
├── requirements-airflow.txt
├── requirements-project.txt
├── .env.example
├── n8n.json
└── README.md
```

## Installation & Setup

### Prerequisites

Install the following tools:

- Docker Desktop
- Docker Compose
- Visual Studio Code
- Git

### Step 1: Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

Navigate to the project directory:

```bash
cd job-market-analytics-pipeline
```

### Step 2: Configure Environment Variables

Copy the example environment file:

**Windows PowerShell:**

```powershell
Copy-Item .env.example .env
```

**Linux / macOS:**

```bash
cp .env.example .env
```

Update the required configuration and credentials in `.env`.

### Step 3: Build and Start Containers

```bash
docker compose up --build -d
```

### Step 4: Access the Applications

| Application | Local URL |
|---|---|
| Apache Airflow | http://localhost:8080 |
| n8n | http://localhost:5678 |
| KNIME Flask API | http://localhost:8005 |

Configure application credentials according to your local environment.

### Step 5: Execute the Pipeline

1. Open the Airflow web interface.
2. Locate `job_market_analytics_pipeline`.
3. Enable the DAG if necessary.
4. Trigger a manual execution.
5. Monitor task execution and logs.
6. Check generated datasets and analytical reports.
7. Verify the n8n notification workflow.

### Step 6: Stop the Containers

```bash
docker compose down
```

To remove containers and persistent volumes as well, use `docker compose down -v` only when you intentionally want to delete stored database data.

## Environment Configuration

The `.env.example` file provides the configuration template.

Important variables include:

- `KNIME_API_URL`
- `KNIME_API_KEY`
- `KNIME_USE_PYTHON_FALLBACK`
- `KNIME_TIMEOUT_SECONDS`
- `N8N_WEBHOOK_URL`
- `N8N_WEBHOOK_API_KEY`
- `N8N_ENCRYPTION_KEY`
- `USE_SAMPLE_DATA_IF_API_FAIL`
- `USE_LIVE_FX`
- `GENERIC_TIMEZONE`

Never commit actual credentials, API keys, passwords, or secret environment files to GitHub.

## Future Enhancements

Potential improvements include:

- Interactive job market analytics dashboard.
- Advanced salary prediction and forecasting.
- More job API integrations.
- Automated skill demand trend analysis.
- Geographic job market comparisons.
- Historical job market tracking.
- Additional notification channels such as Slack and Microsoft Teams.

## Conclusion

The Job Market Analytics & Automation Pipeline demonstrates the practical implementation of an end-to-end data engineering architecture.

By integrating multiple public APIs, Python, KNIME, Apache Airflow, n8n, Flask, PostgreSQL, and Docker, the project automates the complete process of job data collection, transformation, validation, analysis, and notification.

The modular architecture, automated quality checks, and containerised deployment make the solution reproducible, extensible, and suitable for further development.

---

## Project Information

**Assignment:** Assignment 3 — Tools & Technologies (Data Science)

**Project:** Job Market Analytics & Automation Pipeline

**Team Members:**

| Sr. No. | Name | Registration Number |
|---|---|---|
| 1 | Hafsa Zahoor | L1F23BSDS0032 |
| 2 | Muhammad Anas | L1F23BSDS0038 |


**Faculty:** Faculty of Information Technology  
**University:** University of Central Punjab

---

*Developed as part of the Tools & Technologies — Data Science academic assignment.*
