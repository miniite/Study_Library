---
id: "TOOLS/Databricks/MS_Learn/25_Administration/system_tables_c4c93c/02_Sample_queries"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/usage/system-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor costs using system tables - Sample queries

[← How to read the usage table](<01_How_to_read_the_usage_table.md>) · [overview ↑](<_index.md>) · section 2/2 of [Monitor costs using system tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - This article provides information about how to use the billable usage system table to monitor Databricks costs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/usage/system-tables](https://learn.microsoft.com/en-us/azure/databricks/admin/usage/system-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following queries provide examples of how you can use the `system.billing.usage` table data to gain insights into your account's usage.

- [How many DBUs of each product have been used throughout this month?](#how-many-dbus-of-each-product-have-been-used-throughout-this-month)
- [Which jobs consumed the most DBUs?](#which-jobs-consumed-the-most-dbus)
- [How much usage can be attributed to resources with a specific tag?](#how-much-usage-can-be-attributed-to-resources-with-a-specific-tag)
- [Show me the products where usage is growing](#show-me-the-products-where-usage-is-growing)
- [What is the usage trend of All Purpose Compute (Photon)?](#what-is-the-usage-trend-of-all-purpose-compute-photon)
- [What is the DBU consumption of a materialized view or streaming table?](#what-is-the-dbu-consumption-of-a-materialized-view-or-streaming-table)
- [What is the DBU consumption of a serverless pipeline?](#what-is-the-dbu-consumption-of-a-serverless-pipeline)
- [What is the daily trend in DBU consumption?](#what-is-the-daily-trend-in-dbu-consumption)
- [Attribute costs to the compute resource owner](#attribute-costs-to-the-compute-resource-owner)
- [Enrich usage with a job name](#enrich-usage-with-a-job-name)
- [Join the pricing with usage tables](#join-the-pricing-with-usage-tables)
- [Estimate the add-on costs for usage in the previous calendar month](#estimate-the-add-on-costs-for-usage-in-the-previous-calendar-month)

### How many DBUs of each product have been used throughout this month?

```sql
SELECT
    billing_origin_product,
    usage_date,
    sum(usage_quantity) as usage_quantity
FROM system.billing.usage
WHERE
    month(usage_date) = month(NOW())
    AND year(usage_date) = year(NOW())
GROUP BY billing_origin_product, usage_date
```

### Which jobs consumed the most DBUs?

```sql
SELECT
  usage_metadata.job_id as `Job ID`, sum(usage_quantity) as `Usage`
FROM
  system.billing.usage
WHERE
  usage_metadata.job_id IS NOT NULL
GROUP BY
  `Job ID`
ORDER BY
  `Usage` DESC
```

### How much usage can be attributed to resources with a specific tag?

You can break down costs in various ways. This example shows you how to break down costs by a custom tag. Replace the custom tag's key and value in the query.

```sql
SELECT
  sku_name, usage_unit, SUM(usage_quantity) as `Usage`
FROM
  system.billing.usage
WHERE
  custom_tags [:key] = :value
GROUP BY 1, 2
```

### Show me the products where usage is growing

```sql
SELECT
  after.billing_origin_product, before_dbus, after_dbus, ((after_dbus - before_dbus)/before_dbus * 100) AS growth_rate
FROM
  (SELECT
     billing_origin_product, sum(usage_quantity) as before_dbus
   FROM
     system.billing.usage
   WHERE
     usage_date BETWEEN "2025-04-01" and "2025-04-30"
   GROUP BY
     billing_origin_product
  ) as before
JOIN
  (SELECT
     billing_origin_product, sum(usage_quantity) as after_dbus
   FROM
     system.billing.usage
   WHERE
     usage_date
   BETWEEN
     "2025-05-01" and "2025-05-30"
   GROUP BY
     billing_origin_product
  ) as after
WHERE
  before.billing_origin_product = after.billing_origin_product
ORDER BY
  growth_rate DESC
```

### What is the usage trend of All Purpose Compute (Photon)?

```sql
SELECT
  sku_name,
  usage_date,
  sum(usage_quantity) as `DBUs consumed`
FROM
  system.billing.usage
WHERE
  year(usage_date) = year(CURRENT_DATE)
AND
  sku_name = "ENTERPRISE_ALL_PURPOSE_COMPUTE_(PHOTON)"
AND
  usage_date > "2025-04-15"
GROUP BY
  sku_name, usage_date
```

### What is the DBU consumption of a materialized view or streaming table?

To get the DBU usage and SKU for a specific materialized view or streaming table, submit a query to the billable usage system table (`system.billing.usage`). Enter a timestamp as a parameter to query results after a specified date.

The following query retrieves the DBU usage for the materialized view with the fully qualified name (`<catalog>.<schema>.<table>`) of `users.cost_tracking.mv1`:

```sql
WITH pipeline_id AS (
  SELECT
    usage_metadata.dlt_pipeline_id as pipeline_id
  FROM
    system.billing.usage
  WHERE
    usage_metadata.uc_table_catalog = 'users'
    AND usage_metadata.uc_table_schema = 'cost_tracking'
    AND usage_metadata.uc_table_name = 'mv1'
  LIMIT 1
)
SELECT
  u.sku_name,
  u.usage_date,
  SUM(u.usage_quantity) AS `DBUs`
FROM
  system.billing.usage u JOIN pipeline_id p
WHERE
  u.usage_metadata.dlt_pipeline_id = p.pipeline_id
  AND u.usage_start_time > :usage_start_time
GROUP BY
  ALL
```

### What is the DBU consumption of a serverless pipeline?

To get the DBU usage and SKU for a serverless pipeline, submit a query to the billable usage system table for records where `usage_metadata.dlt_pipeline_id` is set to the ID of the pipeline. You can find the pipeline ID on the **Pipeline Details** tab when viewing a pipeline in the Lakeflow pipelines UI. To limit the consumption by date, specify a start date, end date, or a date range. The following query retrieves the DBU usage from December 2024 for the pipeline with ID `00732f83-cd59-4c76-ac0d-57958532ab5b`.

```sql
SELECT
  sku_name,
  usage_date,
  SUM(usage_quantity) AS `DBUs`
FROM
  system.billing.usage
WHERE
  usage_metadata.dlt_pipeline_id = :dlt_pipeline_id
  AND usage_start_time >= :usage_start_time
  AND usage_end_time < :usage_end_time
GROUP BY
  ALL
```

### What is the daily trend in DBU consumption?

```sql
SELECT
  usage_date as `Date`, sum(usage_quantity) as `DBUs Consumed`
FROM
  system.billing.usage
WHERE
  sku_name = "STANDARD_ALL_PURPOSE_COMPUTE"
GROUP BY
  usage_date
ORDER BY
  usage_date ASC
```

### Attribute costs to the compute resource owner

If you are looking to reduce compute costs, you can join the `usage` table with the `compute.clusters` table to find out which compute resource owners in your account are using the most DBUs.

```sql
SELECT
  u.record_id record_id,
  c.cluster_id cluster_id,
  max_by(c.owned_by, c.change_time) owned_by,
  max(c.change_time) change_time,
  any_value(u.usage_start_time) usage_start_time,
  any_value(u.usage_quantity) usage_quantity
FROM
  system.billing.usage u
  JOIN system.compute.clusters c
WHERE
  u.usage_metadata.cluster_id is not null
  and u.usage_start_time >= '2025-01-01'
  and u.usage_metadata.cluster_id = c.cluster_id
  and c.change_time <= u.usage_start_time
GROUP BY 1, 2
ORDER BY cluster_id, usage_start_time desc;
```

### Enrich usage with a job name

```sql
with jobs as (
  SELECT
    *,
    ROW_NUMBER() OVER (PARTITION BY workspace_id, job_id ORDER BY change_time DESC) as rn
  FROM system.lakeflow.jobs QUALIFY rn=1
)
SELECT
  usage.*,
  coalesce(usage_metadata.job_name, jobs.name) as job_name
FROM system.billing.usage
  LEFT JOIN jobs ON usage.workspace_id=jobs.workspace_id AND usage.usage_metadata.job_id=jobs.job_id
WHERE
  billing_origin_product="JOBS"
```

### Join the pricing with usage tables

The `list_prices` table includes list prices over time for each available SKU. You can join the `usage` table to view the listing cost of certain usage.

For example, the following query returns the total cost attributed to a particular tag during a month.

```sql
SELECT
 SUM(usage.usage_quantity * list_prices.pricing.effective_list.default)
 as `Total Dollar Cost`
FROM system.billing.usage
JOIN system.billing.list_prices ON list_prices.sku_name = usage.sku_name
WHERE usage.custom_tags [:key] = :value
AND usage.usage_end_time >= list_prices.price_start_time
AND (list_prices.price_end_time IS NULL OR usage.usage_end_time < list_prices.price_end_time)
AND usage.usage_date BETWEEN "2025-05-01" AND "2025-05-31"
```

### Estimate the add-on costs for usage in the previous calendar month

This query applies a simple percentage to all usage in the period. Note that this might differ slightly from the actual monetization due to how entitlements for some add-ons are managed. Replace the add-on rate with your account's rate.

```sql
SELECT SUM(usage.usage_quantity * list_prices.pricing.effective_list.default) * :add_on_rate as `Total Add-On Dollar Cost`
FROM system.billing.usage
JOIN system.billing.list_prices ON list_prices.sku_name = usage.sku_name
  WHERE usage.usage_end_time >= list_prices.price_start_time
  AND (list_prices.price_end_time IS NULL OR usage.usage_end_time < list_prices.price_end_time)
  AND usage.usage_date BETWEEN "2025-02-01" AND "2025-02-29"
```
