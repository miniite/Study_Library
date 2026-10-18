---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/copy_into_transact_sql/05_Related_content"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# COPY INTO (Transact-SQL) - Related content

[← FAQ](<04_FAQ.md>) · [Syntax →](<06_Syntax.md>) · section 5/12 of [COPY INTO (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/12)** - Use the COPY statement in Azure Synapse Analytics and Warehouse in Microsoft Fabric to load data from Azure Storage and OneLake.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- [Loading overview with Azure Synapse Analytics](https://learn.microsoft.com/en-us/azure/sql-data-warehouse/design-elt-data-loading)
  ::: moniker-end

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This article explains how to use the `COPY` statement in Warehouse in Microsoft Fabric for loading from Azure Storage and OneLake. The `COPY` statement provides the most flexibility for high-throughput data ingestion into your Warehouse in Microsoft Fabric, and is a strategy to [Ingest data into your Warehouse in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-warehouse/ingest-data).

In Fabric Data Warehouse, the `COPY` statement supports CSV, JSONL, and PARQUET file formats. Supported data sources include Azure Data Lake Storage Gen2, Azure Blob Storage, and OneLake.

For more information on using `COPY INTO` on your Warehouse in Microsoft Fabric, see [Ingest data into your Warehouse in Microsoft Fabric using the COPY statement](https://learn.microsoft.com/en-us/fabric/data-warehouse/ingest-data-copy).

`COPY INTO` runs in the current user's SQL security context. SQL permission checks and audit attribution remain associated with that user. When you specify `CREDENTIAL = (IDENTITY = 'Workspace Identity')`, the workspace identity is used only to authorize access to the source files.

Use `COPY` for the following capabilities:

- Use lower privileged users to load data without needing strict CONTROL permissions on the warehouse.
- Execute a single T-SQL statement without having to create any other database objects.
- Properly parse and load CSV files where **delimiters** (string, field, row) **are escaped within string delimited columns**.
- Properly parse and load JSONL files where each line is a valid JSON object and fields are mapped using JSON path expressions.
- Specify a finer permission model without exposing storage account keys by using Shared Access Signatures (SAS).
- Use a different storage account for the `ERRORFILE` location (`REJECTED_ROW_LOCATION`).
- Customize default values for each target column and specify source data fields to load into specific target columns.
- Specify a custom row terminator, field terminator, and field quote for CSV files.
- Specify wildcards and multiple files in the storage location path.
- For more on data ingestion options and best practices, see [Ingest data into your Warehouse in Microsoft Fabric using the COPY statement](https://learn.microsoft.com/en-us/fabric/data-warehouse/ingest-data-copy).
