---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/onelake"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/onelake"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable OneLake catalog federation

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query-federation/onelake)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to enable OneLake federation to directly access Lakehouse and Warehouse data. Enable Unity Catalog to govern tables stored in OneLake.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/onelake](https://learn.microsoft.com/en-us/azure/databricks/query-federation/onelake); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article shows how to read data in OneLake using catalog federation. This allows Unity Catalog queries to run directly against OneLake storage.

OneLake federation enables you to analyze data stored in your Lakehouse or Warehouse without copying it, bringing powerful analytics and AI/BI capabilities in Azure Databricks directly to your OneLake data. Data access is read-only.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Set up catalog federation](<02_Set_up_catalog_federation.md>)
3. [Access unstructured data](<03_Access_unstructured_data.md>)
