---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/query_store_hints/04_Execution_Plan_XML_attributes"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-hints"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query Store hints - Execution Plan XML attributes

[← Query Store hints system stored procedures](<03_Query_Store_hints_system_stored_pr.md>) · [Query Store hints and feature interoperability →](<05_Query_Store_hints_and_feature_inte.md>) · section 4/7 of [Query Store hints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn about the Query Store hints feature, which can be used to shape query plans without changing application code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-hints](https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-hints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When hints are applied, the following result set appears in the `StmtSimple` element of the [Execution plan](<../../Execution_Plans/execution_plans.md>) in [XML format](<../../Execution_Plans/save_an_execution_plan_in_xml_format.md>):

| Attribute | Description |
| --- | --- |
| `QueryStoreStatementHintText` | Actual Query Store hints applied to the query |
| `QueryStoreStatementHintId` | Unique identifier of a query hint |
| `QueryStoreStatementHintSource` | Source of Query Store hint (for example, `User`) |

> **Note**
> These XML elements are available via the output of the Transact-SQL commands [SET STATISTICS XML](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-statistics-xml-transact-sql) and [SET SHOWPLAN_XML](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-showplan-xml-transact-sql).
