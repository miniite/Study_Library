---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/optimized_plan_forcing_query_store/02_Considerations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-plan-forcing-query-store"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimized plan forcing with Query Store - Considerations

[← Optimized plan forcing implementation](<01_Optimized_plan_forcing_implementat.md>) · [Enable and disable optimized plan forcing →](<03_Enable_and_disable_optimized_plan.md>) · section 2/4 of [Optimized plan forcing with Query Store](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn about optimized plan forcing and optimization replay scripts in Query Store.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-plan-forcing-query-store](https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-plan-forcing-query-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When the optimized plan forcing feature is enabled, the eligibility criteria for optimized plan forcing is:

1. Only query plans that go through full optimization are eligible, which can be verified by the presence of the `StatementOptmLevel="FULL"` property.

1. Statements with RECOMPILE hint and distributed queries aren't eligible.

However, if the Query Store independently captures a query plan that was scoped out by optimized plan forcing, the optimization replay script is created for a second recompilation of that same query, subject to default recompilation events. Learn more about recompilation in [Recompiling Execution Plans](<../../Query_Optimizer/query_processing_architecture_guide/_index.md>).

Even if an optimization replay script was generated, it might not be persisted in the Query Store if the Query Store configured capture policies criteria aren't met, notably the number of executions of that statement and its cumulated compile and execution times. In this case, the invalid optimization replay script is removed from memory asynchronously.
