---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/guidelines_for_online_index_operations/05_Online_default_options"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/guidelines-for-online-index-operations"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Guidelines for online index operations - Online default options

[← Resumable index considerations](<04_Resumable_index_considerations.md>) · [overview ↑](<_index.md>) · section 5/5 of [Guidelines for online index operations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Guidelines for online index operations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/guidelines-for-online-index-operations](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/guidelines-for-online-index-operations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can set online and resumable index operations as the default options at the database level by setting the `ELEVATE_ONLINE` or `ELEVATE_RESUMABLE` database-scoped configurations. With these default options, you can avoid accidentally starting an offline index operation that makes a table or index inaccessible while it's running. Both options cause the database engine to automatically elevate certain index operations to online or resumable execution.

You can set either option as `FAIL_UNSUPPORTED`, `WHEN_SUPPORTED`, or `OFF`. You can set different values for `ELEVATE_ONLINE` and `ELEVATE_RESUMABLE`. For more information, see [ALTER DATABASE SCOPED CONFIGURATION](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-scoped-configuration-transact-sql).

Both `ELEVATE_ONLINE` and `ELEVATE_RESUMABLE` only apply to DDL statements that support the online and resumable syntax respectively. For example, if you attempt to create an XML index with `ELEVATE_ONLINE = FAIL_UNSUPPORTED`, the operation runs offline since XML indexes don't support the `ONLINE` option. The options only affect DDL statements that are submitted without specifying an `ONLINE` or `RESUMABLE` option. For example, by submitting a statement with `ONLINE = OFF` or `RESUMABLE = OFF`, the user can override a `FAIL_UNSUPPORTED` setting and run a statement offline and/or nonresumably.

> **Note**
> `ELEVATE_ONLINE` and `ELEVATE_RESUMABLE` don't apply to XML index operations.

## Related content

- [How online index operations work](<../how_online_index_operations_work/_index.md>)
- [Perform index operations online](<../perform_index_operations_online.md>)
- [ALTER INDEX (Transact-SQL)](<../../Index_DDL_Reference/alter_index_transact_sql/_index.md>)
- [CREATE INDEX (Transact-SQL)](<../../Index_DDL_Reference/create_index_transact_sql/_index.md>)
