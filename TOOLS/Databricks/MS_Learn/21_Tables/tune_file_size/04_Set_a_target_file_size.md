---
id: "TOOLS/Databricks/MS_Learn/21_Tables/tune_file_size/04_Set_a_target_file_size"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/tune-file-size"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Control data file size - Set a target file size

[← Optimized writes](<03_Optimized_writes.md>) · [Autotune file size based on table size →](<05_Autotune_file_size_based_on_table.md>) · section 4/6 of [Control data file size](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Configure target file size for Delta Lake and Apache Iceberg tables on Azure Databricks using auto compaction, optimized writes, or manual tuning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/tune-file-size](https://learn.microsoft.com/en-us/azure/databricks/tables/tune-file-size); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To tune the size of files in your table, set the [table property](<../table_properties/_index.md>) `targetFileSize` to the desired size. When set, all data layout optimization operations make a best-effort attempt to generate files of the specified size, including [optimize](<../optimize.md>), [liquid clustering](<../clustering/_index.md>), [auto compaction](#auto-compact), and [optimized writes](#optimized-writes).

Note

When using Unity Catalog managed tables and SQL warehouses or Databricks Runtime 11.3 LTS and above, only `OPTIMIZE` commands respect the `targetFileSize` setting.

| Property | Description |
| --- | --- |
| `delta.targetFileSize` (Delta) `iceberg.targetFileSize` (Iceberg) | **Type**: Size in bytes or higher units. **Description**: The target file size. For example, `104857600` (bytes) or `100mb`. **Default value**: None |

For existing tables, you can set and unset properties using the SQL command [ALTER TABLE SET TBL PROPERTIES](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-table). You can also set these properties automatically when creating new tables using Spark session configurations. See [Table properties reference](<../table_properties/_index.md>) for details.
