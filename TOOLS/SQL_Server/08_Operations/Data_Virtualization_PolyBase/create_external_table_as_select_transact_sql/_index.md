---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/create_external_table_as_select_transact_sql"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-as-select-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE EXTERNAL TABLE AS SELECT (CETAS) (Transact-SQL)

**Learn page, split into 12 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-as-select-transact-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - CREATE EXTERNAL TABLE AS SELECT (CETAS) creates an external table and then exports, in parallel, the results of a T-SQL SELECT statement.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-as-select-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-as-select-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) SQL Server 2022 (16.x) and later versions ![](<../../../_media/yes_icon_81c697.svg>) [Azure Synapse Analytics](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Creates an external table and then exports, in parallel, the results of a Transact-SQL SELECT statement.

- Azure Synapse Analytics supports Hadoop or Azure Blob storage.
- SQL Server 2022 (16.x) and later versions support `CREATE EXTERNAL TABLE AS SELECT` (CETAS) to create an external table and then export, in parallel, the result of a Transact-SQL SELECT statement to Azure Data Lake Storage (ADLS) Gen2, Azure Storage Account V2, and S3-compatible object storage.

> **Note**
> The capabilities and security of CETAS for Azure SQL Managed Instance are different from SQL Server or Azure Synapse Analytics. For more information, see the Azure SQL Managed Instance version of [CREATE EXTERNAL TABLE AS SELECT](<_index.md>).

> **Note**
> The capabilities and security of CETAS for serverless pools in Azure Synapse Analytics are different from SQL Server. For more information, see [CETAS with Synapse SQL](https://learn.microsoft.com/en-us/azure/synapse-analytics/sql/develop-tables-cetas#cetas-in-serverless-sql-pool).

 ![](<../../../_media/topic_link_icon_370444.svg>) [Transact-SQL syntax conventions](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/transact-sql-syntax-conventions-transact-sql)

## Sections (read in order)

1. [Syntax + Arguments](<01_Syntax_Arguments.md>)
2. [Permissions](<02_Permissions.md>)
3. [Remarks](<03_Remarks.md>)
4. [Limitations and restrictions](<04_Limitations_and_restrictions.md>)
5. [Examples](<05_Examples.md>)
6. [Related content](<06_Related_content.md>)
7. [Arguments](<07_Arguments.md>)
8. [Permissions](<08_Permissions.md>)
9. [Limitations and restrictions](<09_Limitations_and_restrictions.md>)
10. [Disabled by default](<10_Disabled_by_default.md>)
11. [Troubleshoot](<11_Troubleshoot.md>)
12. [Examples](<12_Examples.md>)
