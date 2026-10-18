---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/merge"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/delta/merge"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Upsert into a Delta Lake table using merge

**Learn page, split into 7 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/delta/merge)

<!-- explainer:start -->
> **From Microsoft Learn** - Upsert data into a Delta Lake table using merge on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/delta/merge](https://learn.microsoft.com/en-us/azure/databricks/delta/merge); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can upsert data from a source table, view, or DataFrame into a target Delta Lake table by using the `MERGE` SQL operation. Delta Lake supports inserts, updates, and deletes in `MERGE`, and it supports extended syntax beyond the SQL standards to facilitate advanced use cases.

Suppose you have a source table named `people10mupdates` or a source path at `/tmp/delta/people-10m-updates` that contains new data for a target table named `people10m` or a target path at `/tmp/delta/people-10m`. Some of these new records may already be present in the target data. To merge the new data, you want to update rows where the person's `id` is already present and insert the new rows where no matching `id` is present.

To create the target and source tables so you can run this example, run the following. The source shares one `id` with the target, which the merge updates, and adds one new `id`, which the merge inserts:

```sql
CREATE OR REPLACE TABLE main.default.people10m (
  id INT, firstName STRING, middleName STRING, lastName STRING,
  gender STRING, birthDate TIMESTAMP, ssn STRING, salary INT
);
INSERT INTO main.default.people10m VALUES
  (1, 'Angela', 'Marie', 'Vasquez', 'F', TIMESTAMP '1980-05-12', '111-11-1111', 72000),
  (2, 'Brian', 'Lee', 'Chen', 'M', TIMESTAMP '1975-09-30', '222-22-2222', 88000),
  (3, 'Carla', '', 'Nguyen', 'F', TIMESTAMP '1990-01-22', '333-33-3333', 65000);

CREATE OR REPLACE TABLE main.default.people10mupdates (
  id INT, firstName STRING, middleName STRING, lastName STRING,
  gender STRING, birthDate TIMESTAMP, ssn STRING, salary INT
);
INSERT INTO main.default.people10mupdates VALUES
  (2, 'Brian', 'Lee', 'Chen', 'M', TIMESTAMP '1975-09-30', '222-22-2222', 95000),
  (4, 'Dana', 'Rae', 'Okafor', 'F', TIMESTAMP '1988-11-03', '444-44-4444', 70000);
```

Run the following query to merge the new data:

## Sections (read in order)

1. [SQL](<01_SQL.md>)
2. [Python](<02_Python.md>)
3. [Scala](<03_Scala.md>)
4. [Modify all unmatched rows using merge](<04_Modify_all_unmatched_rows_using_me.md>)
5. [Merge operation semantics](<05_Merge_operation_semantics.md>)
6. [Data deduplication when writing into Delta Lake tables](<06_Data_deduplication_when_writing_in.md>)
7. [Incrementally sync Delta Lake table with source](<07_Incrementally_sync_Delta_Lake_tabl.md>)
