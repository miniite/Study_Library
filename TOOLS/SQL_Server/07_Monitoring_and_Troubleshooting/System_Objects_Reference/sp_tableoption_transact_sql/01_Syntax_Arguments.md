---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sp_tableoption_transact_sql/01_Syntax_Arguments"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-tableoption-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# sys.sp_tableoption (Transact-SQL) - Syntax + Arguments

[← overview](<_index.md>) · [Remarks →](<02_Remarks.md>) · section 1/3 of [sys.sp_tableoption (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - sp_tableoption sets option values for user-defined tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-tableoption-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-tableoption-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Syntax

```syntaxsql
sys.sp_tableoption
    [ @TableNamePattern = ] N'TableNamePattern'
    , [ @OptionName = ] 'OptionName'
    , [ @OptionValue = ] 'OptionValue'
[ ; ]
```

#### [ @TableNamePattern = ] N'*TableNamePattern*'

The qualified or nonqualified name of a user-defined database table. *@TableNamePattern* is **nvarchar(776)**, with no default. If a fully qualified table name, including a database name, is provided, the database name must be the name of the current database. Table options for multiple tables can't be set at the same time.

#### [ @OptionName = ] '*OptionName*'

A table option name. *@OptionName* is **varchar(35)**, and can be one of the following values.

| Value | Description |
| --- | --- |
| `table lock on bulk load` | When disabled (the default), it causes the bulk load process on user-defined tables to obtain row locks. When enabled, it causes the bulk load processes on user-defined tables to obtain a bulk update lock. |
| `insert row lock` | No longer supported.<br /><br />This option has no effect on the locking behavior of SQL Server and is included only for compatibility of existing scripts and procedures. |
| `text in row` | When `OFF` or `0` (disabled, the default), it doesn't change current behavior, and there's no BLOB in row.<br /><br />When specified and *@OptionValue* is `ON` (enabled) or an integer value from `24` through `7000`, new **text**, **ntext**, or **image** strings are stored directly in the data row. All existing BLOB (binary large object: **text**, **ntext**, or **image**) data are changed to text in row format when the BLOB value is updated. For more information, see Remarks. |
| `large value types out of row` | 1 = **varchar(max)**, **nvarchar(max)**, **varbinary(max)**, **xml**, and large user-defined type (UDT) columns in the table are stored out of row, with a 16-byte pointer to the root.<br /><br />0 = **varchar(max)**, **nvarchar(max)**, **varbinary(max)**, **xml**, and large UDT values are stored directly in the data row, up to a limit of 8,000 bytes and as long as the value can fit in the record. If the value doesn't fit in the record, a pointer is stored in-row and the rest is stored out of row in the LOB storage space. 0 is the default value.<br /><br />Large user-defined type (UDT) applies to: SQL Server 2008 (10.0.x) and later.<br /><br />Use the `TEXTIMAGE_ON` option of [CREATE TABLE](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-table-transact-sql) to specify a location for storage of large data types. |
| **vardecimal** storage format | **Applies to**: SQL Server 2008 (10.0.x) and later.<br /><br />When `TRUE`, `ON`, or `1`, the designated table is enabled for **vardecimal** storage format. When `FALSE`, `OFF`, or `0`, the table isn't enabled for **vardecimal** storage format. **vardecimal** storage format can be enabled only when the database is enabled for **vardecimal** storage format by using [sp_db_vardecimal_storage_format](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-db-vardecimal-storage-format-transact-sql). In SQL Server 2008 (10.0.x) and later, **vardecimal** storage format is deprecated. Use `ROW` compression instead. For more information, see [Data compression](https://learn.microsoft.com/en-us/sql/relational-databases/data-compression/data-compression). 0 is the default value. |

#### [ @OptionValue = ] '*OptionValue*'

Specifies whether the *@OptionName* is enabled (`TRUE`, `ON`, or `1`) or disabled (`FALSE`, `OFF`, or `0`). *@OptionValue* is **varchar(12)**, with no default. *@OptionValue* is case insensitive.

For the text in row option, valid option values are `0`, `ON`, `OFF`, or an integer from `24` through `7000`. When *@OptionValue* is `ON`, the limit defaults to 256 bytes.

## Return code values

`0` (success) or error number (failure).
