---
id: "TOOLS/Databricks/MS_Learn/25_Administration/mlflow"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/mlflow"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MLflow system tables reference

**Learn page, split into 4 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/mlflow)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn to use the MLflow system tables to query experiment run metadata in your Azure Databricks account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/mlflow](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/mlflow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

The MLflow system tables are in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

The `mlflow` system tables capture experiment metadata managed within the [MLflow tracking service](<../../15_Machine_learning/tracking/_index.md>). These tables allow privileged users to take advantage of Databricks lakehouse tooling on their MLflow data across all workspaces within the region. You can use the tables to build custom AI/BI dashboards, set up SQL alerts, or perform large-scale analytical queries.

Through the `mlflow` system tables, users can answer questions like:

- Which experiments have the lowest reliability?
- What is the average GPU utilization across different experiments?

Note

The `mlflow` system tables began recording MLflow data from all regions on September 2, 2025. Data from before that date may not be available.

## Sections (read in order)

1. [Available tables](<01_Available_tables.md>)
2. [Table schemas](<02_Table_schemas.md>)
3. [Sharing access with users](<03_Sharing_access_with_users.md>)
4. [Example use cases of MLflow metadata](<04_Example_use_cases_of_MLflow_metada.md>)
