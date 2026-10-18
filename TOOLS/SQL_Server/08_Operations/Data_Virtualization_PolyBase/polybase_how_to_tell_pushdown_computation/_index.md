---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_how_to_tell_pushdown_computation"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-how-to-tell-pushdown-computation"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to tell if external pushdown occurred

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-how-to-tell-pushdown-computation)

<!-- explainer:start -->
> **From Microsoft Learn** - If a PolyBase query is performing slowly, you should determine if pushdown of your PolyBase query is occurring. Queries benefit from PolyBase external pushdown.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-how-to-tell-pushdown-computation](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-how-to-tell-pushdown-computation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article explains how to determine if a PolyBase query benefits from pushdown to the external data source. For more information on external pushdown, see [Pushdown computations in PolyBase](<../polybase_pushdown_computation/_index.md>).

## Sections (read in order)

1. [Is my query benefitting from external pushdown?](<01_Is_my_query_benefitting_from_exter.md>)
2. [Use trace flag 6408](<02_Use_trace_flag_6408.md>)
3. [Use DMV](<03_Use_DMV.md>)
