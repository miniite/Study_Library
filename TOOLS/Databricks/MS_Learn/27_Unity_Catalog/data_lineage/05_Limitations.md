---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/data_lineage/05_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-lineage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lineage in Unity Catalog - Limitations

[← Permissions](<04_Permissions.md>) · [overview ↑](<_index.md>) · section 5/5 of [Lineage in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Use Unity Catalog data lineage to perform impact analysis, investigate root causes, and track sensitive data flow across Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-lineage](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-lineage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Data lineage has the following limitations. These limitations also apply to lineage system tables:

- Lineage data captured before September 1, 2024 is not available.
- Jobs that use the Jobs API `runs submit` request or the `spark submit` task type are unavailable in lineage views. Table and column level lineage is still captured for these workflows, but the link to the job run is not captured.
- Lineage is not preserved for renamed catalogs, schemas, tables, views, or columns.
- If you use Spark SQL dataset checkpointing, lineage is not captured.
- Unity Catalog captures lineage from Lakeflow pipelines in most cases, but coverage is incomplete for pipelines that use [PRIVATE tables](<../../07_Data_Engineering/sql_dev/_index.md>).
- Resilient Distributed Datasets (RDDs) are not captured in lineage.
- Global temp views are not captured in lineage.
- [Transactions](<../../21_Tables/transactions/_index.md>) emit lineage as each read and write occurs. Lineage events persist even if the transaction is rolled back.
- Tables under `system.information_schema` are not captured in lineage.
- Unity Catalog captures lineage to the column level as much as possible. However, there are some cases where column-level lineage cannot be captured. These include:
  - Column lineage cannot be captured if the source or the target is referenced as path (Example: `select * from delta."s3://<bucket>/<path>"`). Column lineage is supported only when both the source and target are referenced by table name (Example: `select * from <catalog>.<schema>.<table>`).
  - Use of user-defined functions (UDFs) can obscure the mapping between source and target columns. Unity Catalog captures table-level lineage for UDFs, but not column-level UDF lineage. See [View UDF lineage](#view-udf-lineage).

## Additional resources

- **Demo**: [Unity Catalog - Data Lineage](https://app.getreprise.com/launch/MnqjQDX/)
- **ML model lineage**: To track lineage for a machine learning model, see [Track the data lineage of a model in Unity Catalog](<../../15_Machine_learning/manage_model_lifecycle/_index.md>).
- **Table insights**: The **Insights** tab in Catalog Explorer shows usage trends for a table: query patterns, top users, and dashboards that read it. See [View table insights and popularity](<../../06_Data_guides/table_insights.md>).
