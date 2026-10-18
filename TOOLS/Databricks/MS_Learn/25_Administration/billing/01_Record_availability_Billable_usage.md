---
id: "TOOLS/Databricks/MS_Learn/25_Administration/billing/01_Record_availability_Billable_usage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/billing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Billable usage system table reference - Record availability + Billable usage table schema

[← overview](<_index.md>) · [Usage metadata reference →](<02_Usage_metadata_reference.md>) · section 1/6 of [Billable usage system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how the billable usage system table works so you can query and monitor usage in your Azure Databricks account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/billing](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/billing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Record availability

Records are typically available within 12 hours. Data delivery for new workspaces can take longer than this.

This availability applies only to records where `record_type` is `ORIGINAL`. See [Record type](#record-type).

The billable usage system table uses the following schema:

| Column name | Data type | Description | Example |
| --- | --- | --- | --- |
| `record_id` | string | Unique ID for this usage record | `11e22ba4-87b9-4cc2-9770-d10b894b7118` |
| `account_id` | string | ID of the account this report was generated for | `23e22ba4-87b9-4cc2-9770-d10b894b7118` |
| `workspace_id` | string | ID of the workspace this usage was associated with | `1234567890123456` |
| `sku_name` | string | Name of the SKU | `STANDARD_ALL_PURPOSE_COMPUTE` |
| `cloud` | string | Cloud associated with this usage. Possible values are `AWS`, `AZURE`, and `GCP`. | `AWS`, `AZURE`, or `GCP` |
| `usage_start_time` | timestamp | The start time relevant to this usage record. Timezone information is recorded at the end of the value with `+00:00` representing UTC timezone. | `2023-01-09 10:00:00.000+00:00` |
| `usage_end_time` | timestamp | The end time relevant to this usage record. Timezone information is recorded at the end of the value with `+00:00` representing UTC timezone. | `2023-01-09 11:00:00.000+00:00` |
| `usage_date` | date | Date of the usage record, this field can be used for faster aggregation by date | `2023-01-01` |
| `custom_tags` | map | Custom tags associated with the usage record | `{ “env”: “production” }` |
| `usage_unit` | string | Unit this usage is measured in | `DBU` |
| `usage_quantity` | decimal | Number of units consumed for this record | `259.2958` |
| `usage_metadata` | struct | System-provided metadata about the usage, including IDs for compute resources and jobs (if applicable). See [Usage Metadata](#usage-metadata). | See [Usage metadata](#usage-metadata) |
| `identity_metadata` | struct | System-provided metadata about the identities involved in the usage. See [Identity Metadata](#identity-metadata). | See [Identity metadata](#identity-metadata) |
| `record_type` | string | Whether the record is original, a retraction, or a restatement. The value is `ORIGINAL` unless the record is related to a correction. See [Record Type](#record-type). | `ORIGINAL` |
| `ingestion_date` | date | Date the record was ingested into the `usage` table | `2024-01-01` |
| `billing_origin_product` | string | The product that originated the usage. Some products can be billed as different SKUs. For possible values, see [Product](#product). | `JOBS` |
| `product_features` | struct | Details about the specific product features used. See [Product features](#features). | See [Product features](#features) |
| `usage_type` | string | The type of usage attributed to the product or workload for billing purposes. Possible values are `COMPUTE_TIME`, `STORAGE_SPACE`, `NETWORK_BYTE`, `NETWORK_HOUR`, `API_OPERATION`, `TOKEN`, `GPU_TIME`, or `ANSWER`. | `STORAGE_SPACE` |
