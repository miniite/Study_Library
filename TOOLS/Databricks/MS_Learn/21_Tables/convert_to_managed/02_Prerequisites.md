---
id: "TOOLS/Databricks/MS_Learn/21_Tables/convert_to_managed/02_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Convert external or foreign Delta Lake tables to Unity Catalog managed tables - Prerequisites

[← Choose the correct command for your source table](<01_Choose_the_correct_command_for_you.md>) · [Downtime and data copy times →](<03_Downtime_and_data_copy_times.md>) · section 2/9 of [Convert external or foreign Delta Lake tables to Unity Catalog managed tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Convert external or foreign Delta Lake tables to Unity Catalog managed tables with minimal downtime in Azure Databricks using `ALTER TABLE SET MANAGED`.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed](https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Prerequisites differ depending on whether you convert an external table or a foreign table.

### External tables

Converting external tables to managed tables has the following prerequisites:

- **Format**: The table must use the Delta Lake format.
- **Runtime**: You must use Databricks Runtime 17.3 LTS or above or Serverless compute to use `SET MANAGED`, `UNSET MANAGED`, or `TRUNCATE UNIFORM HISTORY`.
- **Permissions**: Ownership of the table.
- **Readers and writers**: Azure Databricks readers and writers for your source tables must use Databricks Runtime 15.4 LTS or above. If your readers or writers use 14.3 LTS or below, see [Legacy readers and writers](#legacy-readers-writers).
- **External clients**: External (non-Databricks) clients must support reads to Unity Catalog managed tables. See [Access tables with Delta clients](<../../06_Data_guides/external_access.md#delta-clients>).
  - Use the [Access Insights](https://github.com/databrickslabs/access-insights) dashboard to see whether readers and writers accessing your tables are Databricks Runtime or external non-Databricks.
- **Feature compatibility**: If your table has `minReaderVersion=2`, `minWriterVersion=7`, and `tableFeatures={..., columnMapping}`, the `SET MANAGED` command fails with a `DELTA_TRUNCATED_TRANSACTION_LOG` error. Verify if your table has these properties using `DESCRIBE DETAIL`. See [Delta Lake feature compatibility and protocols](<../feature_compatibility/_index.md>).

After conversion, path-based reads and writes are automatically redirected to the new managed location with slight performance overhead. Databricks recommends migrating all path-based access to name-based access to avoid the performance overhead. See [Path-based redirect](#path-redirect).

Important

To avoid conflicts, cancel any existing `OPTIMIZE` command jobs (liquid clustering, compaction, `ZORDER`) operating on your external table, and do not schedule any jobs while you convert your external tables to managed tables.

### Foreign tables

When converting a foreign table to a managed table, only foreign tables federated using [Hive metastore and Glue Federation](<../../06_Data_guides/hms_federation_concepts/_index.md>) are supported.

Converting foreign tables to managed tables has the following prerequisites:

- **Data format**: The foreign table must use the Delta Lake format. To perform a one-time conversion for Parquet, see [Convert to Delta Lake](https://learn.microsoft.com/en-us/azure/databricks/ingestion/data-migration/convert-to-delta).
- **Runtime**: Databricks Runtime 17.3 or above.
- **Table type**: The Hive metastore (HMS) table type must be an external HMS table. The command fails if the table is a managed HMS table.
- **Permissions**: `OWNER` or `MANAGE` permissions on the table and `CREATE` permission on the `EXTERNAL LOCATION`.

To convert foreign tables to external tables, see [Convert a foreign table to an external Unity Catalog table](<../convert_foreign_external.md>).
