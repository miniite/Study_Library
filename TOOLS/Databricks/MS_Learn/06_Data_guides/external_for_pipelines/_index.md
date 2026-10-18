---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/external_for_pipelines"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/external-access/external-for-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable external data access to streaming tables and materialized views

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/external-access/external-for-pipelines)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure pipeline-managed and standalone materialized views and streaming tables for access from external systems.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/external-access/external-for-pipelines](https://learn.microsoft.com/en-us/azure/databricks/external-access/external-for-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you have [enabled external data access to Unity Catalog](<../admin.md>), you can add external data access to pipeline-managed and standalone materialized views and streaming tables. This enables external Delta and Iceberg clients to access your datasets through the Unity Catalog and Iceberg catalog REST APIs, without requiring a full data copy.

External data access works for datasets managed by Lakeflow pipelines and for standalone materialized views and streaming tables.

## Sections (read in order)

1. [Capabilities](<01_Capabilities.md>)
2. [Requirements](<02_Requirements.md>)
3. [How to enable access for a dataset](<03_How_to_enable_access_for_a_dataset.md>)
4. [Reading data from external clients](<04_Reading_data_from_external_clients.md>)
5. [Limitations](<05_Limitations.md>)
