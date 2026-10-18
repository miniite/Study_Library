---
id: "TOOLS/Databricks/MS_Learn/21_Tables/archive_delta"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/archive-delta"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Archival support in Azure Databricks

**Learn page, split into 7 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/optimizations/archive-delta)

<!-- explainer:start -->
> **From Microsoft Learn** - Archival support in Azure Databricks keeps Delta Lake table queries working when cloud lifecycle policies move older files to archival storage tiers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/archive-delta](https://learn.microsoft.com/en-us/azure/databricks/optimizations/archive-delta); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in Public Preview for Databricks Runtime 13.3 LTS and above.

With archival support in Azure Databricks, you can use cloud-based lifecycle policies on cloud object storage that contains Delta Lake tables. Enabling archival support on a Delta Lake table effectively tells Azure Databricks to ignore files that are older than the specified period in the table.

Cloud lifecycle policies reduce storage costs by moving older files to an archival storage tier. Without archival support, a lifecycle policy can break queries against a Delta Lake table, because the data files that the queries read are no longer available. See [Why should you enable archival support?](#why-should-you-enable-archival-support).

## Sections (read in order)

1. [When to use archival support](<01_When_to_use_archival_support.md>)
2. [Why should you enable archival support?](<02_Why_should_you_enable_archival_sup.md>)
3. [Early failure and error messages](<03_Early_failure_and_error_messages.md>)
4. [Enable archival support](<04_Enable_archival_support.md>)
5. [Show archived files](<05_Show_archived_files.md>)
6. [Limitations](<06_Limitations.md>)
7. [Change the lifecycle management transition rule](<07_Change_the_lifecycle_management_tr.md>)
