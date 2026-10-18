---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/foreach_sql_lookup_tutorial/06_Extend_the_pattern"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-sql-lookup-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use a control table to drive a For each job - Extend the pattern

[← Step 4: Create and configure the job](<05_Step_4_Create_and_configure_the_jo.md>) · [overview ↑](<_index.md>) · section 6/6 of [Use a control table to drive a For each job](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Scale data ingestion across hundreds of sources using a metadata-driven control table with SQL and For each tasks in Lakeflow Jobs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-sql-lookup-tutorial](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-sql-lookup-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To add a segment to the analysis, insert a row into the control table:

```sql
INSERT INTO <catalog-name>.config.property_segments VALUES ('Historical Place', 100);
```

The next job run includes the new segment, with no job configuration changes or notebook edits.

This same pattern works for any case where you want data to drive iteration:

- **Per-customer processing**: One row per customer ID. The nested task applies customer-specific transformations or delivers to customer-specific destinations.
- **Table ingestion**: One row per source table name. The nested task reads and ingests each table.
- **Backfill processing**: One row per date partition. The nested task reprocesses historical data for that partition.
- **Feature flag-driven execution**: One row per enabled feature or experiment. The nested task activates the corresponding logic.

To stop processing a row without deleting it, add your own column to the control table (such as an `active` flag) and filter on it in the SQL lookup task. This is an ordinary column that you define and populate; the `For each` task has no built-in concept of it. First add the column, then set the existing rows to `TRUE`:

```sql
ALTER TABLE <catalog-name>.config.property_segments ADD COLUMN active BOOLEAN;
UPDATE <catalog-name>.config.property_segments SET active = TRUE;
```

Then filter on it in the `read_segments` query so only active rows drive iteration:

```sql
SELECT property_type, min_price FROM <catalog-name>.config.property_segments WHERE active = TRUE;
```

## Additional resources

- [Use a `For each` task to run another task in a loop](<../for_each.md>): Full reference for configuring `For each` tasks, including parameter types and concurrency options
- [Use a lookup table for large parameter arrays in a `For each` task](<../for_each_lookup_example.md>): How to handle large parameter arrays that exceed the 48 KB task value limit
- [Access parameter values from a task](<../parameter_use.md>): All methods for accessing parameter values in notebooks, Python scripts, and SQL tasks
- [Wanderbricks dataset](<../../06_Data_guides/wanderbricks_dataset.md>): The sample dataset used in this tutorial
