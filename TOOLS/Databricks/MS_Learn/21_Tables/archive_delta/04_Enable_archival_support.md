---
id: "TOOLS/Databricks/MS_Learn/21_Tables/archive_delta/04_Enable_archival_support"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/archive-delta"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Archival support in Azure Databricks - Enable archival support

[← Early failure and error messages](<03_Early_failure_and_error_messages.md>) · [Show archived files →](<05_Show_archived_files.md>) · section 4/7 of [Archival support in Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Archival support in Azure Databricks keeps Delta Lake table queries working when cloud lifecycle policies move older files to archival storage tiers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/archive-delta](https://learn.microsoft.com/en-us/azure/databricks/optimizations/archive-delta); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You enable archival support for Delta Lake tables by manually specifying the archival interval configured in the underlying cloud lifecycle management policy.

```sql
ALTER TABLE <table_name> SET TBLPROPERTIES(delta.timeUntilArchived = 'X days');
```

Setting a `timeUntilArchived` time tells Azure Databricks to ignore files in your Delta Lake table that are older than the specified time period. This setting is separate from your cloud account’s lifecycle policies. Changes to one do not affect the other. If you update the lifecycle policy in your cloud account, you must also update the archival setting on your Delta Lake table. See [Change the lifecycle management transition rule](#change-rule).

When you set a new lifecycle policy in your cloud account, it can take up to 24 hours for changes to take effect. See [Lifecycle management policy execution](https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-overview#policy-execution).

If you enable this setting without lifecycle policies set for your cloud object storage, archival support allows queries to succeed, and results include data from the files marked for archival. See [How does Azure Databricks sample for restored data?](#sampling).

Warning

Your cloud lifecycle policy must not archive the Delta transaction log (`_delta_log/` directory). See [Limitations](#limitations).

Important

Archival support relies entirely on compatible Azure Databricks compute environments and only works for Delta Lake tables. Configuring archival support does not change behavior, compatibility, or support in OSS Delta Lake clients or Databricks Runtime 12.2 LTS and below.
