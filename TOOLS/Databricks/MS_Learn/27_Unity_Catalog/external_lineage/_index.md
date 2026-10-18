---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/external_lineage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/external-lineage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# External lineage

**Learn page, split into 2 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/external-lineage)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to add external lineage metadata to Unity Catalog so that workloads that run outside of Azure Databricks are captured in Unity Catalog data lineage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/external-lineage](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/external-lineage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unity Catalog automatically captures runtime data lineage across queries that are run on Azure Databricks. However, you might have workloads that run outside of Azure Databricks (for example, first-mile ETL or last-mile BI). Unity Catalog lets you add external lineage metadata to augment the Azure Databricks data lineage it captures automatically, giving you an end-to-end lineage view in Unity Catalog. This is useful when you want to capture where data came from (for example, Salesforce or MySQL) before it was ingested into Unity Catalog or where data is consumed outside of Unity Catalog (for example, Tableau or Power BI).

You can add external lineage in two ways:

- Manually, using the Catalog Explorer UI, the External Metadata and External Lineage APIs, or the [Databricks SDK for Python](<../../23_Developers/sdk_python/_index.md>).
- Automatically, using [Lakeflow Connect](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/) managed ingestion pipelines, which record source lineage from your source tables to the destination tables in Unity Catalog. See [Track source data lineage for managed ingestion pipelines](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/source-lineage).

The following lineage graph shows two external tables in MySQL and PostgreSQL that were ingested into Azure Databricks as a Unity Catalog managed table, with columns transformed into a `release_date` column, and then consumed by an external report.



For general information about data lineage in Azure Databricks, see [Lineage in Unity Catalog](<../data_lineage/_index.md>).

## Sections (read in order)

1. [Requirements + Add external lineage metadata](<01_Requirements_Add_external_lineage.md>)
2. [Model external lineage relationships](<02_Model_external_lineage_relationshi.md>)
