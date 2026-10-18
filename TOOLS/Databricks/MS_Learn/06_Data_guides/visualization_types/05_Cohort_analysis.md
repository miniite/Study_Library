---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/visualization_types/05_Cohort_analysis"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Notebook and SQL editor visualization types - Cohort analysis

[← Box chart](<04_Box_chart.md>) · [Combo chart →](<06_Combo_chart.md>) · section 5/14 of [Notebook and SQL editor visualization types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/14)** - Learn about the types of visualizations available in Databricks notebooks and Databricks SQL, including bar charts, line charts, maps, and more. For AI/BI dashboard visualizations, see dashboard visualization types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types](https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A cohort analysis examines the outcomes of predetermined groups, called cohorts, as they progress through a set of stages. The cohort visualization only aggregates over dates (it allows for monthly aggregations). It does not do any other aggregations of data within the result set. All other aggregations are done within the query itself.

![Cohort example](<../../_media/cohort_acecdd_691090.png>)

**Configuration values**: For this cohort visualization, the following values were set:

- Date (bucket) (database column): `cohort_month`
- Stage (database column): `months`
- Bucket population size (database column): `size`
- Stage value (database column): `active`
- Time interval: `monthly`

**Configuration options**: For cohort configuration options, see [cohort chart configuation options](<../cohorts.md>).

**SQL query**: For this cohort visualization, the following SQL query was used to generate the data set.

```sql
-- match each customer with its cohort by month
with cohort_dates as (
  SELECT o_custkey, min(date_trunc('month', o_orderdate)) as cohort_month
  FROM samples.tpch.orders
  GROUP BY 1
),
-- find the size of each cohort
cohort_size as (
  SELECT cohort_month, count(distinct o_custkey) as size
  FROM cohort_dates
  GROUP BY 1
)
-- for each cohort and month thereafter, find the number of active customers
SELECT
  cohort_dates.cohort_month,
  ceil(months_between(date_trunc('month', samples.tpch.orders.o_orderdate), cohort_dates.cohort_month)) as months,
  count(distinct samples.tpch.orders.o_custkey) as active,
  first(size) as size
FROM samples.tpch.orders
  left join cohort_dates on samples.tpch.orders.o_custkey = cohort_dates.o_custkey
  left join cohort_size on cohort_dates.cohort_month = cohort_size.cohort_month
WHERE datediff(date_trunc('month', samples.tpch.orders.o_orderdate), cohort_dates.cohort_month) != 0
GROUP BY 1, 2
ORDER BY 1, 2
```
