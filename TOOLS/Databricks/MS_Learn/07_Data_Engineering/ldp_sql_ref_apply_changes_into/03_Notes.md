---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/ldp_sql_ref_apply_changes_into/03_Notes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-apply-changes-into"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AUTO CDC INTO (pipelines) - Notes

[← Parameters](<02_Parameters.md>) · [overview ↑](<_index.md>) · section 3/3 of [AUTO CDC INTO (pipelines)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Read changes from a CDC source and apply them to a streaming table in Lakeflow pipelines SQL with the `AUTO CDC ... INTO` statement.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-apply-changes-into](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-apply-changes-into); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For SCD Type 1 targets in triggered pipelines, one or more SQL `AUTO CDC` flows can share a target with one `AUTO CDC FROM SNAPSHOT` flow defined in Python or SQL. The following requirements apply:

- Give each `AUTO CDC` flow a unique flow name.
- Use the same number of keys in the same order for all flows. Snapshot-flow key names are compared case-insensitively with `AUTO CDC` key names. Multiple `AUTO CDC` flows must use identical key names and casing.
- Use exactly the same data type for `SEQUENCE BY` and the snapshot version.
- Do not define expectations on the `AUTO CDC FROM SNAPSHOT` flow.
- Do not specify `IGNORE NULL UPDATES` or its column-list variants.
- If you add an `AUTO CDC` flow to an existing `AUTO CDC FROM SNAPSHOT` target, the target must not contain user columns whose names conflict with reserved `AUTO CDC` system columns.
- Do not use this pattern for SCD Type 2 or bitemporal targets.

For an example, see [Add a backfill to an AUTO CDC SCD Type 1 table](<../flows_backfill/_index.md>).

## Examples

```sql
-- Create a streaming table, then use AUTO CDC to populate it:
CREATE OR REFRESH STREAMING TABLE target;

CREATE FLOW flow
AS AUTO CDC INTO
  target
FROM stream(cdc_data.users)
  KEYS (userId)
  APPLY AS DELETE WHEN operation = "DELETE"
  SEQUENCE BY sequenceNum
  COLUMNS * EXCEPT (operation, sequenceNum)
  STORED AS SCD TYPE 2
  TRACK HISTORY ON * EXCEPT (city);
```
