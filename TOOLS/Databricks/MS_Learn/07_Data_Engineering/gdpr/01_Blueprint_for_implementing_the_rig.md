---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/gdpr/01_Blueprint_for_implementing_the_rig"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/gdpr"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Prepare your data for GDPR compliance - Blueprint for implementing the “right to be forgotten”

[← overview](<_index.md>) · [Regularly maintain tables to remove data from historical files →](<02_Regularly_maintain_tables_to_remov.md>) · section 1/5 of [Prepare your data for GDPR compliance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Handle GDPR and CCPA right-to-be-forgotten requests: delete PII from Delta Lake tables, materialized views, and streaming tables, then propagate deletes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/gdpr](https://learn.microsoft.com/en-us/azure/databricks/ldp/gdpr); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following diagram illustrates how to implement the “right to be forgotten.”

![Diagram that illustrates how to implement GDPR compliance.](<../../_media/gdpr_get_started_blueprint_781d15_ca97d8.png>)

## Point deletes with Delta Lake

Delta Lake speeds up point deletes in large data lakes with ACID transactions, allowing you to locate and remove personally identifiable information (PII) in response to consumer GDPR or CCPA requests.

Delta Lake retains table history and makes it available for point-in-time queries and rollbacks. The [VACUUM](<../../21_Tables/vacuum/_index.md>) function removes data files that are no longer referenced by a Delta table and are older than a specified retention threshold, permanently deleting the data. To learn more about defaults and recommendations, see [Work with table history](<../../21_Tables/history/_index.md>).

## Ensure data is deleted when using deletion vectors

For tables with deletion vectors enabled, after deleting records, you must also run `REORG TABLE ... APPLY (PURGE)` to permanently delete underlying records. This includes Delta Lake tables, materialized views, and streaming tables. See [Apply soft-deletes to data files](<../../21_Tables/deletion_vectors.md#purge>).

## Delete data in upstream sources

GDPR and CCPA apply to all data, including data in sources outside of Delta Lake, such as Kafka, files, and databases. In addition to deleting data in Databricks, you must also remember to delete data in upstream sources, such as queues and cloud storage.

Note

Before implementing data deletion workflows, you might need to export workspace data for compliance or backup purposes. See [Export workspace data](<../../26_Security_compliance/export_workspace_data/_index.md>).

## Complete deletion is preferable to obfuscation

You have to choose between deleting data and obfuscating it. Obfuscation can be implemented using pseudonymization, data masking, etc. However, the safest option is complete erasure because, in practice, eliminating the risk of reidentification often requires a complete deletion of PII data.

## Delete data in bronze layer, and then propagate deletions to silver and gold layers

We recommend that you start GDPR and CCPA compliance by deleting data in the bronze layer first, driven by a scheduled job that queries a table of deletion requests. After data is deleted from the bronze layer, changes can be propagated to silver and gold layers.
