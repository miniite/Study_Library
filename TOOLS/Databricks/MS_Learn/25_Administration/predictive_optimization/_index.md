---
id: "TOOLS/Databricks/MS_Learn/25_Administration/predictive_optimization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/predictive-optimization"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Predictive optimization system table reference

**Learn page, split into 2 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/predictive-optimization)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn to read and query the predictive optimization operation history system table to gain insight into how predictive optimization operates in your workspaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/predictive-optimization](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/predictive-optimization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This system table is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Note

To have access to this table, your region must support predictive optimization. See [Azure Databricks regions](https://learn.microsoft.com/en-us/azure/databricks/resources/supported-regions).

This article outlines the predictive optimization operation history table schema and provides sample queries. Predictive optimization optimizes your data layout for peak performance and cost efficiency. The system table tracks the operation history of this feature. For information on predictive optimization, see [Predictive optimization for Unity Catalog managed tables](<../../21_Tables/predictive_optimization/_index.md>).

**Table path**: This system table is located at `system.storage.predictive_optimization_operations_history`.

## Sections (read in order)

1. [Delivery considerations + Predictive optimization table schema](<01_Delivery_considerations_Predictive.md>)
2. [Example queries](<02_Example_queries.md>)
