---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/gdpr"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/gdpr"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Prepare your data for GDPR compliance

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/gdpr)

<!-- explainer:start -->
> **From Microsoft Learn** - Handle GDPR and CCPA right-to-be-forgotten requests: delete PII from Delta Lake tables, materialized views, and streaming tables, then propagate deletes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/gdpr](https://learn.microsoft.com/en-us/azure/databricks/ldp/gdpr); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The General Data Protection Regulation (GDPR) and California Consumer Privacy Act (CCPA) are privacy and data security regulations that require companies to permanently and completely delete all personally identifiable information (PII) collected about a customer upon their explicit request. Also known as the “right to be forgotten” (RTBF) or “right to data erasure”, deletion requests must be executed during a specified period (for example, within one calendar month).

To implement RTBF on data stored in Azure Databricks, the example in this article models datasets for an e-commerce company and shows how to delete data in source tables and propagate those changes to downstream tables.

## Sections (read in order)

1. [Blueprint for implementing the “right to be forgotten”](<01_Blueprint_for_implementing_the_rig.md>)
2. [Regularly maintain tables to remove data from historical files](<02_Regularly_maintain_tables_to_remov.md>)
3. [Delete PII data from the bronze layer](<03_Delete_PII_data_from_the_bronze_la.md>)
4. [Propagate changes from bronze to silver and gold layers](<04_Propagate_changes_from_bronze_to_s.md>)
5. [Example: GDPR and CCPA compliance for an e-commerce company](<05_Example_GDPR_and_CCPA_compliance_f.md>)
