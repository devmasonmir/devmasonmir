# Mason A. Mir

**Lead Data Engineer | Data Architecture | Cloud Data Platforms | Enterprise Data Engineering | AI/ML Data Platforms**

Lead Data Engineer with **10+ years** architecting, modernizing, and operating enterprise data platforms in healthcare, financial services, retail, and SaaS. I focus on scalable pipelines, governed lakehouses, cloud migrations, and trustworthy analytics and AI/ML data products.

**10 engineers mentored** · **50+ production pipelines supported** · **30% reliability improvement** · **~25% less processing overhead**

## Projects

Selected projects showcasing data platform engineering, lakehouse modernization, streaming architectures, and machine learning data workflows.

### 1. [Enterprise Lakehouse Modernization & Governed AI-Ready Data Products](https://github.com/devmasonmir/enterprise-cloud-data-migration/tree/main/projects/enterprise-lakehouse-modernization)

**Technologies:** Azure Databricks, Delta Lake, Auto Loader, medallion architecture, PySpark, dbt, Unity Catalog, Terraform, Databricks Asset Bundles, and CI/CD.

- Bronze-to-Gold data processing with validation, deduplication, reconciliation, and customer-level dimensional aggregates.
- dbt dimensional modeling, automated regression testing, and CI workflows, with cloud architecture examples.

### 2. [Real-Time Data Streaming and Lakehouse Platform](https://github.com/devmasonmir/realtime-lakehouse-streaming-platform)

**Relevant architecture:** Apache Kafka, Kafka Streams, CDC, Spark Structured Streaming, PySpark, Databricks, Delta Lake, Airflow, and incremental processing.

- Event-driven ingestion patterns, schema validation, CDC processing, and streaming data quality checks.
- Medallion lakehouse design with observability, monitoring, and failure-handling patterns.

### 3. [AI and Machine Learning Data Platform](https://github.com/devmasonmir/ai-ml-data-platform)

**Relevant architecture:** Python, PySpark, Apache Spark, Databricks, Delta Lake, ML-ready datasets, feature engineering, RAG data preparation, Terraform, and CI/CD.

- Feature engineering, Population Stability Index (PSI) drift detection, and RAG-ready document processing.
- Python regression tests, GitHub Actions CI, and Terraform infrastructure examples.

## Additional portfolio repositories

- **[Healthcare FHIR Lakehouse and Clinical Analytics](https://github.com/devmasonmir/healthcare-fhir-lakehouse-platform):** Synthetic FHIR parsing, HL7/EHR interoperability patterns, clinical validation, privacy-aware design, and Snowflake/dbt architectures.
- **[Enterprise Cloud Data Migration and Modern ELT](https://github.com/devmasonmir/enterprise-cloud-data-migration):** Parameterized incremental extraction, source-to-target reconciliation, AWS infrastructure examples, and data warehouse modernization patterns.

## Reproduce the examples

The implementation repositories use synthetic inputs and include dependency-free
regression suites. From the root of any repository, run the shared checks with
Python 3.10 or later:

```bash
python -m compileall -q src tests
python -m unittest discover -s tests -v
```

| Repository | Regression scope |
| --- | --- |
| [Real-Time Data Streaming and Lakehouse Platform](https://github.com/devmasonmir/realtime-lakehouse-streaming-platform) | CDC operation generation, event contracts, batch quarantine behavior, deduplication, and offline JSON validation |
| [AI and Machine Learning Data Platform](https://github.com/devmasonmir/ai-ml-data-platform) | Feature aggregation, PSI drift classification, and RAG dataset preparation |
| [Healthcare FHIR Lakehouse and Clinical Analytics](https://github.com/devmasonmir/healthcare-fhir-lakehouse-platform) | FHIR parsing, clinical data contracts, coding and subject normalization, and MRN pseudonymization |
| [Enterprise Cloud Data Migration and Modern ELT](https://github.com/devmasonmir/enterprise-cloud-data-migration) | Parameterized watermark extraction, synthetic batch validation, and source-to-target reconciliation |

Each project README contains its setup and demonstration commands. Tests and
sample records are synthetic and do not contain employer or patient data.

## Core technical expertise

| Area | Technologies and practices |
| --- | --- |
| Data engineering | Python, SQL, PySpark, Apache Spark, Spark SQL, Scala, Java, ETL/ELT, CDC |
| Cloud data platforms | Snowflake, Databricks, Databricks SQL, Delta Lake, Apache Iceberg, Microsoft Fabric, Redshift, BigQuery |
| Integration and orchestration | dbt, Apache Airflow, Dagster, Azure Data Factory, Kafka, Spark Structured Streaming, REST APIs |
| Cloud and delivery | AWS, Azure, GCP, Terraform, Docker, Databricks Asset Bundles, Git/GitLab CI/CD |
| Modeling and governance | Dimensional modeling, star schemas, medallion architecture, data quality, lineage, RBAC, HIPAA/PHI, observability |
| Enterprise and AI/ML | Epic, Cerner, HL7, FHIR, SAP ERP, Salesforce CRM, MLflow, feature engineering, RAG-oriented datasets |

## Professional experience

| Organization | Position | Dates |
| --- | --- | --- |
| **CTG** | Lead Data Engineer | March 2024 – Present |
| **Lighthouse Network** | Senior Data Engineer | August 2022 – February 2024 |
| **TrueLinks** | Data Engineer | May 2019 – July 2022 |
| **Oddball** | Associate Data Engineer | June 2016 – March 2019 |

**Education:** Bachelor of Science in Computer Science

## Contact

Woodbridge, Virginia · [mason.mirtech@gmail.com](mailto:mason.mirtech@gmail.com)
