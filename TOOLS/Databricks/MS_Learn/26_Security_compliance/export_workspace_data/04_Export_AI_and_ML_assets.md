---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/export_workspace_data/04_Export_AI_and_ML_assets"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/privacy/export-workspace-data"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Export workspace data - Export AI and ML assets

[← Export data](<03_Export_data.md>) · [Validate exported data →](<05_Validate_exported_data.md>) · section 4/6 of [Export workspace data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to export workspace configuration, data, and AI assets from Databricks for compliance, backup, and migration needs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/privacy/export-workspace-data](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/export-workspace-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Some AI and ML assets require different tools and approaches for export. Unity Catalog models are exported as part of the Terraform exporter.

### MLflow objects

MLflow is not covered by the Terraform exporter due to gaps in the API and difficulty with serialization. To export MLflow experiments, runs, models, and artifacts, use the [mlflow-export-import](https://github.com/mlflow/mlflow-export-import) tool. This open-source tool provides semi-complete coverage of MLflow migration.

![MLflow export import tool.](<../../_media/mlflow_export_cf01ae_8250ef.png>)

For export-only scenarios, you can store all MLflow assets within a customer-owned bucket without needing to perform the import step. For more information about MLflow management, see [Manage model lifecycle in Unity Catalog](<../../15_Machine_learning/manage_model_lifecycle/_index.md>).

### Feature Store and AI Search

**AI Search indexes**: AI Search indexes are not in scope of EU data export procedures. If you would still like to export them, they must be written to a standard table and then exported using `DEEP CLONE`.

**Feature Store tables**: The Feature Store should be treated similarly to AI Search indexes. Using SQL, select relevant data and write it to a standard table, then export using `DEEP CLONE`.
