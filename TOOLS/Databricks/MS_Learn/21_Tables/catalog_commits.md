---
id: "TOOLS/Databricks/MS_Learn/21_Tables/catalog_commits"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/features/catalog-commits"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Catalog commits

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/tables/features/catalog-commits)

<!-- explainer:start -->
> **From Microsoft Learn** - Catalog commits move Delta Lake and Apache Iceberg commit coordination to Unity Catalog on Azure Databricks, enabling multi-table transactions, governed access, and faster metadata access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/features/catalog-commits](https://learn.microsoft.com/en-us/azure/databricks/tables/features/catalog-commits); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Catalog commits shift commit coordination from the file system to Unity Catalog, making the catalog the single source of truth for Delta Lake and Apache Iceberg table state. This enables multi-table transactions, faster query planning, and governed access across all table operations.

Traditional Delta Lake transactions coordinate commits at the individual table level. Each table manages its own transaction log and conflict detection independently. By moving commit coordination to the catalog level, this allows organizations to consistently govern all access to the Lakehouse through Unity Catalog. It also allows Unity Catalog to orchestrate commits across multiple tables within a single transaction boundary while maintaining Delta Lake's ACID guarantees.

## Benefits

Catalog commits provide the following capabilities:

- **Transactions spanning multiple tables**: Run multiple SQL statements across multiple tables as a single atomic commit. All changes succeed together or fail together. See [Transactions](<transactions/_index.md>).

  Important

  Transactions that write to Unity Catalog managed Iceberg tables are in [Private Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To join this preview, submit the [managed Iceberg tables preview enrollment form](https://docs.google.com/forms/d/e/1FAIpQLSeafqJ7ZLlE4BFXivZQwZWAghGC8wD78tH-9nA-VaO1TYcFTw/viewform?usp=header).
- **Governed access**: Reads and writes are coordinated through Unity Catalog, so engines see the latest committed state and governance policies are applied.
- **Faster query planning and writes**: Unity Catalog informs a Delta client of table-level metadata directly when it accesses a table, skipping cloud storage and removing a major source of metadata latency.
- **Enforceable constraints**: Unity Catalog validates or rejects schema and constraint changes, preventing incompatible updates that could break data integrity or downstream workloads.
- **External access**: Safely write to Unity Catalog managed tables from external engines. Unity Catalog coordinates commits to prevent corruption and concurrency conflicts. See [Access Databricks data using external systems](<../06_Data_guides/external_access.md>).

  Important

  This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

## Requirements

- Tables must be Unity Catalog managed tables (Delta or Iceberg), including streaming tables, or materialized views.
- Databricks Runtime 16.4 and above is required to read from, write to, or create managed tables with catalog commits enabled.
- Databricks Runtime 18.0 and above is required to enable or disable catalog commits on existing managed tables.
- Databricks Runtime 17.3 and above is required to read from or write to streaming tables or materialized views with catalog commits enabled.
- In Spark Declarative Pipelines, serverless compute or classic compute with Databricks Runtime 17.3 and above is required to read from, write to, create, or upgrade streaming tables or materialized views with catalog commits enabled.
- Databricks Runtime 18 LTS and above is required to disable catalog commits on existing streaming tables or materialized views.

## Enable catalog commits

Enable catalog commits for new or existing managed tables, streaming tables, and materialized views.

### Enable catalog commits for new managed tables

Use the `delta.feature.catalogManaged` table property when creating a managed table:

```sql
CREATE TABLE sales_data (
  sale_id BIGINT,
  amount DECIMAL(10,2),
  sale_date DATE
)
TBLPROPERTIES ('delta.feature.catalogManaged' = 'supported');
```

### Enable catalog commits for existing managed tables

Use `ALTER TABLE` to add catalog commits to an existing managed table:

```sql
ALTER TABLE sales_data SET TBLPROPERTIES ('delta.feature.catalogManaged' = 'supported');
```

Important

Enabling catalog commits on an existing table synchronizes the table state with the catalog. This operation can take several minutes on tables with high volumes of write operations.

### Enable catalog commits for new or existing streaming tables or materialized views

Add the `delta.feature.catalogManaged` table property to the streaming table or materialized view definition, and then run an update. For an existing object, update its original definition. `ALTER TABLE ... SET TBLPROPERTIES` is not supported.

The following example enables catalog commits for a new or existing streaming table:

```sql
CREATE OR REFRESH STREAMING TABLE streaming_sales_data
TBLPROPERTIES ('delta.feature.catalogManaged' = 'supported')
AS SELECT * FROM STREAM sales_data;
```

For a materialized view, use the same table property in its `CREATE OR REFRESH MATERIALIZED VIEW` definition.

## Check if catalog commits are enabled

To verify whether a table has catalog commits enabled:

```sql
DESCRIBE DETAIL sales_data;
```

If enabled, `catalogManaged` appears in the `tableFeatures` column.

## Turn off catalog commits

Use Databricks Runtime 18.0 and above to turn off catalog commits on an existing managed table.

For an existing streaming table or materialized view, use Databricks Runtime 18 LTS and above.

See [Drop a Delta Lake table feature and downgrade table protocol](<drop_feature.md>).

Warning

Do not cancel upgrade or downgrade operations while executing `ALTER` or `DROP` statements. Interruption might leave the table in a partially upgraded or downgraded state, locking it from all future reads and writes. To revert, run the appropriate command again rather than canceling. Contact Databricks support if the table becomes locked.

## Limitations

- You cannot turn on or turn off catalog commits on existing managed tables using `CREATE OR REPLACE TABLE` or `REPLACE TABLE`. Use `CREATE TABLE` with the `delta.feature.catalogManaged` property to turn it on when creating a managed table, or `ALTER TABLE` to turn it on or turn it off on an existing managed table.
- Catalog commits are not compatible with external data access on streaming tables or materialized views. To use catalog commits, you must first disable external access. See [Enable external data access to streaming tables and materialized views](<../06_Data_guides/external_for_pipelines/_index.md>).

- Tables with catalog commits enabled are shared through [OpenSharing](<../10_Data_sharing/opensharing/_index.md>) using pre-signed URLs instead of cloud tokens.
- Single-user clusters cannot access streaming tables that have catalog commits enabled.

## Additional resources

- [Transactions](<transactions/_index.md>)
- [Transaction modes](<transaction_modes/_index.md>)
- [Table properties reference](<table_properties/_index.md>)
