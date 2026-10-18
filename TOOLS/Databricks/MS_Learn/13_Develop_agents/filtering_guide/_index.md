---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/filtering_guide"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/filtering-guide"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI Search filtering guide

**Learn page, split into 2 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-search/filtering-guide)

<!-- explainer:start -->
> **From Microsoft Learn** - Filter Databricks AI Search queries by column: dictionary syntax for standard endpoints and SQL-like filter strings for storage-optimized endpoints, with examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/filtering-guide](https://learn.microsoft.com/en-us/azure/databricks/ai-search/filtering-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

AI Search filter expressions narrow query results by column value. The syntax differs by endpoint type: standard endpoints use a Python dictionary, and storage-optimized endpoints use a SQL-like filter string.

- **Standard endpoints** use a Python dictionary, where the key encodes both the column name and the operator (for example, `{"price <": 200}`).
- **Storage-optimized endpoints** use a SQL-like filter string similar to a `WHERE` clause (for example, `"price < 200"`).

For a complete reference of supported operators and where to find filters in the query API, see [Use filters on queries](<../query_ai_search/_index.md>). For example notebooks, see [Example notebooks](#example-notebooks).

## Sections (read in order)

1. [Standard endpoints](<01_Standard_endpoints.md>)
2. [Storage-optimized endpoints](<02_Storage_optimized_endpoints.md>)
