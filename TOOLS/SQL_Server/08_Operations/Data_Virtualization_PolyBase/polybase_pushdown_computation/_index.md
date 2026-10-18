---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_pushdown_computation"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-pushdown-computation"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pushdown computations in PolyBase

**Learn page, split into 4 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-pushdown-computation)

<!-- explainer:start -->
> **From Microsoft Learn** - Enable pushdown computation to improve performance of queries on your Hadoop cluster. You can select a subset of rows/columns in an external table for pushdown.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-pushdown-computation](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-pushdown-computation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) SQL Server 2016 (13.x) and later versions

Pushdown computation improves the performance of queries on external data sources. Beginning in SQL Server 2016 (13.x), pushdown computations were available for Hadoop external data sources. SQL Server 2019 (15.x) introduced pushdown computations for other types of external data sources.

> **Note**
> To determine whether or not PolyBase pushdown computation is benefiting your query, see [How to tell if external pushdown occurred](<../polybase_how_to_tell_pushdown_computation/_index.md>).

## Sections (read in order)

1. [Enable pushdown computation](<01_Enable_pushdown_computation.md>)
2. [Key beneficial scenarios of pushdown computation](<02_Key_beneficial_scenarios_of_pushdo.md>)
3. [Syntax that prevents pushdown](<03_Syntax_that_prevents_pushdown.md>)
4. [Pushdown for parquet files](<04_Pushdown_for_parquet_files.md>)
