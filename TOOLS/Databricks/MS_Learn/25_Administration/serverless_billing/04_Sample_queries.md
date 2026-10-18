---
id: "TOOLS/Databricks/MS_Learn/25_Administration/serverless_billing/04_Sample_queries"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/serverless-billing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor the cost of serverless compute - Sample queries

[← Use alerts to track serverless spend](<03_Use_alerts_to_track_serverless_spe.md>) · [overview ↑](<_index.md>) · section 4/4 of [Monitor the cost of serverless compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to analyze the billable usage system to monitor the cost of serverless compute.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/serverless-billing](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/serverless-billing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following queries to gain insights into serverless usage in your account:

- [Sort serverless notebooks based on total spend](#sort-serverless-notebooks-based-on-total-spend)
- [Sort serverless jobs based on total spend](#sort-serverless-jobs-based-on-total-spend)
- [Report on DBUs consumed by a particular user](#report-on-dbus-consumed-by-a-particular-user)
- [Report on serverless compute DBUs consumed by workloads that share a custom tag](#report-on-serverless-compute-dbus-consumed-by-workloads-that-share-a-custom-tag)
- [Report on DBUs consumed by performance mode](#report-on-dbus-consumed-by-performance-mode)

### Sort serverless notebooks based on total spend

This query returns a list of notebooks and how many DBUs each notebook consumed, in descending order by DBU consumption:

```sql
SELECT
  usage_metadata.notebook_id,
  usage_metadata. notebook_path,
  SUM(usage_quantity) as total_dbu
FROM
  system.billing.usage
WHERE
  usage_metadata.notebook_id is not null
  and billing_origin_product = 'INTERACTIVE'
  and product_features.is_serverless
  and usage_unit = 'DBU'
  and usage_date >= DATEADD(day, -30, current_date)
GROUP BY
  1,2
ORDER BY
  total_dbu DESC
```

### Sort serverless jobs based on total spend

This query returns a list of jobs and how many DBUs each job consumed, in descending order by DBU consumption:

```sql
SELECT
  usage_metadata.job_id,
  usage_metadata.job_name,
  SUM(usage_quantity) as total_dbu
FROM
  system.billing.usage
WHERE
  usage_metadata.job_id is not null
  and usage_unit = 'DBU'
  and usage_date >= DATEADD(day, -30, current_date)
  and sku_name like '%JOBS_SERVERLESS_COMPUTE%'
GROUP BY
  1,2
ORDER BY
  total_dbu DESC
```

### Report on DBUs consumed by a particular user

This query returns a list of notebooks and jobs that use serverless compute run by a particular user or service principal, and the number of DBUs consumed by each workload:

```sql
SELECT
  usage_metadata.job_id,
  usage_metadata.job_name,
  usage_metadata.notebook_id,
  usage_metadata. notebook_path,
  SUM(usage_quantity) as total_dbu
FROM
  system.billing.usage
WHERE
  identity_metadata.run_as = '<emailaddress@domain.com>'
  and billing_origin_product in ('JOBS','INTERACTIVE')
  and product_features.is_serverless
  and usage_unit = 'DBU'
  and usage_date >= DATEADD(day, -30, current_date)
GROUP BY
  1,2,3,4
ORDER BY
  total_dbu DESC
```

### Report on serverless compute DBUs consumed by workloads that share a custom tag

This query returns a list of jobs that use serverless compute that share the same custom tag, and the number of DBUs consumed by each workload:

```sql
SELECT
  usage_metadata.job_id,
  usage_metadata.job_name,
  usage_metadata.notebook_id,
  usage_metadata. notebook_path,
  SUM(usage_quantity) as total_dbu
FROM
  system.billing.usage
WHERE
  custom_tags.<key> = '<value>'
  and billing_origin_product in ('JOBS','INTERACTIVE')
  and product_features.is_serverless
  and usage_unit = 'DBU'
  and usage_date >= DATEADD(day, -30, current_date)
GROUP BY
  1,2,3,4
ORDER BY
  total_dbu DESC
```

### Report on DBUs consumed by performance mode

This query summarizes serverless DBU consumption by [performance mode](<../../07_Data_Engineering/run_serverless_jobs/_index.md>) (`PERFORMANCE_OPTIMIZED` or `STANDARD`) and workload type (jobs or pipelines) over the last 30 days:

```sql
SELECT
  product_features.performance_target,
  billing_origin_product,
  SUM(usage_quantity) as total_dbu
FROM
  system.billing.usage
WHERE
  product_features.is_serverless
  and billing_origin_product in ('JOBS','DLT')
  and usage_unit = 'DBU'
  and usage_date >= DATEADD(day, -30, current_date)
GROUP BY
  1,2
ORDER BY
  total_dbu DESC
```
