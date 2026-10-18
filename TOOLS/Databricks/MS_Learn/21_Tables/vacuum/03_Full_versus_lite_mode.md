---
id: "TOOLS/Databricks/MS_Learn/21_Tables/vacuum/03_Full_versus_lite_mode"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/operations/vacuum"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Remove unused data files with vacuum - Full versus lite mode

[← Example syntax for vacuum](<02_Example_syntax_for_vacuum.md>) · [Purge metadata-only deletes to force data rewrite →](<04_Purge_metadata_only_deletes_to_for.md>) · section 3/7 of [Remove unused data files with vacuum](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - `VACUUM` removes data files no longer referenced by a Delta Lake or Apache Iceberg table, reducing storage costs and ensuring deleted records are permanently purged. Predictive optimization runs `VACUUM` automatically for Unity Catalog managed tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/operations/vacuum](https://learn.microsoft.com/en-us/azure/databricks/tables/operations/vacuum); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in Public Preview in Databricks Runtime 16.4 LTS and above.

To improve performance and reduce costs by avoiding listing all files in the table directory, specify the `LITE` keyword in your vacuum statement to trigger an alternative mode of `VACUUM`. This is useful for large tables that require frequent `VACUUM` operations.

`LITE` mode uses the transaction log to identify data files that are no longer within the `VACUUM` retention threshold and removes these data files from the table.

Note

Running `VACUUM` in `LITE` mode will not delete any files that are not referenced in the transaction log. For example, files that were created by an aborted transaction.

Use the following syntax to `VACUUM` in `LITE` mode:

```sql
VACUUM table_name LITE
```

`FULL` mode is the default for vacuum. You can explicitly run full mode with the following command:

```sql
VACUUM table_name FULL
```

See [VACUUM](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-vacuum).

### Requirements

`LITE` mode has the following requirement:

- You must have run at least one successful `VACUUM` operation within the configured transaction log retention threshold (30 days by default).

If this requirement isn't met, when you try to run `VACUUM` in `LITE` mode, the following error message displays. To continue, you must run `VACUUM` in `FULL` mode.

```
VACUUM <tableName> LITE cannot delete all eligible files as some files are not referenced by the log. Please run VACUUM FULL.
```
