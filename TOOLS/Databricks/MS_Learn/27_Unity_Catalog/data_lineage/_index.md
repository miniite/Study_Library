---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/data_lineage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-lineage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lineage in Unity Catalog

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-lineage)

<!-- explainer:start -->
> **From Microsoft Learn** - Use Unity Catalog data lineage to perform impact analysis, investigate root causes, and track sensitive data flow across Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-lineage](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-lineage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Data lineage shows where data in Azure Databricks came from and where it goes: which queries and files populate a table, which jobs and notebooks transform it, and which dashboards consume the results.

Unity Catalog captures lineage automatically for queries run on Azure Databricks, down to the column level, and aggregates it across all workspaces attached to the metastore. Lineage in Unity Catalog lets you:

- **Perform impact analysis**: Before changing or deleting a table or column, identify the downstream tables, jobs, and dashboards that depend on it.
- **Investigate root causes**: When a downstream report shows unexpected results, trace upstream sources to find where the data diverged.
- **Track sensitive data flow**: For compliance audits, see where regulated data originates, how it is transformed, and which downstream assets consume it.
- **Understand cross-team dependencies**: Discover which teams own the upstream sources you rely on, or which teams consume your tables.

Unity Catalog also captures lineage for the model services and external model providers (model provider services) you govern through Unity Gateway. For each service, Unity Catalog tracks the models it serves and the inference table it logs to, so these AI dependencies appear as nodes in the same lineage graph as your tables. See [Track model service and provider lineage](<../../12_Unity_Gateway/ai_gateway_service_lineage.md>).

External lineage extends the lineage graph beyond Azure Databricks. Register upstream sources like Salesforce or MySQL and downstream tools like Tableau or Power BI as external assets in Unity Catalog, and they appear alongside your Unity Catalog tables in a single graph. See [External lineage](<../external_lineage/_index.md>).

Unity Catalog also tracks lineage for user-defined functions (UDFs). See [View UDF lineage](#view-udf-lineage).

The following image is a sample lineage graph. Nodes can represent tables and views, ML model versions, external assets, and file paths.

![Lineage overview.](<../../_media/uc_lineage_overview_567f61_45f6bb.png>)

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [View lineage in Catalog Explorer](<02_View_lineage_in_Catalog_Explorer.md>)
3. [Get lineage using Genie Code](<03_Get_lineage_using_Genie_Code.md>)
4. [Permissions](<04_Permissions.md>)
5. [Limitations](<05_Limitations.md>)
