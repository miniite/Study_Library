---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/secureconnect_provider/04_Billing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/secureconnect-provider"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Share data behind a firewall with SecureConnect - Billing

[← Supported sharing scenarios](<03_Supported_sharing_scenarios.md>) · [overview ↑](<_index.md>) · section 4/4 of [Share data behind a firewall with SecureConnect](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Use SecureConnect to share data behind a firewall or private endpoint with OpenSharing recipients without manually allowlisting recipient IPs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/secureconnect-provider](https://learn.microsoft.com/en-us/azure/databricks/opensharing/secureconnect-provider); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Providers are billed for data transfer (egress) when recipients access shared data through SecureConnect. For rates, see [Data transfer and connectivity pricing](https://www.databricks.com/product/pricing/data-transfer-connectivity), or contact your Azure Databricks account team.

Note

Azure Databricks is expanding SecureConnect networking billing to more charge types and access scenarios, including charges for recipients. To understand how you might be billed, see [Expanded networking billing for OpenSharing SecureConnect](https://learn.microsoft.com/en-us/azure/databricks/release-notes/whats-coming#secureconnect-billing).

Per-recipient usage is attributed through the `recipient_id` field in the billing system table, so providers can break down billable SecureConnect usage by recipient. See [Billable usage system table reference](<../../25_Administration/billing/_index.md>).

The following query returns SecureConnect data egress (in GB) for each recipient over the last 7 days:

```sql
SELECT
  usage_records.usage_metadata.recipient_id,
  SUM(usage_records.usage_quantity) AS total_usage_gb
FROM system.billing.usage usage_records
WHERE
  usage_records.billing_origin_product = 'NETWORKING'
  AND usage_records.usage_metadata.associated_product = 'DATA_SHARING'
  AND usage_records.usage_metadata.networking_client = 'EXTERNAL_CLIENT'
  AND usage_records.usage_date >= CURRENT_DATE() - INTERVAL 7 DAYS
GROUP BY
  usage_records.usage_metadata.recipient_id
ORDER BY
  total_usage_gb DESC
```

To convert usage to cost, join against the pricing system table. See [Pricing system table reference](<../../25_Administration/pricing.md>).

## Additional resources

- [Set up OpenSharing for your account (for providers)](<../set_up.md>)
- [OpenSharing recipient firewall configuration for SecureConnect](<../secureconnect_recipient.md>)
