---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/expense"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/expense"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# View data quality monitoring expenses

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/expense)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to view data quality monitoring expenses and distinguish anomaly detection and data profiling.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/expense](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/expense); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To check data quality monitoring expenses, query the system table `system.billing.usage`. For more information on querying billing records, see [Billable usage system table reference](<../25_Administration/billing/_index.md>).

## Anomaly detection expenses

To view only anomaly detection expenses, use the filter `usage_metadata.schema_id is NOT NULL`. The `billing_origin_product` is `DATA_QUALITY_MONITORING`.

Anomaly detection is enabled at the schema level, so checking for a non-null `schema_id` identifies costs related to anomaly detection.

```sql
SELECT usage_date, sum(usage_quantity) as dbus
FROM system.billing.usage
WHERE
  usage_date >= DATE_SUB(current_date(), 30) AND
  billing_origin_product = "DATA_QUALITY_MONITORING" AND
  usage_metadata.schema_id is NOT NULL
GROUP BY usage_date
ORDER BY usage_date DESC
```

To view only costs attributed to a specific schema:

```sql
SELECT usage_date, sum(usage_quantity) as dbus
FROM system.billing.usage
WHERE
  usage_date >= DATE_SUB(current_date(), 30) AND
  billing_origin_product = "DATA_QUALITY_MONITORING" AND
  usage_metadata.schema_id = "<schema_id>"
GROUP BY usage_date
ORDER BY usage_date DESC
```

## Data profiling expenses

To check expenses, use a query or the billing portal.

### View usage from the system table `system.billing.usage`

To view only data profiling expenses, use the filter `usage_metadata.table_id is NOT NULL`. Data profiling is enabled at the table level, so checking for a non-null `table_id` identifies costs related to data profiling.

For results created starting in February 2026, the `billing_origin_product` is `DATA_QUALITY_MONITORING`.

```sql
SELECT usage_date, sum(usage_quantity) as dbus
FROM system.billing.usage
WHERE
  usage_date >= DATE_SUB(current_date(), 30) AND
  billing_origin_product = "DATA_QUALITY_MONITORING" AND
  usage_metadata.table_id is NOT NULL
GROUP BY usage_date
ORDER BY usage_date DESC
```

To view only costs attributed to a specific table:

```sql
SELECT usage_date, sum(usage_quantity) as dbus
FROM system.billing.usage
WHERE
  usage_date >= DATE_SUB(current_date(), 30) AND
  billing_origin_product = "DATA_QUALITY_MONITORING" AND
  usage_metadata.table_id = "<table_id>"
GROUP BY usage_date
ORDER BY usage_date DESC
```

To query results created before February 2026:

```sql
SELECT usage_date, sum(usage_quantity) as dbus
FROM system.billing.usage
WHERE
  usage_date >= DATE_SUB(current_date(), 30) AND
  sku_name like "%JOBS_SERVERLESS%" AND
  custom_tags["LakehouseMonitoring"] = "true"
GROUP BY usage_date
ORDER BY usage_date DESC
```

### View usage from the billing portal

You can also check data profiling expenses using the billing portal.

1. Log in to the Azure portal and view your billing account.
2. Select the tag `lakehousemonitoring : true`.

![track monitoring expenses Azure](<../_media/track_expenses_azure_43b658_c24567.png>)
