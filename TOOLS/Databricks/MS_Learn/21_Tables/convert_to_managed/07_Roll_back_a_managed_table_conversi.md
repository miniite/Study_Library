---
id: "TOOLS/Databricks/MS_Learn/21_Tables/convert_to_managed/07_Roll_back_a_managed_table_conversi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Convert external or foreign Delta Lake tables to Unity Catalog managed tables - Roll back a managed table conversion

[← Troubleshooting conversion failures](<06_Troubleshooting_conversion_failure.md>) · [Advanced topics →](<08_Advanced_topics.md>) · section 7/9 of [Convert external or foreign Delta Lake tables to Unity Catalog managed tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - Convert external or foreign Delta Lake tables to Unity Catalog managed tables with minimal downtime in Azure Databricks using `ALTER TABLE SET MANAGED`.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed](https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Roll back commands require Serverless compute or Databricks Runtime 17.3 LTS and above.

### External table

After converting an external table to a managed table, you can roll back within 14 days by using the `UNSET MANAGED` command. This updates the table metadata to point back to the original external location. Databricks preserves all writes made to the managed location after conversion.

To roll back to an external table, run the following command:

```sql
ALTER TABLE catalog.schema.my_managed_table UNSET MANAGED;
```

Keep the following information in mind:

- If the rollback command is interrupted or fails, rerun it to retry.
- You must restart your streaming jobs after rolling back, similar to conversion.
- Commits made to the managed location between conversion and rollback allow time travel by version, but not by timestamp.
- Seven days after rollback, Azure Databricks automatically deletes data in the managed location.

### Foreign table: `MOVE`

Warning

You MUST run `UNSET MANAGED` before dropping the managed table. Dropping the table without running `UNSET MANAGED` first might result in data loss or inconsistencies.

You can roll back the table migration and regain access to the source table in the external catalog, by using the `UNSET MANAGED` command. Roll back requires two steps: first you must roll back the table to an external table, then drop the external table to re-federate the table as a foreign table.

1. To roll back to an external table, run the following command:

```sql
ALTER TABLE catalog.schema.my_managed_table UNSET MANAGED
```

1. To re-federate the table to a foreign table, drop the external table with the following command:

```sql
DROP TABLE catalog.schema.my_managed_table
```

The foreign table is available after the next catalog sync.

Keep the following information in mind:

- For commits that you made to the external location between conversion and rollback, you can time travel by version but not by timestamp.
- Seven days after rollback, Databricks deletes data in the managed location.

### Foreign table: `COPY`

To roll back the table migration, you don't need to run the `UNSET MANAGED` command because the source table in the external catalog was not modified. Drop the managed table and Databricks re-federates it as a foreign table after the next catalog sync.

### Verify rollback

Verify rollbacks differently for external and foreign tables.

#### External tables

To verify that your managed table rolled back to an external table successfully, check whether the table `Type` is `EXTERNAL`. You can do either of the following:

- Open a new tab and go to the Catalog Explorer. In the **Details** tab, under **About this table**, the table **Type** displays as **External**.
- Check the table `Type` by running the following SQL command:

  ```sql
  DESCRIBE EXTENDED catalog_name.schema_name.table_name
  ```

  To check multiple tables at once or script the check, query `information_schema.tables` instead:

  ```sql
  SELECT table_type FROM system.information_schema.tables
  WHERE table_catalog = 'catalog_name' AND table_schema = 'schema_name' AND table_name = 'table_name';
  ```

#### Foreign tables

To verify that your managed table rolled back to a foreign table successfully, check whether the table `Type` is `FOREIGN`. You can do either of the following:

- Open a new tab and go to the Catalog Explorer. In the **Details** tab, under **About this table**, the table **Type** displays as **Foreign**.
- Check the table type by running the following SQL command:

  ```sql
  SELECT table_type FROM system.information_schema.tables
  WHERE table_catalog = 'catalog_name' AND table_schema = 'schema_name' AND table_name = 'table_name';
  ```

  The `table_type` column displays as `FOREIGN`.

Note

Don't use `DESCRIBE EXTENDED` to verify foreign table conversions or rollbacks. Federation uses `hive_metastore` catalog behavior for this command, so it shows the table `Type` as `EXTERNAL`, regardless of the table's actual state.
