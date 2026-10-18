---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/lakebase_vector"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-vector"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# lakebase_vector

**Learn page, split into 4 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-vector)

<!-- explainer:start -->
> **From Microsoft Learn** - Reference for the lakebase\_vector extension: ANN vector search with the lakebase\_ann index type in Lakebase.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-vector](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-vector); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `lakebase_vector` extension adds approximate nearest-neighbor (ANN) vector search to Lakebase via the `lakebase_ann` index type. It is a drop-in companion to [pgvector](https://github.com/pgvector/pgvector): the same vector types, distance operators, and query syntax work without modification.

## Sections (read in order)

1. [Install](<01_Install.md>)
2. [Configure the index](<02_Configure_the_index.md>)
3. [Tune search accuracy](<03_Tune_search_accuracy.md>)
4. [Operator classes](<04_Operator_classes.md>)
