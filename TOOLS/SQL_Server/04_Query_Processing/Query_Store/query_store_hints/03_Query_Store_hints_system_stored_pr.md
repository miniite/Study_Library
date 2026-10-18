---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/query_store_hints/03_Query_Store_hints_system_stored_pr"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-hints"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query Store hints - Query Store hints system stored procedures

[← When to use Query Store hints](<02_When_to_use_Query_Store_hints.md>) · [Execution Plan XML attributes →](<04_Execution_Plan_XML_attributes.md>) · section 3/7 of [Query Store hints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn about the Query Store hints feature, which can be used to shape query plans without changing application code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-hints](https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-hints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To create or update hints, use [sys.sp_query_store_set_hints](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sys-sp-query-store-set-hints-transact-sql). Hints are specified in a valid string format `N'OPTION (...)'`.

- When you create a Query Store hint, if no Query Store hint exists for a specific `query_id`, a new Query Store hint is created.
- When you create or update a Query Store hint, if a Query Store hint already exists for a specific `query_id`, the last value provided overrides previously specified values for the associated query.
- If a `query_id` doesn't exist, an error is raised.

For a complete list of hints that are supported as a Query Store hint, see [sys.sp_query_store_set_hints](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sys-sp-query-store-set-hints-transact-sql).

To remove hints associated with a `query_id`, use [sys.sp_query_store_clear_hints](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sys-sp-query-store-clear-hints-transact-sql).

> **Tip**
> You might need to set or clear hints for all `query_id` values matching a query hash.
>
> [dbo.sp_query_store_modify_hints_by_query_hash](https://github.com/microsoft/sql-server-samples/blob/master/samples/features/query-store/sp_query_store_modify_hints_by_query_hash.sql) is a sample stored procedure that calls the `sys.sp_query_store_set_hints` or `sys.sp_query_store_clear_hints` system stored procedure in a loop to accomplish this.
