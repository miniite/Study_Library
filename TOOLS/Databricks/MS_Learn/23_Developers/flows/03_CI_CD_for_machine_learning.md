---
id: "TOOLS/Databricks/MS_Learn/23_Developers/flows/03_CI_CD_for_machine_learning"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/flows"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CI/CD workflows on Databricks - CI/CD for machine learning

[← Declarative Automation Bundles for CI/CD](<02_Declarative_Automation_Bundles_for.md>) · [CI/CD for SQL developers →](<04_CI_CD_for_SQL_developers.md>) · section 3/5 of [CI/CD workflows on Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn about CI/CD workflows and CI/CD best practices on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/flows](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/flows); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Machine learning projects introduce unique CI/CD challenges compared to traditional software development. When implementing CI/CD for ML projects, you will likely need to consider the following:

- Multi-team coordination: Data scientists, engineers, and MLOps teams often use different tools and workflows. Databricks unifies these processes with MLflow for experiment tracking, OpenSharing for data governance, and Declarative Automation Bundles for infrastructure-as-code.
- Data and model versioning: ML pipelines require tracking not just code but also training data schemas, feature distributions, and model artifacts. Delta Lake provides ACID transactions and time travel for data versioning, while MLflow Model Registry handles model lineage.
- Reproducibility across environments: ML models depend on specific data, code, and infrastructure combinations. Declarative Automation Bundles ensure atomic deployment of these components across development, staging, and production environments with YAML definitions.
- Continuous retraining and monitoring: Models degrade due to data drift. Lakeflow Jobs enable automated retraining pipelines, while MLflow integrates with Prometheus and Databricks Data Quality Monitoring for performance tracking.

### MLOps Stacks for ML CI/CD

Databricks addresses ML CI/CD complexity through [MLOps Stacks](<../mlops_stacks/_index.md>), a production-grade framework that combines Declarative Automation Bundles, preconfigured CI/CD workflows, and modular ML project templates. These stacks enforce best practices while allowing flexibility for multi-team collaboration across data engineering, data science, and MLOps roles.

| Team | Responsibilities | Example bundle components | Example artifacts |
| --- | --- | --- | --- |
| Data engineers | Build ETL pipelines, enforce data quality | Lakeflow pipelines YAML, cluster policies | `etl_pipeline.yml`, `feature_store_job.yml` |
| Data scientists | Develop model training logic, validate metrics | MLflow Projects, notebook-based workflows | `train_model.yml`, `batch_inference_job.yml` |
| MLOps engineers | Orchestrate deployments, monitor pipelines | Environment variables, monitoring dashboards | `databricks.yml`, `lakehouse_monitoring.yml` |

ML CI/CD collaboration might look like:

- Data engineers commit ETL pipeline changes to a bundle, triggering automated schema validation and a staging deployment.
- Data scientists submit ML code, which runs unit tests and deploys to a staging workspace for integration testing.
- MLOps engineers review validation metrics and promote vetted models to production using the MLflow Registry.

For implementation details, see:

- [MLOps Stacks bundle](<../mlops_stacks/_index.md>): Step-by-step guidance for bundle initialization and deployment.
- [MLOps Stacks GitHub repository](https://github.com/databricks/mlops-stacks): Preconfigured templates for training, inference, and CI/CD.

By aligning teams with standardized bundles and MLOps Stacks, organizations can streamline collaboration while maintaining auditability across the ML lifecycle.
