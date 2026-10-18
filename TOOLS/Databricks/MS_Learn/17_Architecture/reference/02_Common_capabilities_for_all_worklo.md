---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/reference/02_Common_capabilities_for_all_worklo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks reference architectures (download) - Common capabilities for all workloads

[← Organization of the reference architectures](<01_Organization_of_the_reference_arch.md>) · [High-level use cases for the Data + AI Platform on Azure →](<03_High_level_use_cases_for_the_Data.md>) · section 2/3 of [Databricks reference architectures (download)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Downloadable Databricks reference architectures (11x17 PDFs) showing data sources, ingestion, transformation, processing, serving, analytics, and storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/reference](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In addition, the Databricks platform comes with management capabilities that support all workloads:

- **Data and AI governance**

  The central data and AI governance system in the Databricks Data + AI Platform is [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>). Unity Catalog provides a single place to manage data access policies that apply across all workspaces and supports all assets created or used in Databricks, such as tables, volumes, features ([feature store](<../../15_Machine_learning/feature_store/_index.md>)), and models ([model registry](<../../15_Machine_learning/manage_model_lifecycle/_index.md>)). Unity Catalog can also be used to [capture runtime data lineage](<../../27_Unity_Catalog/data_lineage/_index.md>) across queries run on Databricks.

  [Databricks Data Quality Monitoring](<../../27_Unity_Catalog/data_quality_monitoring.md>) allows you to monitor the data quality of all tables in your account. It [detects anomalies](<../../27_Unity_Catalog/anomaly_detection/_index.md>) across all your tables and provides a [full data profile](<../../27_Unity_Catalog/data_profiling/_index.md>) for each table.

  For observability, [system tables](<../../25_Administration/system_tables/_index.md>) is a Databricks-hosted analytical store of your account's operational data. System tables can be used for historical observability across your account.
- **Data intelligence engine**

  The Databricks Data + AI Platform allows your entire organization to use data and AI, combining AI with the unification benefits of Databricks to understand the unique semantics of your data. See [Databricks AI assistive features](<../../11_Genie/databricks_ai.md>).

  [Genie Code](<../../11_Genie/genie_code.md>) is available in Databricks notebooks, SQL editor, file editor, and elsewhere as a context-aware AI assistant for users.
- **Automation & Orchestration**

  [Lakeflow Jobs](<../../07_Data_Engineering/jobs.md>) orchestrate data processing, machine learning, and analytics pipelines on the Databricks Data + AI Platform. [Lakeflow pipelines](<../../07_Data_Engineering/ldp.md>) allow you to build reliable and maintainable ETL pipelines with declarative syntax. The platform also supports [CI/CD](<../../23_Developers/ci_cd_c51792/_index.md>) and [MLOps](<../../23_Developers/mlops_stacks/_index.md>)
