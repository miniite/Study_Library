---
id: "TOOLS/Databricks/MS_Learn/21_Tables/vacuum/02_Example_syntax_for_vacuum"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/operations/vacuum"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Remove unused data files with vacuum - Example syntax for vacuum

[← Caveats for vacuum](<01_Caveats_for_vacuum.md>) · [Full versus lite mode →](<03_Full_versus_lite_mode.md>) · section 2/7 of [Remove unused data files with vacuum](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - `VACUUM` removes data files no longer referenced by a Delta Lake or Apache Iceberg table, reducing storage costs and ensuring deleted records are permanently purged. Predictive optimization runs `VACUUM` automatically for Unity Catalog managed tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/operations/vacuum](https://learn.microsoft.com/en-us/azure/databricks/tables/operations/vacuum); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To remove files no longer required by versions older than the default retention period, run `VACUUM` without additional configurations:

```sql
VACUUM table_name
```

To preview the list of files to be deleted without removing them, run `VACUUM` with `DRY RUN`:

```sql
VACUUM table_name DRY RUN
```

For Spark SQL syntax details, see [VACUUM](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-vacuum).

For Scala, Java, and Python syntax details, see the [Delta Lake API documentation](<../delta/_index.md>).

Note

In Databricks Runtime 18.0 and above, use the `deletedFileRetentionDuration` table property to control retention. For Unity Catalog managed tables, this applies to Databricks Runtime 13.3 LTS and above.

See [Configure data retention for time travel queries](<../history/_index.md>).
