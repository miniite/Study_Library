---
id: "TOOLS/Databricks/MS_Learn/21_Tables/range_join/02_Range_join_optimization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/range-join"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Range join optimization - Range join optimization

[← Point in interval range join](<01_Point_in_interval_range_join.md>) · [Enable range join using a range join hint →](<03_Enable_range_join_using_a_range_jo.md>) · section 2/4 of [Range join optimization](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Speed up point in interval and interval overlap joins on Azure Databricks with the range join optimization. Databricks SQL applies it automatically.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/range-join](https://learn.microsoft.com/en-us/azure/databricks/optimizations/range-join); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The range join optimization applies to joins that:

- Have a point in interval or interval overlap range join condition.
- Use only numeric (integral, floating point, or decimal), `DATE`, or `TIMESTAMP` values in the range join condition.
- Use values of the same type in the range join condition. Decimal values must also have the same scale and precision.
- Use a supported join type:
  - `INNER JOIN`, for any range join
  - `LEFT OUTER JOIN` with the point value on the left side, or `RIGHT OUTER JOIN` with the point value on the right side, for point in interval range joins only
- Have a bin size, either derived automatically or specified manually.

### Joins with numeric equality and range conditions

When a join condition includes both an equality condition on a numeric column and a range condition, the optimizer may apply binning to the numeric equality column because it meets the type requirements for range join optimization. This can result in the equality column being assigned to bins or excluded from the optimization, reducing performance.

To ensure the range join optimization applies only to the intended range condition, cast the numeric equality columns to `STRING`. This excludes them from consideration as range condition columns.

```sql
SELECT /*+ RANGE_JOIN(reference, 3306084) */
    reference.*, position.*
FROM position
INNER JOIN reference
    ON CAST(position.parent_index AS STRING) = CAST(reference.parent_index AS STRING)
    AND position.child_index BETWEEN reference.min_child_index AND reference.max_child_index;
```

The same pattern applies to other numeric columns used as equality keys, such as `DATE`, integer identifiers, or clustered partition columns.

### Bin size

The *bin size* is a numeric tuning parameter that splits the values domain of the range condition into multiple *bins* of equal size. For example, with a bin size of 10, the optimization splits the domain into bins that are intervals of length 10.
If you have a point in range condition of `p BETWEEN start AND end`, and `start` is 8 and `end` is 22, this value interval overlaps with three bins of length 10 – the first bin from 0 to 10, the second bin from 10 to 20, and the third bin from 20 to 30. Only the points that fall within the same three bins need to be considered as possible join matches for that interval. For example, if `p` is 32, it can be ruled out as falling between `start` of 8 and `end` of 22, because it falls in the bin from 30 to 40.

Note

- For `DATE` values, the value of the bin size is interpreted as days. For example, a bin size value of 7 represents a week.
- For `TIMESTAMP` values, the value of the bin size is interpreted as seconds. For a sub-second value, use a fractional value. For example, a bin size value of 60 represents a minute, and a bin size value of 0.1 represents 100 milliseconds.

You can specify the bin size by using a range join hint in the query or by setting a session configuration parameter. In Databricks SQL, the bin size is automatically derived when automatic range join optimization is enabled.

## Automatic range join optimization

In Databricks SQL, Azure Databricks automatically detects qualifying range joins and derives the optimal bin size by sampling the intervals table. This removes the need to manually specify a bin size through hints or session configuration.

Automatic range join optimization is enabled by default in Databricks SQL. To disable it, set this configuration:

```sql
SET spark.databricks.optimizer.autoRangeJoin.enabled = false;
```

If you specify a bin size through a range join hint or session configuration, that value overrides the automatically derived bin size.
