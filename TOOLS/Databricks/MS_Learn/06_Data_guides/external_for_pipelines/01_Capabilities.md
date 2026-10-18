---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/external_for_pipelines/01_Capabilities"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/external-access/external-for-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable external data access to streaming tables and materialized views - Capabilities

[← overview](<_index.md>) · [Requirements →](<02_Requirements.md>) · section 1/5 of [Enable external data access to streaming tables and materialized views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to configure pipeline-managed and standalone materialized views and streaming tables for access from external systems.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/external-access/external-for-pipelines](https://learn.microsoft.com/en-us/azure/databricks/external-access/external-for-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Using external data access exposes the same data available in Azure Databricks for pipeline-managed and standalone materialized views and streaming tables, without creating a duplicate of the data. This gives the following characteristics for performance and functionality:

- **No data copy required:** External access is enabled without duplicating the full dataset.
- **External access via APIs:** Read materialized views and streaming tables using Delta Lake or Iceberg APIs.
- **Read-after-write consistency:** External readers can access up-to-date data after an update to the dataset, ensuring no staleness. Updates are available immediately upon refresh.
- **Single table object:** Datasets appear externally as *managed tables* with the same name as the source dataset within Unity Catalog APIs.
- **Low cost:** Because the full dataset is not copied, the overhead for providing external access is low.
