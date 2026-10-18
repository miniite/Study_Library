---
id: "TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_json_index_transact_sql/03_Limitations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Special_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-json-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE JSON INDEX (Transact-SQL) - Limitations

[← Predicates supported with a JSON index](<02_Predicates_supported_with_a_JSON_i.md>) · [Examples →](<04_Examples.md>) · section 3/4 of [CREATE JSON INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Creates a JSON index on a specified table and column.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-json-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-json-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following limitations exist for the JSON index statement:

- Only one JSON index can be created on a **json** column in a table.
- You can create up to 249 JSON indexes in a table. Creating more than one JSON index on a specific JSON column isn't supported.
- A JSON index can't be created on computed **json** columns.
- A JSON index can't be created on **json** columns in a view, table-valued variable, or memory optimized table.
- A JSON index can be created or altered only in an offline manner.
- JSON paths can't overlap in the index definition. For example, `$a` and `$a.b` overlap, and aren't allowed in the `CREATE JSON INDEX` statement.
- Modification of paths requires recreating the JSON index.
- JSON indexes aren't supported in index hints.
- The data compression option isn't supported.
