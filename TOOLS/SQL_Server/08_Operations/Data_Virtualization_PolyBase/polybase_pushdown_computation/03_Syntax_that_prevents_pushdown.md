---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_pushdown_computation/03_Syntax_that_prevents_pushdown"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-pushdown-computation"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pushdown computations in PolyBase - Syntax that prevents pushdown

[← Key beneficial scenarios of pushdown computation](<02_Key_beneficial_scenarios_of_pushdo.md>) · [Pushdown for parquet files →](<04_Pushdown_for_parquet_files.md>) · section 3/4 of [Pushdown computations in PolyBase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Enable pushdown computation to improve performance of queries on your Hadoop cluster. You can select a subset of rows/columns in an external table for pushdown.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-pushdown-computation](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-pushdown-computation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These T-SQL functions or syntax items prevent pushdown computation:

- `AT TIME ZONE`
- `CONCAT_WS`
- `TRANSLATE`
- `RAND`
- `CHECKSUM`
- `BINARY_CHECKSUM`
- `HASHBYTES`
- `ISJSON`
- `JSON_VALUE`
- `JSON_QUERY`
- `JSON_MODIFY`
- `NEWID`
- `STRING_ESCAPE`
- `COMPRESS`
- `DECOMPRESS`
- `GREATEST`
- `LEAST`
- `PARSE`

Pushdown support for the `FORMAT` and `TRIM` syntax was introduced in SQL Server 2019 (15.x) CU10.

### Filter clause with variable

When you specify a variable in a filter clause, by default SQL Server doesn't push down the filter clause. For example, the following query doesn't push down the filter clause:

```sql
DECLARE @BusinessEntityID INT

SELECT * FROM [Person].[BusinessEntity]
WHERE BusinessEntityID = @BusinessEntityID;
```

To enable pushdown of the variable, enable query optimizer hotfixes functionality using one of these methods:

- **Instance Level**: Enable trace flag 4199 as a startup parameter for the instance.
- **Database Level**: In the context of the database that has the PolyBase external objects, execute `ALTER DATABASE SCOPED CONFIGURATION SET QUERY_OPTIMIZER_HOTFIXES = ON`.
- **Query level**: Use query hint `OPTION (QUERYTRACEON 4199)` or `OPTION (USE HINT ('ENABLE_QUERY_OPTIMIZER_HOTFIXES'))`.

This limitation applies to execution of `sp_executesql` and to some functions in the filter clause.

SQL Server 2019 CU5 first introduced the ability to push down the variable.

For more information, see [sp_executesql](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-executesql-transact-sql).

### Collation conflict

Pushdown might not work with data that has different collations. Operators like `COLLATE` can also interfere with the outcome. SQL Server supports equal collations or binary collations. For more information, see [How to tell if external pushdown occurred](<../polybase_how_to_tell_pushdown_computation/_index.md>).
