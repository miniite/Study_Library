---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/anomaly_detection/01_What_is_anomaly_detection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Anomaly detection - What is anomaly detection?

[← overview](<_index.md>) · [How does anomaly detection work? →](<02_How_does_anomaly_detection_work.md>) · section 1/10 of [Anomaly detection](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/10)** - Learn how to automatically monitor freshness and completeness of your tables based on historical data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Anomaly detection enables you to monitor data quality across all tables in a schema. By analyzing historical patterns, Azure Databricks automatically evaluates the completeness and freshness of each table. Results are available in Catalog Explorer.

## Requirements

- Unity Catalog enabled workspace.
- [Serverless compute](<../../18_Compute/serverless.md>) must be available in your workspace (enabled by default in workspaces with Unity Catalog).
- To enable anomaly detection on a schema, you must have the `MANAGE` privilege on the schema or the parent catalog.
- To view a table's [health indicator](#health-indicators), you need the `SELECT` privilege on the table or the `BROWSE` privilege on the parent catalog.
- To view [table quality details](#table-quality), such as the **Quality** tab on the table page, you need the `SELECT` privilege on the table.
