---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/migrate_to_uc"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/migrate-to-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate existing traces to Unity Catalog

**Learn page, split into 2 sections** · `upgrade-and-migration-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/migrate-to-uc)

<!-- explainer:start -->
> **From Microsoft Learn** - Migrate MLflow traces to Unity Catalog from experiment storage, or from the legacy schema-linked UC format to the current table-prefix format.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/migrate-to-uc](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/migrate-to-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unity Catalog is the recommended storage location for MLflow traces. This page covers two migration paths:

- **Experiment storage → Unity Catalog**: if your traces are stored in an MLflow experiment (the legacy default), migrate them to Unity Catalog for governed access, SQL queryability, and no storage cap.
- **Legacy Unity Catalog format → current Unity Catalog format**: if you configured Unity Catalog trace storage using the older schema-linked format (`catalog.schema`), migrate to the current table-prefix format (`catalog.schema.table_prefix`) for faster time-range queries, richer attribute types, a dedicated annotations table, and support for multiple trace destinations per schema.

If you are starting fresh with no existing traces to migrate, see [Store traces in Unity Catalog](<../trace_unity_catalog/_index.md>) to configure a new experiment directly.

## Sections (read in order)

1. [Migrate from experiment storage to Unity Catalog](<01_Migrate_from_experiment_storage_to.md>)
2. [Migrate from the legacy Unity Catalog format](<02_Migrate_from_the_legacy_Unity_Cata.md>)
