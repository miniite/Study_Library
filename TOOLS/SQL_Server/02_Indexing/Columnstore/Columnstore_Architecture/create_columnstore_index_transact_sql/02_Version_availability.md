---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/create_columnstore_index_transact_sql/02_Version_availability"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-columnstore-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE COLUMNSTORE INDEX (Transact-SQL) - Version availability

[← Syntax](<01_Syntax.md>) · [Arguments - CREATE CLUSTERED COLUMNSTORE INDEX →](<03_Arguments_CREATE_CLUSTERED_COLUMNS.md>) · section 2/12 of [CREATE COLUMNSTORE INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/12)** - CREATE COLUMNSTORE INDEX converts a rowstore table to a clustered columnstore index, or creates a nonclustered columnstore index.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-columnstore-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-columnstore-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Some of the options aren't available in all database engine versions. The following table shows the versions when the options are introduced in clustered columnstore and nonclustered columnstore indexes:

| Option | CLUSTERED | NONCLUSTERED |
| --- | --- | --- |
| `COMPRESSION_DELAY` | SQL Server 2016 (13.x) | SQL Server 2016 (13.x) |
| `DATA_COMPRESSION` | SQL Server 2016 (13.x) | SQL Server 2016 (13.x) |
| `ONLINE` | SQL Server 2019 (15.x) | SQL Server 2017 (14.x) |
| `WHERE` clause | N/A | SQL Server 2016 (13.x) |
| `ORDER` clause | SQL Server 2022 (16.x) | SQL Server 2025 (17.x) |

All options are available in Azure SQL Database and Azure SQL Managed Instance<sup>[AUTD](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/update-policy#always-up-to-date-update-policy)</sup>.

For more detail on feature availability, see [What's new in columnstore indexes](<../columnstore_indexes_what_s_new/01_Feature_summary_for_product_releas.md#feature-summary-for-product-releases>).
