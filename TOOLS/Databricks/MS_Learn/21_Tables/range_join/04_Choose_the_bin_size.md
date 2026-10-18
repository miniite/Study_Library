---
id: "TOOLS/Databricks/MS_Learn/21_Tables/range_join/04_Choose_the_bin_size"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/range-join"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Range join optimization - Choose the bin size

[← Enable range join using a range join hint](<03_Enable_range_join_using_a_range_jo.md>) · [overview ↑](<_index.md>) · section 4/4 of [Range join optimization](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Speed up point in interval and interval overlap joins on Azure Databricks with the range join optimization. Databricks SQL applies it automatically.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/range-join](https://learn.microsoft.com/en-us/azure/databricks/optimizations/range-join); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The effectiveness of the range join optimization depends on choosing the appropriate bin size.

A small bin size results in a larger number of bins, which helps in filtering the potential matches.
A small bin size becomes inefficient if value intervals are much larger than the bin size, causing intervals to overlap many bins. For example, with a condition `p BETWEEN start AND end` where `start` is 1,000,000 and `end` is 1,999,999, and a bin size of 10, the interval overlaps with 100,000 bins.

If interval length is fairly uniform and known, set the bin size to the typical interval length. For varying, skewed intervals, choose a bin size that filters short intervals efficiently while preventing long intervals from overlapping too many bins. For a table `ranges` with intervals between columns `start` and `end`, determine percentiles of the skewed interval length with this query:

```sql
SELECT
  map_from_arrays(
    ARRAY(0.5, 0.9, 0.99, 0.999, 0.9999),
    APPROX_PERCENTILE(
      end::DOUBLE - start::DOUBLE,
      ARRAY(0.5, 0.9, 0.99, 0.999, 0.9999)
    )
  ) AS bin_sizes
FROM
  ranges;
```

Casting each column to `DOUBLE` before subtracting ensures the query works whether the columns are numeric, `DATE`, or `TIMESTAMP` values.

Set the bin size to the largest of these values:

- The 90th percentile of the interval lengths. At this size, at most 10% of intervals span more than 2 bins.
- The 99th percentile divided by 10. At this size, at most 1% of intervals span more than 11 bins.
- The 99.9th percentile divided by 100. At this size, at most 0.1% of intervals span more than 101 bins.

To limit even longer intervals, continue the pattern with the 99.99th and 99.999th percentiles. Use the result as a starting point, and then tune the bin size for your workload.
