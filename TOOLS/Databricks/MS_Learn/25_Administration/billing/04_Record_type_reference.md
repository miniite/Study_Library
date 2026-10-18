---
id: "TOOLS/Databricks/MS_Learn/25_Administration/billing/04_Record_type_reference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/billing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Billable usage system table reference - Record type reference

[← Identity metadata reference](<03_Identity_metadata_reference.md>) · [Billing origin product reference →](<05_Billing_origin_product_reference.md>) · section 4/6 of [Billable usage system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how the billable usage system table works so you can query and monitor usage in your Azure Databricks account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/billing](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/billing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `billing.usage` table supports corrections. Corrections occur when any field of the usage record is incorrect and must be fixed.

When a correction happens, Azure Databricks adds two new records to the table. A retraction record negates the original incorrect record, then a restatement record includes the corrected information. Correction records are identified using the `record_type` field:

- `RETRACTION`: Used to negate the original incorrect usage. All fields are identical to the `ORIGINAL` record except `usage_quantity`, which is a negative value that cancels out the original usage quantity. For example, if the original record's usage quantity was `259.4356`, then the retraction record would have a usage quantity of `-259.4356`.
- `RESTATEMENT`: The record that includes the correct fields and usage quantity.

Typical record availability applies only to records where `record_type` is `ORIGINAL`. It does not apply to `RETRACTION` or `RESTATEMENT` records. See [Record availability](#record-availability).

For example, the following query returns the correct hourly usage quantity related to a `job_id`, even if corrections have been made. By aggregating the usage quantity, the retraction record negates the original record and only the restatement's values are returned.

```sql
SELECT
  usage_metadata.job_id, usage_start_time, usage_end_time,
  SUM(usage_quantity) as usage_quantity
FROM system.billing.usage
GROUP BY ALL
HAVING usage_quantity != 0
```

Note

For corrections where the original usage record should not have been written, a correction may only add a retraction record and no restatement record.
