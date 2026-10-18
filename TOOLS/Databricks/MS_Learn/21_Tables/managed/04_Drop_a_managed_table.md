---
id: "TOOLS/Databricks/MS_Learn/21_Tables/managed/04_Drop_a_managed_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/managed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog managed tables for Delta Lake and Apache Iceberg - Drop a managed table

[← Create a managed table](<03_Create_a_managed_table.md>) · [overview ↑](<_index.md>) · section 4/4 of [Unity Catalog managed tables for Delta Lake and Apache Iceberg](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Unity Catalog managed tables are the default table type in Azure Databricks, with automatic storage optimization, maintenance, and governed access for Delta Lake and Apache Iceberg clients.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/managed](https://learn.microsoft.com/en-us/azure/databricks/tables/managed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To drop a managed table, you must have:

- `MANAGE` on the table or you must be the table owner.
- `USE SCHEMA` on the table's parent schema.
- `USE CATALOG` on the table's parent catalog.

To drop a managed table, run the following command:

### SQL

```sql
DROP TABLE IF EXISTS catalog_name.schema_name.table_name;
```

### Python

```python
spark.sql("DROP TABLE IF EXISTS catalog_name.schema_name.table_name")
```

Alternatively, in Databricks Runtime 18.2 and above, use `spark.catalog.dropTable()`:

```python
spark.catalog.dropTable("catalog_name.schema_name.table_name", ifExists=True)
```

Unity Catalog supports the [UNDROP TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-undrop-table) command to recover accidentally dropped managed tables. By default, tables are recoverable for 7 days after being dropped. After the recovery period ends, an asynchronous purge process deletes the underlying data files from your cloud tenant.

### Configure the recovery period

Important

Configurable recovery period is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

You can configure how long dropped managed tables remain recoverable at the catalog or schema level. If recovery periods are set at both levels, the schema-level setting takes precedence for tables in that schema.

To configure the recovery period, you must have `MANAGE` privilege or ownership on the catalog or schema. This setting only applies to tables dropped after it is configured. It doesn't affect tables that were already dropped.

The recovery period can be 0 hours, which disables recovery, or 7 to 30 days. A longer period protects against accidental drops of critical data, while a shorter period deletes dropped data faster to save storage costs in ETL pipelines that frequently create and drop tables. When set to 0, dropped tables can't be recovered with `UNDROP`. An asynchronous purge process deletes the data files from cloud storage after the drop.

To set the recovery period, use `ALTER CATALOG` or `ALTER SCHEMA` with the `RETAIN DROPPED TO` clause:

#### SQL

```sql
-- Set a 30-day recovery period on a catalog
ALTER CATALOG my_catalog RETAIN DROPPED TO 30 DAYS;

-- Set a 7-day recovery period on a schema (overrides the catalog setting)
ALTER SCHEMA my_catalog.my_schema RETAIN DROPPED TO 7 DAYS;
```

#### Python

```python
spark.sql("ALTER CATALOG my_catalog RETAIN DROPPED TO 30 DAYS")
spark.sql("ALTER SCHEMA my_catalog.my_schema RETAIN DROPPED TO 7 DAYS")
```

You can also set the recovery period when creating a catalog or schema with the `RETAIN DROPPED FOR` clause:

#### SQL

```sql
CREATE CATALOG my_catalog RETAIN DROPPED FOR 30 DAYS;
CREATE SCHEMA my_catalog.my_schema RETAIN DROPPED FOR 7 DAYS;
```

#### Python

```python
spark.sql("CREATE CATALOG my_catalog RETAIN DROPPED FOR 30 DAYS")
spark.sql("CREATE SCHEMA my_catalog.my_schema RETAIN DROPPED FOR 7 DAYS")
```

To check the current recovery period, run `DESCRIBE EXTENDED`. The output includes a `Recovery Period Hours` row:

#### SQL

```sql
DESCRIBE CATALOG EXTENDED my_catalog;
DESCRIBE SCHEMA EXTENDED my_catalog.my_schema;
```

#### Python

```python
spark.sql("DESCRIBE CATALOG EXTENDED my_catalog").show()
spark.sql("DESCRIBE SCHEMA EXTENDED my_catalog.my_schema").show()
```
