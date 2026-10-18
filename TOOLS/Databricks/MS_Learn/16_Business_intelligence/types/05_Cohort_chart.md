---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/types/05_Cohort_chart"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI/BI dashboard visualization types - Cohort chart

[← Bubble chart](<04_Bubble_chart.md>) · [Combo chart →](<06_Combo_chart.md>) · section 5/17 of [AI/BI dashboard visualization types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/17)** - Learn about the types of visualizations available in AI/BI dashboards, including area, bar, line, maps, sankey, and more. For notebook and SQL visualizations, see notebook visualization types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Cohort charts visualize user retention and behavior patterns over time by grouping users based on a shared characteristic (such as sign-up date) and tracking their activity across subsequent time periods. This visualization helps you understand how different cohorts of users engage with your product or service over time.

![Cohort chart example](<../../_media/cohort_7bca3e_a6173f.png>)

To create a cohort chart, use a pivot visualization with retention data. The following example tracks customer retention by calculating when customers first placed an order (their cohort date) and measuring how many customers from each cohort remain active in subsequent years. The color scale indicates retention rates, with darker colors showing higher retention.

**Configuration values**: For this cohort chart example, the following values were set:

- Dataset: samples.tpch.orders
- Visualization: Pivot
- Title: `Customer retention by cohort year`
- Rows:
  - Field: `Cohort`
  - Transform: `Yearly`
- Columns:
  - Field: `Active Period`
- Cell:
  - Field: `Retention`
  - Style: `Color Scale`

**SQL query**: For this cohort chart visualization, the following SQL query was used to generate the dataset `Orders cohort analysis`.

```sql
-- get the list of customers and when they were active
WITH history AS (
 SELECT o_orderdate, o_custkey -- replace with the right columns representing date and id
 FROM samples.tpch.orders -- replace with desired table
 GROUP BY ALL
),
-- find the date of the first order for each customer
cohort AS (
 SELECT o_custkey, MIN(o_orderdate) AS first_date
 FROM history
 GROUP BY 1
),
-- combine the customer activity table with the date of first activity, and choose a granularity (e.g. YEAR)
joined AS (
 SELECT
   DATE_TRUNC("YEAR", first_date) AS cohort,
   CAST(DATE_DIFF(YEAR, cohort, o_orderdate) AS STRING) AS active,
   o_custkey
 FROM history LEFT JOIN cohort USING(o_custkey)
),
-- calculate the number of distinct customers by cohort and date active
grouped AS (
 SELECT cohort, active, COUNT(DISTINCT o_custkey) AS customers
 FROM joined
 GROUP BY 1, 2
),
-- calculate the number of initial customers for each cohort
initial_customers AS (
 SELECT cohort, customers AS t0_customers
 FROM grouped
 WHERE active = 0
)
-- calculate the retention by cohort and date active
SELECT
  cohort AS Cohort,
  active AS Active,
  CASE WHEN active = 1 THEN CONCAT(active, " year")
    ELSE CONCAT(active, " years") END AS `Active Period`,
  customers AS Customers,
  t0_customers AS `Initial Customers`,
  TRY_DIVIDE(customers, t0_customers) AS Retention
FROM grouped LEFT JOIN initial_customers USING (cohort)
WHERE active > 0;
```
