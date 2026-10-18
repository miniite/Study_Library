---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/foreach_watermark_tutorial/07_Extend_the_pattern"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-watermark-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy multiple tables incrementally with a For each task - Extend the pattern

[← Step 6: Run the job and verify](<06_Step_6_Run_the_job_and_verify.md>) · [overview ↑](<_index.md>) · section 7/7 of [Copy multiple tables incrementally with a For each task](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Incrementally copy data from multiple tables using a watermark control table and a For each task in Lakeflow Jobs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-watermark-tutorial](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-watermark-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Each snippet declares the same `catalog` and `schema` variables used in the previous steps. Set them to the values that locate your control table.

**Add a new source table**: Insert a row into the control table. The next job run picks it up automatically, starting with a full load from `1970-01-01`. This snippet assumes you have already added the `active` column from **Pause a table** below, so it sets `active` to `true`. The two extensions can be applied in either order; if you have not added the column yet, drop the last value and its column:

```sql
DECLARE OR REPLACE VARIABLE catalog STRING DEFAULT 'main';
DECLARE OR REPLACE VARIABLE schema  STRING DEFAULT 'example_output';

INSERT INTO IDENTIFIER(catalog || '.' || schema || '.watermarks')
  (source_table, target_table, watermark_column, last_watermark, active)
VALUES
  ('samples.wanderbricks.hosts', catalog || '.' || schema || '.hosts', 'joined_at', '1970-01-01', TRUE);
```

**Pause a table**: Add an `active` column, backfill it to `true` for existing rows, then filter on it in the SQL file task. Delta requires adding the column and setting its value in separate statements:

```sql
DECLARE OR REPLACE VARIABLE catalog STRING DEFAULT 'main';
DECLARE OR REPLACE VARIABLE schema  STRING DEFAULT 'example_output';

ALTER TABLE IDENTIFIER(catalog || '.' || schema || '.watermarks') ADD COLUMN active BOOLEAN;

UPDATE IDENTIFIER(catalog || '.' || schema || '.watermarks') SET active = TRUE;
```

Then add `WHERE active = TRUE` to the `SELECT` in your `read_watermarks.sql` file so the job skips paused tables.

**Backfill a table**: Reset its watermark to re-copy from a specific point:

```sql
DECLARE OR REPLACE VARIABLE catalog STRING DEFAULT 'main';
DECLARE OR REPLACE VARIABLE schema  STRING DEFAULT 'example_output';

UPDATE IDENTIFIER(catalog || '.' || schema || '.watermarks')
SET last_watermark = '2025-01-01'
WHERE source_table = 'samples.wanderbricks.users';
```

## Additional resources

- [Use a `For each` task to run another task in a loop](<../for_each.md>): Full reference for configuring `For each` tasks, including concurrency options
- [Use a control table to drive a `For each` job](<../foreach_sql_lookup_tutorial/_index.md>): Drive a `For each` job from a live config table
- [Upsert into a Delta Lake table using merge](<../merge/_index.md>): Use `MERGE` to upsert rows when source data includes updates
- [The AUTO CDC APIs: Simplify change data capture with pipelines](<../cdc/_index.md>): Use change data capture for sources that track inserts, updates, and deletes
