---
id: "TOOLS/Databricks/MS_Learn/21_Tables/transactions/04_Read_from_non_transactional_source"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/transactions/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transactions - Read from non-transactional sources

[← Supported operations](<03_Supported_operations.md>) · [Transaction isolation →](<05_Transaction_isolation.md>) · section 4/10 of [Transactions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/10)** - Run multiple SQL statements as a single atomic transaction on Unity Catalog tables on Azure Databricks. All changes succeed or roll back together, guaranteeing data consistency.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/transactions/](https://learn.microsoft.com/en-us/azure/databricks/transactions/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Warning

Non-transactional reads are not repeatable. Concurrent changes to the source data during the transaction might result in inconsistent reads.

Transactions allow you to read from non-transactional sources. Non-transactional sources include external tables using Parquet, Avro, CSV, and JSON file formats, and [federated tables using JDBC](<../../06_Data_guides/query_federation.md>). To read non-transactional sources, reference the source by name and use the `allow_nontransactional_read` hint.

Within a transaction, you can also query the [`information_schema`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-information-schema).

You can read files directly with the [`read_files`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/read_files) table-valued function.

Path-based access is not supported. If you reference a file directly by path instead, such as `` FROM parquet.`/path/to/data` ``, the transaction fails with a `PATH_BASED_ACCESS` error.

The following code example shows how to use the hint on an external table using JSON:

```sql
BEGIN TRANSACTION;
-- Non-transactional source, hint required
INSERT INTO transactional_table
SELECT col1, col2
FROM external_json_table
WITH (allow_nontransactional_read = true);

COMMIT;
```

### Example: non-transactional read

The following example shows a non-transactional read from an external table using Parquet. This example requires you to have an existing external location with read and write access.

See [Connect to an Azure Data Lake Storage Gen2 (ADLS Gen2) external location](<../../06_Data_guides/external_locations_adls/_index.md>).

To register the Parquet source as a named external table, run the following:

```sql
CREATE TABLE main.default.external_parquet_table
USING PARQUET
LOCATION 'abfss://my-container@my-storage-account.dfs.core.windows.net/path/to/data'; -- existing external location
```

To read both a non-transactional Parquet source and a managed table using Delta Lake in a transaction, run the following:

```sql
BEGIN ATOMIC
-- Non-transactional source, hint required
INSERT INTO transactional_table
SELECT col1, col2
FROM external_parquet_table
WITH (allow_nontransactional_read = true);

-- Managed table source, no hint is required
INSERT INTO another_table
SELECT * FROM managed_delta_table;
END;
```
