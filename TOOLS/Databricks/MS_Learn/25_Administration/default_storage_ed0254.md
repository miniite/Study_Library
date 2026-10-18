---
id: "TOOLS/Databricks/MS_Learn/25_Administration/default_storage_ed0254"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/usage/default-storage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor default storage costs

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/usage/default-storage)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the billable usage system table to monitor and track default storage costs in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/usage/default-storage](https://learn.microsoft.com/en-us/azure/databricks/admin/usage/default-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article explains how to use the billable usage system table to monitor the cost of your default storage usage.

## How default storage usage is measured

You are charged for default storage based on both the storage space used and the API operations performed on the data. Both of these usage types are measured in DSUs. For specific pricing information, see [Default storage pricing](https://www.databricks.com/product/pricing/storage).

## Understanding default storage usage records

You can track and attribute usage of default storage by querying the billable usage system table (`system.billing.usage`).

The following table describes the key columns and metadata fields for default storage usage records:

| Column | Values |
| --- | --- |
| `billing_origin_product` | `DEFAULT_STORAGE` |
| `usage_type` | The type of default storage usage. Possible values are:   - `STORAGE_SPACE`: Costs associated with storing data in default storage. Related to the volume of data stored. - `API_OPERATION`: Costs associated with API-level requests on default storage data such as reads, writes, and listing operations. |
| `usage_metadata.metastore_id` | The ID of the metastore associated with the default storage usage |
| `usage_metadata.catalog_id` | The ID of the catalog associated with the default storage usage. Default storage usage is aggregated at the catalog level. |
| `usage_metadata.storage_api_type` | Only populated for default storage API operation usage. Otherwise null. Possible values are:   - `TIER_1`: PUT, COPY, POST, LIST operations - `TIER_2`: Other API operations |

For more information on reading the usage table, see [Billable usage system table reference](<billing/_index.md>).

## Track monthly storage usage by catalog

The following query returns monthly usage by default storage space, aggregated by catalog:

```sql
SELECT
  usage_metadata.metastore_id,
  usage_metadata.catalog_id,
  DATE_TRUNC('month', usage_date) AS month,
  SUM(usage_quantity) AS dsu
FROM system.billing.usage
WHERE billing_origin_product = 'DEFAULT_STORAGE'
  AND usage_type = 'STORAGE_SPACE'
GROUP BY 1, 2, 3
ORDER BY month DESC;
```

## Track monthly API operations usage by catalog

The following query returns monthly usage by API operations on default storage, aggregated by catalog:

```sql
SELECT
  usage_metadata.metastore_id,
  usage_metadata.catalog_id,
  usage_metadata.storage_api_type,
  DATE_TRUNC('month', usage_date) AS month,
  SUM(usage_quantity) AS dsu
FROM system.billing.usage
WHERE billing_origin_product = 'DEFAULT_STORAGE'
  AND usage_type = 'API_OPERATION'
GROUP BY 1, 2, 3, 4
ORDER BY month DESC;
```
