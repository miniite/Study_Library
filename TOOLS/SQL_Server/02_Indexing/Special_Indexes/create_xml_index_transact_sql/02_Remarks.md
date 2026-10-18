---
id: "TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_xml_index_transact_sql/02_Remarks"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Special_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-xml-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE XML INDEX (Transact-SQL) - Remarks

[← Syntax + Arguments](<01_Syntax_Arguments.md>) · [Examples →](<03_Examples.md>) · section 2/4 of [CREATE XML INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - CREATE XML INDEX (Transact-SQL)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-xml-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-xml-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Computed columns derived from **xml** data types can be indexed either as a key or included nonkey column as long as the computed column data type is allowable as an index key column or nonkey column. You can't create a primary XML index on a computed **xml** column.

To view information about XML indexes, use the [sys.xml_indexes](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-xml-indexes-transact-sql) catalog view.

For more information about XML indexes, see [XML Indexes &#40;SQL Server&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/xml/xml-indexes-sql-server).

### XML compression

**Applies to**: SQL Server 2022 (16.x) and later versions, Azure SQL Database, and Azure SQL Managed Instance.

- XML indexes don't inherit the compression property of the table. To compress indexes, you must explicitly enable XML compression on XML indexes.
- Secondary XML indexes don't inherit the compression property of the Primary XML index.
- By default, the XML compression setting for XML indexes is set to OFF when the index is created.

## Additional remarks on index creation

For more information about index creation, see the "Remarks" section in [CREATE INDEX &#40;Transact-SQL&#41;](<../../Index_DDL_Reference/create_index_transact_sql/_index.md>).
