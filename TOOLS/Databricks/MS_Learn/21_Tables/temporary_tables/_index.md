---
id: "TOOLS/Databricks/MS_Learn/21_Tables/temporary_tables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/temporary-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Temporary tables in Databricks SQL and Databricks Runtime

**Learn page, split into 6 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/tables/temporary-tables)

<!-- explainer:start -->
> **From Microsoft Learn** - Temporary tables in Databricks SQL and Databricks Runtime store session-scoped data without creating permanent catalog objects. Data persists for up to 7 days or until the session ends.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/temporary-tables](https://learn.microsoft.com/en-us/azure/databricks/tables/temporary-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![check marked yes](<../../_media/check_b125d0_a9c719.png>) Databricks SQL ![check marked yes](<../../_media/check_b125d0_a9c719.png>) Databricks Runtime 18.1 and above

Temporary tables store data for the duration of a Azure Databricks session. Use temporary tables to materialize intermediate results for exploratory analysis or SQL data pipelines without creating permanent tables in your catalog.

## Sections (read in order)

1. [When to use temporary tables + Create or replace a temporary table](<01_When_to_use_temporary_tables_Creat.md>)
2. [Query temporary tables](<02_Query_temporary_tables.md>)
3. [Modify temporary tables](<03_Modify_temporary_tables.md>)
4. [Storage and cleanup](<04_Storage_and_cleanup.md>)
5. [Limitations](<05_Limitations.md>)
6. [Additional resources](<06_Additional_resources.md>)
