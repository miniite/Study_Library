---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/gdpr/02_Regularly_maintain_tables_to_remov"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/gdpr"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Prepare your data for GDPR compliance - Regularly maintain tables to remove data from historical files

[← Blueprint for implementing the “right to be forgotten”](<01_Blueprint_for_implementing_the_rig.md>) · [Delete PII data from the bronze layer →](<03_Delete_PII_data_from_the_bronze_la.md>) · section 2/5 of [Prepare your data for GDPR compliance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Handle GDPR and CCPA right-to-be-forgotten requests: delete PII from Delta Lake tables, materialized views, and streaming tables, then propagate deletes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/gdpr](https://learn.microsoft.com/en-us/azure/databricks/ldp/gdpr); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, Delta Lake retains table history, including deleted records, for 30 days, and makes it available for time travel and rollbacks. But even if previous versions of the data are removed, the data is still retained in cloud storage. Therefore, you should regularly maintain datasets to remove previous versions of data. The recommended way is [Predictive optimization for Unity Catalog managed tables](<../../21_Tables/predictive_optimization/_index.md>), which intelligently maintains both streaming tables and materialized views.

- For tables managed by predictive optimization, Lakeflow pipelines intelligently maintain both streaming tables and materialized views, based on usage patterns.
- For tables without predictive optimization enabled, Lakeflow pipelines automatically perform maintenance tasks within 24 hours of streaming tables and materialized views being updated.

If you are not using predictive optimization or Lakeflow pipelines, you should run a `VACUUM` command on Delta tables to permanently remove previous versions of data. By default, this reduces the time travel capabilities to 7 days, which is a [configurable setting](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-vacuum), and removes historical versions of the data in question from the cloud storage too.
