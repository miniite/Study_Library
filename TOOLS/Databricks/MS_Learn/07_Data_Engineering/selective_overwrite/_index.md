---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/selective_overwrite"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/delta/selective-overwrite"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Selectively overwrite data with Delta Lake

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/delta/selective-overwrite)

<!-- explainer:start -->
> **From Microsoft Learn** - Use dynamic data overwrites, replaceWhere, dynamic partition overwrites for selective overwrites with Delta Lake.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/delta/selective-overwrite](https://learn.microsoft.com/en-us/azure/databricks/delta/selective-overwrite); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Delta Lake has the following distinct options for selective overwrites:

| Option | Use case | Supported compute types | Minimum version |
| --- | --- | --- | --- |
| `REPLACE WHERE` | Atomically overwrite rows that match a predicate. Use for replacements with a fixed matching condition, such as `colA = 5` or `int_col IN (1, 2, 3)`. | All compute types. | SQL in Databricks Runtime 12.2 LTS and above. Python and Scala in Databricks Runtime 9.1 LTS and above. |
| `REPLACE USING` | Dynamic data overwrite. Replaces all rows that match the specified columns, based on equality comparison of the column values, in the provided data set. | All compute types. | SQL in Databricks Runtime 16.3 and above. Python and Scala in Databricks Runtime 18.2 and above. |
| `REPLACE ON` | Dynamic data overwrite by boolean expression. Use for replacements with a complex or NULL-safe matching condition, such as `s.colA <=> t.colA AND s.colB <=> t.colB`. | All compute types. | SQL in Databricks Runtime 17.1 and above. Python and Scala in Databricks Runtime 18.2 and above. |
| `partitionOverwriteMode` | Legacy dynamic partition overwrite, which overwrites all the existing data in each partition for which the write will commit new data. Not recommended for new workloads. | SQL supports classic compute only. Python and Scala supports all compute types. | SQL, Python, and Scala in Databricks Runtime 11.3 LTS and above. |

For most use cases, Databricks recommends using `REPLACE USING` or `REPLACE WHERE`. Use `REPLACE ON` only if your use case requires complex or NULL-safe matching conditions.

For detail on each option's replacement behavior, see [`INSERT`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-dml-insert-into). For a complete list of `DataFrameWriter` Delta Lake options, see [Delta Lake and Apache Iceberg](<../../22_Apache_Spark/api_options/_index.md>).

In Scala and Python, `replaceOn` and `replaceUsing` can't be used in combination with `replaceWhere`, `partitionOverwriteMode`, or `overwriteSchema`.

For empty source queries, both `REPLACE USING` and `REPLACE ON` do not delete data, however, `REPLACE WHERE` might delete data.

Important

If data has been accidentally overwritten, you can use [restore](<../../21_Tables/history/_index.md>) to undo the change.

## Sections (read in order)

1. [`REPLACE WHERE`](<01_REPLACE_WHERE.md>)
2. [Dynamic data overwrites](<02_Dynamic_data_overwrites.md>)
3. [Dynamic partition overwrites with `partitionOverwriteMode` (legacy)](<03_Dynamic_partition_overwrites_with.md>)
