---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/cdc_advanced/01_Add_change_or_delete_data_in_a_tar"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc-advanced"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Advanced AUTO CDC topics - Add, change, or delete data in a target streaming table

[← overview](<_index.md>) · [Read a change data feed from an AUTO CDC target table →](<02_Read_a_change_data_feed_from_an_AU.md>) · section 1/6 of [Advanced AUTO CDC topics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Advanced AUTO CDC topics in Lakeflow pipelines, including editing and reading CDC-produced data, and understanding advanced configuration options.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc-advanced](https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc-advanced); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If your pipeline publishes tables to Unity Catalog, you can use [data manipulation language](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/#dml-statements) (DML) statements, including insert, update, delete, and merge statements, to modify the target streaming tables created by `AUTO CDC ... INTO` statements.

Note

- DML statements that modify the table schema of a streaming table are not supported. Ensure that your DML statements do not attempt to evolve the table schema.
- DML statements that update a streaming table can be run only in a shared Unity Catalog cluster or a SQL warehouse using Databricks Runtime 13.3 LTS and above.
- Because streaming requires append-only data sources, if your processing requires streaming from a source streaming table with changes (for example, by DML statements), set the [skipChangeCommits flag](<../load/_index.md>) when reading the source streaming table. When `skipChangeCommits` is set, transactions that delete or modify records on the source table are ignored. If your processing does not require a streaming table, you can use a materialized view (which does not have the append-only restriction) as the target table.

Because the pipeline uses a specified `SEQUENCE BY` column and propagates appropriate sequencing values to the `__START_AT` and `__END_AT` columns of the target table (for SCD Type 2), you must ensure that DML statements use valid values for these columns to maintain the proper ordering of records. See [How AUTO CDC works](<../cdc/_index.md>).

For more information about using DML statements with streaming tables, see [Add, change, or delete data in a streaming table](<../unity_catalog/_index.md>).

The following example inserts an active record with a start sequence of 5:

```sql
INSERT INTO my_streaming_table (id, name, __START_AT, __END_AT) VALUES (123, 'John Doe', 5, NULL);
```

Tip

If you need to rename the `__START_AT` and `__END_AT` columns in your SCD Type 2 target table (for example, to match downstream schema requirements), create a view over the target table:

```sql
CREATE VIEW my_employees_view AS
SELECT
  *,
  __START_AT AS valid_from,
  __END_AT AS valid_to
FROM my_scd2_target_table;
```
