---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/cdc_advanced/04_Apply_partial_updates"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc-advanced"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Advanced AUTO CDC topics - Apply partial updates

[← Read a change data feed from a materialized view](<03_Read_a_change_data_feed_from_a_mat.md>) · [Bitemporal AUTO CDC →](<05_Bitemporal_AUTO_CDC.md>) · section 4/6 of [Advanced AUTO CDC topics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Advanced AUTO CDC topics in Lakeflow pipelines, including editing and reading CDC-produced data, and understanding advanced configuration options.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc-advanced](https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc-advanced); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a source sends only the columns that changed, `AUTO CDC` must distinguish between a column that is absent from a change record, which should leave the target value unchanged, and a column that is explicitly set to `null`, which should overwrite the target value with `null`. By default, `IGNORE NULL UPDATES` treats every `null` as a "do not update" marker, so it cannot apply an explicit `null`. To resolve this ambiguity, choose one of the following three methods:

| Method | When to use | Behavior |
| --- | --- | --- |
| `IGNORE NULL UPDATES ON columnList` | A small, fixed set of columns should ignore `null` values, while all other columns apply explicit `null` values. | The listed columns keep their existing target value when the incoming value is `null`. All other columns apply explicit `null` values. |
| `IGNORE NULL UPDATES ON * EXCEPT (exceptColumnList)` | Most columns should ignore `null` values, and only a few should apply explicit `null` values. | The listed columns apply explicit `null` values. All other columns keep their existing target value when the incoming value is `null`. |
| `COLUMNS TO UPDATE` | Each change record updates a different set of columns, or the set of updatable columns changes over time. | A source column names the columns to update for each change record. The listed columns are written from the source, including explicit `null` values. Columns that are not listed keep their existing target value. |

`COLUMNS TO UPDATE` cannot be combined with `IGNORE NULL UPDATES`, and is not supported for bitemporal tables.

As a rule of thumb, choose `COLUMNS TO UPDATE` when the producer knows which columns changed in each record and can carry that information in a source column, such as when multiple producers write to the same source or the set of updatable columns grows over time. Choose `IGNORE NULL UPDATES ON` when the pipeline owner knows the fixed set of updatable columns in advance and prefers to control them in pipeline code.

The following example uses a source column named `columnsToUpdate` to control which columns each change record updates, including columns set explicitly to `null`:

### Python

```python
from pyspark import pipelines as dp

dp.create_streaming_table("target")

dp.create_auto_cdc_flow(
  target = "target",
  source = "cdc_source",
  keys = ["id"],
  sequence_by = "sequenceNum",
  stored_as_scd_type = 1,
  columns_to_update = "columnsToUpdate"
)
```

### SQL

```sql
CREATE OR REFRESH STREAMING TABLE target;

CREATE FLOW apply_cdc AS AUTO CDC INTO
  target
FROM
  stream(cdc_source)
KEYS
  (id)
SEQUENCE BY
  sequenceNum
STORED AS
  SCD TYPE 1
COLUMNS TO UPDATE
  columnsToUpdate;
```

For the full parameter reference, see [AUTO CDC INTO (pipelines)](<../ldp_sql_ref_apply_changes_into/_index.md>) and [create\_auto\_cdc\_flow](<../ldp_python_ref_apply_changes/_index.md>).
