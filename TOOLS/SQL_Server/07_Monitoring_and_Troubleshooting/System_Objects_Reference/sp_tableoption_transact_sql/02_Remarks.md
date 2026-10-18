---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sp_tableoption_transact_sql/02_Remarks"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-tableoption-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# sys.sp_tableoption (Transact-SQL) - Remarks

[← Syntax + Arguments](<01_Syntax_Arguments.md>) · [Examples →](<03_Examples.md>) · section 2/3 of [sys.sp_tableoption (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - sp_tableoption sets option values for user-defined tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-tableoption-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-tableoption-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

`sp_tableoption` can be used only to set option values for user-defined tables. To display table properties, use OBJECTPROPERTY or query `sys.tables`.

The text in row option in `sp_tableoption` can be enabled or disabled only on tables that contain text columns. If the table doesn't have a text column, SQL Server raises an error.

When the text in row option is enabled, the *@OptionValue* parameter allows users to specify the maximum size to be stored in a row for a BLOB. The default is 256 bytes, but values can range from 24 through 7000 bytes.

**text**, **ntext**, or **image** strings are stored in the data row if the following conditions apply:

- Text in row is enabled.
- The length of the string is shorter than the limit specified in *@OptionValue*.
- There's enough space available in the data row.

When BLOB strings are stored in the data row, reading and writing the **text**, **ntext**, or **image** strings can be as fast as reading or writing character and binary strings. SQL Server doesn't have to access separate pages to read or write the BLOB string.

If a **text**, **ntext**, or **image** string is larger than the specified limit or the available space in the row, pointers are stored in the row instead. The conditions for storing the BLOB strings in the row nonetheless apply: There must be enough space in the data row to hold the pointers.

BLOB strings and pointers stored in the row of a table are treated similarly to variable-length strings. SQL Server uses only the number of bytes required to store the string or the pointer.

Existing BLOB strings aren't converted immediately when text in row is first enabled. The strings are converted only when they are updated. Likewise, when the text in row option limit is increased, the **text**, **ntext**, or **image** strings already in the data row aren't converted to adhere to the new limit until the time they are updated.

> **Note**
> Disabling the text in row option or reducing the limit of the option will require the conversion of all BLOBs; therefore, the process can be long, depending on the number of BLOB strings that must be converted. The table is locked during the conversion process.

A table variable, including a function that returns a table variable, automatically has the text in row option enabled with a default inline limit of 256. This option can't be changed.

The text in row option supports the TEXTPTR, WRITETEXT, UPDATETEXT, and READTEXT functions. Users can read parts of a BLOB with the SUBSTRING() function, but must remember that in-row text pointers have different duration and number limits from other text pointers.

To change a table from **vardecimal** storage format back to the normal decimal storage format, the database must be in the SIMPLE recovery model. Changing the recovery model will break the log chain for backup purposes, therefore you should create a full database backup after removing the **vardecimal** storage format from a table.

If you're converting an existing LOB data type column (text, ntext, or image) to small-to-medium large value types (**varchar(max)**, **nvarchar(max)**, or **varbinary(max)**), and most statements don't reference the large value type columns in your environment, consider changing **large_value_types_out_of_row** to `1` to gain optimal performance. When the **large_value_types_out_of_row** option value is changed, existing **varchar(max)**, **nvarchar(max)**, **varbinary(max)**, and **xml** values aren't immediately converted. The storage of the strings is changed as they are updated later. Any new values inserted into a table are stored according to the table option in effect. For immediate results, either make a copy of the data and then repopulate the table after changing the **large_value_types_out_of_row** setting or update each small-to-medium large value types column to itself so that the storage of the strings is changed with the table option in effect. Consider rebuilding the indexes on the table after the update or repopulation to condense the table.

## Permissions

To execute `sp_tableoption` requires `ALTER` permission on the table.
