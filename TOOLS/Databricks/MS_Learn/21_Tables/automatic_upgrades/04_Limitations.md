---
id: "TOOLS/Databricks/MS_Learn/21_Tables/automatic_upgrades/04_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/automatic-upgrades"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic upgrades - Limitations

[← Observe enabled features](<03_Observe_enabled_features.md>) · [Frequently asked questions →](<05_Frequently_asked_questions.md>) · section 4/5 of [Automatic upgrades](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Automatic upgrades enable recommended features on Unity Catalog managed Delta Lake and Apache Iceberg tables without code changes or manual `ALTER TABLE` statements, after verifying workload compatibility over an observation window.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/automatic-upgrades](https://learn.microsoft.com/en-us/azure/databricks/tables/automatic-upgrades); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Tables shared by OpenSharing, both Databricks-to-Open and Databricks-to-Databricks, are excluded from automatic upgrades. See [What is OpenSharing?](<../../10_Data_sharing/opensharing/_index.md>).
- Automatic upgrades don't have a batch rollback mechanism to turn off a feature across all tables in an account. See [Manage automatic upgrades recommended features](#manage-features).
- Materialized views and streaming tables are not supported.
- Workloads that bypass Unity Catalog and access tables directly by path are not tracked by automatic upgrades. If your workloads use path-based access, contact your account team to discuss compatibility.
- External tables are excluded from automatic upgrades. External tables are typically accessed by file path, bypassing Unity Catalog, and Unity Catalog cannot reliably track these access patterns. See [Work with external tables](<../external.md>).
