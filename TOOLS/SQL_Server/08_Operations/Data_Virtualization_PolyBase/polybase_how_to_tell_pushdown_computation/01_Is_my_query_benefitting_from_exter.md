---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_how_to_tell_pushdown_computation/01_Is_my_query_benefitting_from_exter"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-how-to-tell-pushdown-computation"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to tell if external pushdown occurred - Is my query benefitting from external pushdown?

[← overview](<_index.md>) · [Use trace flag 6408 →](<02_Use_trace_flag_6408.md>) · section 1/3 of [How to tell if external pushdown occurred](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - If a PolyBase query is performing slowly, you should determine if pushdown of your PolyBase query is occurring. Queries benefit from PolyBase external pushdown.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-how-to-tell-pushdown-computation](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-how-to-tell-pushdown-computation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Pushdown computation improves the performance of queries on external data sources. Certain computation tasks are delegated to the external data source instead of being brought to the SQL Server instance. Especially in the cases of filtering and join pushdown, the workload on the SQL Server instance can be greatly reduced.

PolyBase pushdown computation can significantly improve the performance of the query. If a PolyBase query is performing slowly, check if pushdown of your PolyBase query is occurring.

You can observe pushdown in the execution plan in three different scenarios:

- Filter predicate pushdown
- Join pushdown
- Aggregation pushdown

Two new features of SQL Server 2019 (15.x) enable administrators to determine if a PolyBase query is being pushed down to the external data source:

- View the [Estimated Execution Plan with trace flag 6408](#tf6408)
- View the `read_command` in the [sys.dm_exec_external_work](#dmv) dynamic management view

This article provides details on how to use each of these two use cases, for each of three pushdown scenarios.

## Limitations

The following limitations affect what you can push down to external data sources with [pushdown computations in PolyBase](<../polybase_pushdown_computation/_index.md>):

- Some T-SQL functions can prevent pushdown. For more information, see [PolyBase features and limitations](<../polybase_pushdown_computation/03_Syntax_that_prevents_pushdown.md#syntax-that-prevents-pushdown>).

- For a list of T-SQL functions that can otherwise be pushed down, see [Pushdown computations in PolyBase](<../polybase_pushdown_computation/02_Key_beneficial_scenarios_of_pushdo.md#pushdown-for-basic-expressions-and-operators>).

<a id="tf6408"></a>
