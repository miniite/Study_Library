---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/data_classification/06_View_Data_Classification_expenses"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data Classification - View Data Classification expenses

[← Set up governance controls based on data classification results](<05_Set_up_governance_controls_based_o.md>) · [overview ↑](<_index.md>) · section 6/6 of [Data Classification](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to automatically classify and tag sensitive data in your catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To understand how Data Classification is billed, see [the pricing page](https://www.databricks.com/product/pricing). You can view expenses related to Data Classification either by running a query or viewing the usage dashboard.

Note

The initial scan is more costly than subsequent scans on the same catalog, as those scans are incremental and typically incur lower costs.

### View usage from the system table `system.billing.usage`

You can query Data Classification expenses from `system.billing.usage`. The fields `created_by` and `catalog_id` can be used optionally to break down costs:

- `created_by`: Include to see costs by the user who triggered the usage.
- `catalog_id`: Include to see costs by catalog. The catalog ID is shown in the `system.data_classification.results` table.

Example query for the last 30 days:

```sql
SELECT
   usage_date,
   identity_metadata.created_by,
   usage_metadata.catalog_id,
   SUM(usage_quantity) AS dbus
FROM
   system.billing.usage
WHERE
   usage_date >= DATE_SUB(CURRENT_DATE(), 30)
  AND billing_origin_product = 'DATA_CLASSIFICATION'
GROUP BY
   usage_date,
   created_by,
   catalog_id
ORDER BY
   usage_date DESC,
   created_by;
```

To calculate the total dollar cost, join with `system.billing.list_prices`. The following example query uses a named parameter `:add_on_rate` as a multiplier on the list price. Set it to `1` to use the list price directly, or to a value less than `1` to reflect a negotiated discount (for example, `0.9` for a 10% discount).

Example query for total dollar cost over the last 30 days:

```sql
SELECT
  u.usage_date,
  SUM(u.usage_quantity * lp.pricing.effective_list.default) * :add_on_rate
    AS `Data Classification Dollar Cost`
FROM system.billing.usage AS u
JOIN system.billing.list_prices AS lp
  ON lp.sku_name = u.sku_name
WHERE
  u.billing_origin_product = 'DATA_CLASSIFICATION'
  AND u.usage_end_time >= lp.price_start_time
  AND (lp.price_end_time IS NULL OR u.usage_end_time < lp.price_end_time)
  AND u.usage_date >= DATE_ADD(CURRENT_DATE(), -30)
GROUP BY
  u.usage_date
ORDER BY
  u.usage_date DESC;
```

### View usage from the usage dashboard

If you already have a usage dashboard configured in your workspace, you can use it to filter the usage by selecting the Billing Origin Project labeled 'Data Classification.' If you do not have a usage dashboard configured, you can import one and apply the same filtering. For details, see [Usage dashboards](<../../25_Administration/usage_533a61.md>).

## Supported classification tags

For a full list of supported tags organized by global tags, regional tags, and compliance frameworks (PII, PCI DSS, GDPR, HIPAA, GLBA, DPDPA, and PIPEDA), see [Supported classification tags](<../data_classification_tags/_index.md>).

## Limitations

- Scanning Unity Catalog views is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types); see [Classify views](#classify-views). [Metric views](<../metric_views.md>) and views with unsafe definitions are not scanned.
