---
id: "TOOLS/Databricks/MS_Learn/11_Genie/volumes/05_Content_search_supported_regions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/volumes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Analyze files in volumes with a Genie Agent - Content search supported regions

[← Attach volumes to a Genie Agent](<04_Attach_volumes_to_a_Genie_Agent.md>) · [Limitations →](<06_Limitations.md>) · section 5/7 of [Analyze files in volumes with a Genie Agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Attach Unity Catalog volumes to a Genie Agent so business users can ask questions across PDFs and slide decks. Content search indexes them automatically.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/volumes](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/volumes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Content search is available in the regions listed in this section.

In some regions, content search runs only if an account admin enables cross-Geo processing, which allows Azure Databricks to process your files outside your workspace Geo. See [Enable cross-Geo processing](https://learn.microsoft.com/en-us/azure/databricks/resources/databricks-geos#cross-geo-processing).

### Regions that don't require cross-Geo processing

Content search runs in your workspace region for the following regions:

- Australia East
- Central US
- East US
- East US 2
- France Central
- Germany West Central
- Japan East
- North Central US
- North Europe
- South Central US
- West Europe
- West US
- West US 2

### Regions that require cross-Geo processing

For the following regions, an account admin must enable cross-Geo processing before content search runs:

- Brazil South
- Canada Central
- Central India
- East Asia
- Southeast Asia
- UK South
