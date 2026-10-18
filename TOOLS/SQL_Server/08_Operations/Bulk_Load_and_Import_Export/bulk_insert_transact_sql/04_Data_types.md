---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/bulk_insert_transact_sql/04_Data_types"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/bulk-insert-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# BULK INSERT (Transact-SQL) - Data types

[← Compatibility](<03_Compatibility.md>) · [Remarks →](<05_Remarks.md>) · section 4/8 of [BULK INSERT (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Transact-SQL reference for the BULK INSERT statement.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/bulk-insert-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/bulk-insert-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### String-to-decimal data type conversions

The string-to-decimal data type conversions used in `BULK INSERT` follow the same rules as the Transact-SQL [CONVERT](https://learn.microsoft.com/en-us/sql/t-sql/functions/cast-and-convert-transact-sql) function, which rejects strings representing numeric values that use scientific notation. Therefore, `BULK INSERT` treats such strings as invalid values and reports conversion errors.

To work around this behavior, use a format file to bulk import scientific notation **float** data into a decimal column. In the format file, explicitly describe the column as **real** or **float** data. For more information about these data types, see [float and real](https://learn.microsoft.com/en-us/sql/t-sql/data-types/float-and-real-transact-sql).

Format files represent **real** data as the **SQLFLT4** data type and **float** data as the **SQLFLT8** data type. For information about non-XML format files, see [Specify file storage type using bcp](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/specify-file-storage-type-by-using-bcp-sql-server).

#### Example of importing a numeric value that uses scientific notation

This example uses the following table in the `bulktest` database:

```sql
CREATE TABLE dbo.t_float
(
    c1 FLOAT,
    c2 DECIMAL (5, 4)
);
```

The user wants to bulk import data into the `t_float` table. The data file, `C:\t_float-c.dat`, contains scientific notation **float** data; for example:

```input
8.0000000000000002E-2 8.0000000000000002E-2
```

When copying this sample, be aware of different text editors and encodings that save tabs characters (\t) as spaces. A tab character is expected later in this sample.

However, `BULK INSERT` can't import this data directly into `t_float`, because its second column, `c2`, uses the **decimal** data type. Therefore, a format file is necessary. The format file must map the scientific notation **float** data to the decimal format of column `c2`.

The following format file uses the **SQLFLT8** data type to map the second data field to the second column:

```xml
<?xml version="1.0"?>
<BCPFORMAT xmlns="http://schemas.microsoft.com/sqlserver/2004/bulkload/format" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <RECORD>
    <FIELD ID="1" xsi:type="CharTerm" TERMINATOR="\t" MAX_LENGTH="30" />
    <FIELD ID="2" xsi:type="CharTerm" TERMINATOR="\r\n" MAX_LENGTH="30" />
  </RECORD>
  <ROW>
    <COLUMN SOURCE="1" NAME="c1" xsi:type="SQLFLT8" />
    <COLUMN SOURCE="2" NAME="c2" xsi:type="SQLFLT8" />
  </ROW>
</BCPFORMAT>
```

To use this format file (using the file name `C:\t_floatformat-c-xml.xml`) to import the test data into the test table, issue the following Transact-SQL statement:

```sql
BULK INSERT bulktest.dbo.t_float
FROM 'C:\t_float-c.dat'
WITH (FORMATFILE = 'C:\t_floatformat-c-xml.xml');
```

> **Important**
> Azure SQL Database and Fabric Data Warehouse support only reading from URI (for example, Azure Storage).

### Data types for bulk exporting or importing SQLXML documents

To bulk export or import SQLXML data, use one of the following data types in your format file:

| Data type | Effect |
| --- | --- |
| **SQLCHAR** or **SQLVARCHAR** | The data is sent in the client code page or in the code page implied by the collation). The effect is the same as specifying the `DATAFILETYPE = 'char'` without specifying a format file. |
| **SQLNCHAR** or **SQLNVARCHAR** | The data is sent as Unicode. The effect is the same as specifying the `DATAFILETYPE = 'widechar'` without specifying a format file. |
| **SQLBINARY** or **SQLVARBIN** | The data is sent without any conversion. |
