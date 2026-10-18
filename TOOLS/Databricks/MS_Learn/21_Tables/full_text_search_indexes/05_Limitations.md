---
id: "TOOLS/Databricks/MS_Learn/21_Tables/full_text_search_indexes/05_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/full-text-search-indexes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Full-text search indexes on Unity Catalog managed tables - Limitations

[← Manage indexes](<04_Manage_indexes.md>) · [overview ↑](<_index.md>) · section 5/5 of [Full-text search indexes on Unity Catalog managed tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Accelerate substring and word lookups against text columns in Unity Catalog managed tables on Azure Databricks using full-text search indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/full-text-search-indexes](https://learn.microsoft.com/en-us/azure/databricks/optimizations/full-text-search-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Full-text search indexes have these limitations:

- Renaming an indexed column on the base table, or changing its data type, is not supported.
- Tables with OpenSharing are not supported. If you add the base table as an OpenSharing source or target after creating the index, Azure Databricks ignores the search index.
- Tables with shallow clones are not supported. If you add the base table as a shallow clone source after creating the index, Azure Databricks ignores the search index.
- Tables with attribute-based access controls, column masks, or row-level security policies are not supported. If you add any of these controls to a table with a search index, Azure Databricks ignores the search index. See [Core concepts for attribute-based access control (ABAC)](<../../27_Unity_Catalog/core_concepts/_index.md>).
