---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/copy_into_transact_sql"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# COPY INTO (Transact-SQL)

**Learn page, split into 12 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - Use the COPY statement in Azure Synapse Analytics and Warehouse in Microsoft Fabric to load data from Azure Storage and OneLake.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [Azure Synapse Analytics](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

> **Tip**
> [Microsoft Fabric Data Warehouse](https://learn.microsoft.com/en-us/fabric/data-warehouse) is an enterprise scale relational warehouse on a data lake foundation, with a future-ready architecture, built-in AI, and new features. If you're new to data warehousing, start with Fabric Data Warehouse. Existing [dedicated SQL pool workloads can upgrade to Fabric](https://learn.microsoft.com/en-us/fabric/data-warehouse/migration-synapse-dedicated-sql-pool-warehouse) to access new capabilities across data science, real-time analytics, and reporting.
> 
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Migration Assistant for Fabric Data Warehouse](https://learn.microsoft.com/en-us/fabric/data-warehouse/migration-assistant).

This article explains how to use the `COPY` statement in Azure Synapse Analytics for loading data from external storage accounts. The `COPY` statement provides the most flexibility for high-throughput data ingestion into Azure Synapse Analytics.

> **Note**
> For Warehouse in Microsoft Fabric, see [COPY INTO](<_index.md>).

Use `COPY` for the following capabilities:

- Use lower privileged users to load data without needing strict CONTROL permissions on the data warehouse.
- Execute a single T-SQL statement without having to create any other database objects.
- Properly parse and load CSV files where *delimiters* (string, field, row) are escaped *within* string delimited columns.
- Specify a finer permission model without exposing storage account keys by using Shared Access Signatures (SAS).
- Use a different storage account for the `ERRORFILE` location (`REJECTED_ROW_LOCATION`).
- Customize default values for each target column and specify source data fields to load into specific target columns.
- Specify a custom row terminator, field terminator, and field quote for CSV files.
- Use SQL Server Date formats for CSV files.
- Specify wildcards and multiple files in the storage location path.
- Automatic schema discovery simplifies the process of defining and mapping source data into target tables.
- The automatic table creation process automatically creates the tables and works alongside automatic schema discovery.
- Directly load complex data types from Parquet files such as Maps and Lists into string columns, without using other tools to preprocess the data.

> **Note**
> To load complex data types from Parquet files, turn on automatic table creation by using `AUTO_CREATE_TABLE`.

For comprehensive examples and quickstarts using the `COPY` statement, see:

- [Quickstart: Bulk load data using the COPY statement](https://learn.microsoft.com/en-us/azure/synapse-analytics/sql-data-warehouse/quickstart-bulk-load-copy-tsql)
- [Quickstart: Examples using the COPY statement and its supported authentication methods](https://learn.microsoft.com/en-us/azure/synapse-analytics/sql-data-warehouse/quickstart-bulk-load-copy-tsql-examples)
- [Quickstart: Creating the COPY statement using the rich Synapse Studio UI](https://learn.microsoft.com/en-us/azure/synapse-analytics/quickstart-load-studio-sql-pool)

> **Note**
> [Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/fundamentals/new-name) was previously known as Azure Active Directory (Azure AD).

## Sections (read in order)

1. [Syntax + Arguments](<01_Syntax_Arguments.md>)
2. [Remarks](<02_Remarks.md>)
3. [Examples](<03_Examples.md>)
4. [FAQ](<04_FAQ.md>)
5. [Related content](<05_Related_content.md>)
6. [Syntax](<06_Syntax.md>)
7. [Arguments](<07_Arguments.md>)
8. [Use COPY INTO with OneLake](<08_Use_COPY_INTO_with_OneLake.md>)
9. [Permissions](<09_Permissions.md>)
10. [Remarks](<10_Remarks.md>)
11. [COPY INTO source limitations](<11_COPY_INTO_source_limitations.md>)
12. [Examples](<12_Examples.md>)
