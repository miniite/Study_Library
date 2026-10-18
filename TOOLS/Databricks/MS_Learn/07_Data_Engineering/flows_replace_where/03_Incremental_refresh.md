---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/flows_replace_where/03_Incremental_refresh"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-replace-where"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Batch processing with REPLACE WHERE flows - Incremental refresh

[← Backfill historical data](<02_Backfill_historical_data.md>) · [Examples →](<04_Examples.md>) · section 3/4 of [Batch processing with REPLACE WHERE flows](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Use REPLACE WHERE flows in Lakeflow pipelines to recompute and overwrite a specific subset of a table in a batch operation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-replace-where](https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-replace-where); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

REPLACE WHERE flows use incremental refresh when possible, reprocessing only the source data that has changed since the last refresh rather than recomputing the entire replace window. Incremental refresh requires serverless compute.

### When incremental refresh applies

All of the following must be true:

- **The pipeline runs on serverless compute.**
- **The query shape is supported.** See [Incremental refresh](<../incremental_refresh/_index.md>) for the supported operator set.
- **The predicate references base columns from a source table.** Predicates on derived values, such as aggregate or window function outputs, cannot be pushed to a source, which disables incremental refresh.
- **No external DML has modified rows in the current replace window.** DML that modifies rows outside the current window is not affected.
- **The current replace window does not include rows that the previous predicate excluded.** If you widen the predicate to cover a range not previously processed, that one refresh falls back to full recomputation. Subsequent refreshes are eligible for incremental refresh again.
- **The predicate is deterministic.** Predicates using non-deterministic functions such as `rand()` disable incremental refresh. Temporal functions such as `current_date()` are allowed.

The first refresh of any flow is always a full computation. If any condition is not met, that refresh falls back to full recomputation of the current replace window.

### Best practices for incremental refresh

Follow these guidelines so REPLACE WHERE flows remain eligible for incremental refresh.

#### Use a moving lower bound

Predicates with a moving lower bound remain eligible for incremental refresh indefinitely.

```sql
FLOW REPLACE WHERE date >= date_add(current_date(), -7)
```

A moving upper bound, such as `date BETWEEN date_add(current_date(), -7) AND current_date()`, can shift the window to include previously excluded rows, triggering a one-off fallback to full recomputation.

#### Include the predicate column in GROUP BY

When aggregating, include the predicate column in `GROUP BY` so the engine can push the predicate below the aggregation.

```sql
FLOW REPLACE WHERE date >= date_add(current_date(), -7) BY NAME
SELECT date, region, SUM(amount) AS total
FROM sales
GROUP BY date, region;
```

If the predicate column is missing from `GROUP BY`, the predicate cannot be pushed below the aggregation and the source is scanned in full.

#### Include the predicate column in join keys

Include the predicate column in the join condition so the engine can prune all joined sources.

```sql
FLOW REPLACE WHERE date >= date_add(current_date(), -7) BY NAME
SELECT f.date, f.user_id, d.region, f.revenue
FROM fact f
JOIN dim d ON f.date = d.date AND f.user_id = d.user_id;
```

If a joined table does not expose the predicate column, that table is scanned in full on each refresh.

### Diagnose fallback to full recomputation

When a refresh falls back to full recomputation, the reason is reported in the `planning_information` event for the flow. See [IssueType object](<../monitor_event_log_schema/_index.md>) in the pipeline event log schema. The following table lists the reasons reported in the event:

| Reason | Meaning |
| --- | --- |
| `EXTERNAL_CHANGE_IN_REPLACE_WINDOW` | An external DML modified rows in the current replace window. |
| `REPLACE_WHERE_NOT_DETERMINISTIC` | The predicate uses non-deterministic expressions. |
| `PRIOR_REPLACE_WHERE_NOT_DETERMINISTIC` | The previous refresh used a non-deterministic predicate. |
| `PRIOR_REPLACE_WHERE_PREDICATE_MISSING` | The predicate used in the previous update could not be retrieved. This can occur if the predicate was not serialized correctly during that update. |
| `STALE_TARGET_DATA_IN_WINDOW` | The predicate changed between updates, and the current window includes rows that the previous predicate excluded. |
| `CANNOT_PUSH_PREDICATE` | The predicate cannot be pushed down to at least one source. |
| `REPLACE_WHERE_BACKFILL` | The update is a backfill that uses a one-time predicate override to populate historical data or correct prior writes. |

## Limitations

REPLACE WHERE flows have the following limitations:

- The target table must be created within the pipeline.
- Only one REPLACE WHERE flow is allowed per target table.
- A table targeted by a REPLACE WHERE flow can't also be targeted by another flow type, such as an AUTO CDC flow or an append flow.
- Expectations are not supported on tables targeted by REPLACE WHERE flows.
- For standalone streaming tables, see [REPLACE WHERE flows for standalone streaming tables](<../../09_Data_warehousing/flows_replace_where/_index.md>) for syntax and backfill differences.
