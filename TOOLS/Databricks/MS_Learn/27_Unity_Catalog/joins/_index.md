---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/joins"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/joins"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Joins in metric views

**Learn page, split into 4 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/joins)

<!-- explainer:start -->
> **From Microsoft Learn** - Enrich metric view source data with joins to related tables: star schemas, snowflake schemas, one-to-many joins, and join cardinality.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/joins](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/joins); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Joins in metric views enrich your source data with attributes from related tables. They support direct joins from a fact table to dimension tables (star schema), multi-hop joins across normalized dimension tables (snowflake schema), and one-to-many joins that aggregate facts from related tables. By default, all joins are many-to-one, so each source row matches at most one row in the joined table.

## Sections (read in order)

1. [Star schema joins](<01_Star_schema_joins.md>)
2. [Snowflake schema joins](<02_Snowflake_schema_joins.md>)
3. [Join cardinality](<03_Join_cardinality.md>)
4. [Additional resources](<04_Additional_resources.md>)
