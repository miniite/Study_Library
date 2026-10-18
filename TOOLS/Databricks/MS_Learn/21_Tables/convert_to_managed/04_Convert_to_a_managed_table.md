---
id: "TOOLS/Databricks/MS_Learn/21_Tables/convert_to_managed/04_Convert_to_a_managed_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Convert external or foreign Delta Lake tables to Unity Catalog managed tables - Convert to a managed table

[← Downtime and data copy times](<03_Downtime_and_data_copy_times.md>) · [Path-based redirect →](<05_Path_based_redirect.md>) · section 4/9 of [Convert external or foreign Delta Lake tables to Unity Catalog managed tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - Convert external or foreign Delta Lake tables to Unity Catalog managed tables with minimal downtime in Azure Databricks using `ALTER TABLE SET MANAGED`.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed](https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Convert an external table using Catalog Explorer or SQL, or convert a foreign table using SQL.

### External tables using the Catalog Explorer (Beta)

Important

Converting external to managed tables using Catalog Explorer is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Using Catalog Explorer, you can convert one or more external tables in a schema at a time.

1. Go to the table or schema you want to convert in Catalog Explorer.
2. Under **About this table** (table detail page) or **About this schema** (schema detail page), click **Explore optimizations**.

   ![The About this table panel on a table's Overview page in Catalog Explorer, showing the Explore optimizations button below the table properties](<../../_media/convert_external_managed_about_this_tabl_1cb8b1.png>)
3. In the **Why migrate to Unity Catalog managed tables?** dialog, click **Continue**.

   ![The Why migrate to Unity Catalog managed tables dialog with the Continue button](<../../_media/convert_external_managed_dialog_3b36cc_cc677c.png>)
4. Select the external tables you want to convert. If you opened the dialog from a table detail page, Catalog Explorer pre-selects your table. Use the search bar to find additional tables. Managed tables are not selectable.

   ![Table selection page showing a pre-selected external table and an unavailable managed table](<../../_media/convert_external_managed_table_selection_1b878f.png>)
5. Click **Create conversion notebook**.
6. Optionally, enter a name for the notebook. By default, this saves the notebook to your home folder. Click **Browse** to save it to a different location.

   ![The Create conversion notebook dialog showing the name field and Browse option](<../../_media/convert_external_managed_create_notebook_4f071e.png>)
7. In the notebook, review the best practices and verify that you meet all [prerequisites](#prerequisites).
8. Run the **SET MANAGED Queries** cell.

After the cell runs, the table type displays as **MANAGED** instead of **EXTERNAL** in Catalog Explorer. Refresh the page if the status doesn't update immediately.

### External tables using SQL

To convert an external table, use `SET MANAGED` without a `MOVE` or `COPY` option. Those options apply only to foreign tables. See [Choose the correct command for your source table](#which-command).

Depending on whether your external table has [Apache Iceberg reads](<../iceberg_reads/_index.md>) enabled, run one of the following commands. To verify if your table has Iceberg reads enabled, see [Verify that Iceberg reads are enabled](<../iceberg_reads/_index.md>).

- For Unity Catalog external tables without Iceberg reads enabled, run the following command:

  ```sql
  ALTER TABLE catalog.schema.my_external_table SET MANAGED;
  ```

  After conversion, you can enable Iceberg reads on your managed table without compatibility concerns.
- For Unity Catalog external tables with Iceberg reads already enabled, run the following command:

  ```sql
  ALTER TABLE catalog.schema.my_external_table SET MANAGED TRUNCATE UNIFORM HISTORY;
  ```

  Include `TRUNCATE UNIFORM HISTORY` to maintain optimal table performance and compatibility. `TRUNCATE UNIFORM HISTORY` truncates UniForm Iceberg history only and doesn't remove Delta history. This command results in a short read and write downtime for Iceberg after the truncation.

After table conversion, existing read and write streams fail. Restart streams with the same configurations to automatically use path-based redirect. Verify that your readers and writers work with the managed table. See [Streaming behavior](#redirect-streams).

Predictive optimization is automatically enabled after conversion unless you manually turned it off. See [Verify whether predictive optimization is enabled](<../predictive_optimization/_index.md>).

Azure Databricks retains the data in your Unity Catalog external location for 14 days to allow rollback. See [Roll back a managed table conversion](#rollback). After 14 days, with predictive optimization enabled, Azure Databricks automatically deletes this data to reclaim storage and save costs. If you turn off predictive optimization, run `VACUUM` (requires Databricks Runtime 17.3 LTS or above or Serverless compute) on the newly converted managed table after 14 days to reclaim the storage yourself.

```sql
VACUUM my_converted_table
```

Note

Even with predictive optimization enabled, data in your Unity Catalog external location might not be deleted after 14 days. For example, this can occur when the managed table is infrequently used or small. If the previous data remains, run `VACUUM` manually to remove it.

Azure Databricks deletes only the data in the external location. The Delta transaction log and reference to the table in Unity Catalog are kept.

### Foreign tables using SQL

To convert your Unity Catalog foreign table to be Unity Catalog managed, run the following command. Unlike external table conversions, a foreign table conversion requires you to specify either `MOVE` or `COPY`. If you omit both, the command fails with `DELTA_ALTER_TABLE_SET_MANAGED_COPY_OR_MOVE_REQUIRED`.

```sql
ALTER TABLE source_table SET MANAGED {MOVE | COPY}
```

- **source\_table**

  An existing foreign table federated in Unity Catalog.
- **`MOVE`**

  Converts the table to managed and disables access to the source table in the external catalog.

  - Access through the external catalog or path-based access fails after you convert the table. All readers and writers to the table must use the Unity Catalog namespace for access. For example:

    ```sql
    SELECT * FROM catalog_name.schema_name.table_name;
    ```
  - Path-based access is not supported and fails after you convert the table. For example:

    ```sql
    SELECT * FROM delta.`protocol://path/to/table`;
    ```
  - The reader/writer version and client-compatibility requirements are the same as described in [Prerequisites](#prerequisites) and [Legacy readers and writers](#legacy-readers-writers).
  - Predictive optimization is set to `INHERIT` unless you manually configured it. To check whether predictive optimization is enabled, see [Verify whether predictive optimization is enabled](<../predictive_optimization/_index.md>).
- **`COPY`**

  Converts the table to managed without modifying or disabling access to the source table in the external catalog.

  - During conversion to managed, the conversion process copies data from the source table into the managed storage location defined for the foreign table, creating two separate copies: the new managed table and the source table in the external catalog.
  - Unlike `MOVE` where reads and writes fail, when using `COPY`, you are responsible for properly disabling reads and writes to the source table in the external catalog and ensuring that workloads have migrated to the new catalog.

Consider the following:

- After table conversion, you must restart any streaming jobs (read or write) using the foreign table and verify that your readers and writers work with the managed table.
- Before conversion, if you drop the source table in the external catalog, Unity Catalog also drops the foreign table. After you convert the table to managed, dropping the source table in the external catalog does not affect the Unity Catalog managed table.
- If the command is interrupted while copying data, restart it. The command resumes from where it left off.
- For foreign table conversions, Databricks sets predictive optimization on the converted table to `INHERIT` rather than automatically enabling it. To check whether predictive optimization is enabled, see [Verify whether predictive optimization is enabled](<../predictive_optimization/_index.md>).

Warning

Databricks recommends that you avoid running multiple `SET MANAGED` commands concurrently on the same table, which can lead to an inconsistent table state.

### Verify conversion

To verify that your table converted to a managed table successfully, check whether the table `Type` is `MANAGED`. You can do either of the following:

- Open a new tab and go to the Catalog Explorer. In the **Details** tab, under **About this table**, the table **Type** displays as **Managed**.
- Check the table `Type` by running the following SQL command:

  ```sql
  DESCRIBE EXTENDED catalog_name.schema_name.table_name
  ```

  To check multiple tables at once or script the check, query `information_schema.tables` instead:

  ```sql
  SELECT table_type FROM system.information_schema.tables
  WHERE table_catalog = 'catalog_name' AND table_schema = 'schema_name' AND table_name = 'table_name';
  ```

### Legacy readers and writers

Databricks recommends upgrading all readers and writers to Databricks Runtime 15.4 LTS or above to use the full capabilities of `SET MANAGED`, including table history retention.

You can still use `SET MANAGED` if you have readers or writers on Databricks Runtime 15.3 or below. However, after converting to a managed table, you can time travel to historical commits only by version, and not by timestamp.

If you roll back to an external table within 14 days, time travel to historical commits made before conversion is re-enabled. Time travel using timestamps isn't supported for commits made to the converted managed table between conversion and rollback. See [Roll back a managed table conversion](#rollback).

Writing to a table after conversion with Databricks Runtime 15.3 or below requires dropping the `inCommitTimestamp` feature:

```sql
ALTER TABLE <table_name> DROP FEATURE inCommitTimestamp;
```
