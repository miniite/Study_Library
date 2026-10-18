---
id: "TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_json_index_transact_sql/01_Syntax_Arguments"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Special_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-json-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE JSON INDEX (Transact-SQL) - Syntax + Arguments

[← overview](<_index.md>) · [Predicates supported with a JSON index →](<02_Predicates_supported_with_a_JSON_i.md>) · section 1/4 of [CREATE JSON INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Creates a JSON index on a specified table and column.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-json-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-json-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Syntax

```syntaxsql
CREATE JSON INDEX name ON table_name (json_column_name)
  [ FOR ( sql_json_path [ , ...n ] ) ]
  [ WITH ( <json_index_option> [ , ...n ] ) ]
  [ ON { filegroup_name | "default" } ]
[ ; ]

<object> ::=
    { database_name.schema_name.table_name | schema_name.table_name | table_name }

<sql_json_path> ::=
    { character_string_literal }

<json_index_option> ::=
{
    OPTIMIZE_FOR_ARRAY_SEARCH = { ON | OFF }
  | FILLFACTOR = fillfactor
  | DROP_EXISTING = { ON | OFF }
  | ONLINE = OFF
  | ALLOW_ROW_LOCKS = { ON | OFF }
  | ALLOW_PAGE_LOCKS = { ON | OFF }
  | MAXDOP = max_degree_of_parallelism
  | DATA_COMPRESSION = { NONE | ROW | PAGE }
}
```

### index_name

The name of the index. Index names must be unique within a table but don't have to be unique within a database. Index names must follow the rules of [identifiers](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-identifiers).

- **ON \<object> ( *json_column_name* )**

  Specifies the object (database, schema, or table) on which the index is to be created, and the name of the **json** column.

- ***json_column_name***

  The name of the column of **json** data type in `table_name` that contains zero or more of the specified SQL/JSON paths.

- ***sql_json_path***

  The SQL/JSON path that needs to be extracted and indexed from `json_column_name`. The default for `sql_json_path` is `$`.

  - Recursively indexes all keys/values from the specified path onward.
  - Supports up to 128 levels in the JSON document path.
  - Doesn't allow overlapping.

  For example, `$.a` and `$.a.b` raise an error, since the path `$.a` recursively includes all the paths and the user intent is unclear.

#### ON *filegroup_name*

Creates the specified index on the specified filegroup. If no location is specified and the table isn't partitioned, the index uses the same filegroup as the underlying table. The filegroup must already exist.

#### ON "default"

Creates the specified index on the default filegroup.

The term default, in this context, isn't a keyword. It's an identifier for the default filegroup and must be delimited, as in `ON "default"` or `ON [default]`. If `"default"` is specified, the `QUOTED_IDENTIFIER` option must be `ON` for the current session. This is the default setting. For more information, see [SET QUOTED_IDENTIFIER](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-quoted-identifier-transact-sql).

#### \<object>:: =

The fully qualified or non-fully qualified object to be indexed.

- ***database_name***

  The name of the database.

- ***schema_name***

  The name of the schema to which the table belongs.

- ***table_name***

  The name of the table to be indexed.

#### OPTIMIZE_FOR_ARRAY_SEARCH = { ON | OFF }

Specifies if array searches are optimized in the JSON index. The default is `OFF`.

#### FILLFACTOR = *fillfactor*

Specifies a percentage that indicates how full the Database Engine should make the leaf level of each index page during index creation or rebuild. *fillfactor* must be an integer value from `1` to `100`. The default is `0`. If *fillfactor* is `100` or `0`, the Database Engine creates indexes with leaf pages filled to capacity.

> **Note**
> Fill factor values `0` and `100` are the same in all respects.

The `FILLFACTOR` setting applies only when the index is created or rebuilt. The Database Engine doesn't dynamically keep the specified percentage of empty space in the pages. To view the fill factor setting, use the [sys.indexes](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-indexes-transact-sql) catalog view.

Creating a clustered index with a `FILLFACTOR` less than `100` affects the amount of storage space the data occupies, because the Database Engine redistributes the data when it creates the clustered index.

For more information, see [Specify Fill Factor for an Index](<../../../01_Architecture_and_Storage/B-Tree_Structure/Page_Splits_and_Fill_Factor/specify_fill_factor_for_an_index.md>).

#### DROP_EXISTING = { ON | OFF }

Specifies that the named, preexisting JSON index is dropped and rebuilt. The default is `OFF`.

- **ON**

  The existing index is dropped and rebuilt. The index name specified must be the same as a currently existing index; however, the index definition can be modified. For example, you can specify different columns, sort order, partition scheme, or index options.

- **OFF**

  An error is displayed if the specified index name already exists.

The index type can't be changed by using `DROP_EXISTING`.

#### ONLINE = OFF

Specifies that underlying tables and associated indexes aren't available for queries and data modification during the index operation. In this version of SQL Server, online index builds aren't supported for JSON indexes. If this option is set to `ON` for a JSON index, an error is raised. Either omit the `ONLINE` option or set `ONLINE` to `OFF`.

An offline index operation that creates, rebuilds, or drops a JSON index, acquires a Schema modification (Sch-M) lock on the table. This prevents all user access to the underlying table for the duration of the operation.

Online index operations aren't available in every edition of SQL Server.

For a list of features supported by the editions of SQL Server on Windows, see:

- [Editions and supported features of SQL Server 2025](https://learn.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-2025)
- [Editions and supported features of SQL Server 2022](https://learn.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-2022)
- [Editions and supported features of SQL Server 2019](https://learn.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-2019)
- [Editions and supported features of SQL Server 2017](https://learn.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-2017)

#### ALLOW_ROW_LOCKS = { ON | OFF }

Specifies whether row locks are allowed. The default is `ON`.

- **ON**

  Row locks are allowed when accessing the index. The Database Engine determines when row locks are used.

- **OFF**

  Row locks aren't used.

#### ALLOW_PAGE_LOCKS = { ON | OFF }

Specifies whether page locks are allowed. The default is `ON`.

- **ON**

  Page locks are allowed when accessing the index. The Database Engine determines when page locks are used.

- **OFF**

  Page locks aren't used.

#### MAXDOP = *max_degree_of_parallelism*

Overrides the `max degree of parallelism` configuration option for the duration of the index operation. Use `MAXDOP` to limit the number of processors used in a parallel plan execution. The maximum is 64 processors.

> **Important**
> Although the `MAXDOP` option is syntactically supported, `CREATE JSON INDEX` currently always uses only a single processor.

*max_degree_of_parallelism* can be one of the following values.

| Value | Description |
| --- | --- |
| `1` | Suppresses parallel plan generation. |
| `>1` | Restricts the maximum number of processors used in a parallel index operation to the specified number or fewer based on the current system workload. |
| `0` (default) | Uses the actual number of processors or fewer based on the current system workload. |

For more information, see [Configure parallel index operations](<../../Index_Maintenance/configure_parallel_index_operations.md>).

Parallel index operations aren't available in every edition of SQL Server.

For a list of features supported by the editions of SQL Server on Windows, see:

- [Editions and supported features of SQL Server 2025](https://learn.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-2025)
- [Editions and supported features of SQL Server 2022](https://learn.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-2022)
- [Editions and supported features of SQL Server 2019](https://learn.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-2019)
- [Editions and supported features of SQL Server 2017](https://learn.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-2017)

#### DATA_COMPRESSION = { NONE | ROW | PAGE }

Determines the level of data compression used by the index.

- **NONE**

  No compression used on data by the index

- **ROW**

  Row compression used on data by the index

- **PAGE**

  Page compression used on data by the index

## Remarks

Every option can be specified only once per `CREATE JSON INDEX` statement. Specifying a duplicate of any option raises an error.

#### [ ON { *filegroup_name* | "default" } ]

If you specify a filegroup for a JSON index, the index is placed on that filegroup, regardless of the partitioning scheme of the table.

For more information about creating indexes, see the Remarks section in [CREATE INDEX](<../../Index_DDL_Reference/create_index_transact_sql/03_Remarks.md#remarks>).
