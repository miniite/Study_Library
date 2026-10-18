---
id: "TOOLS/Databricks/MS_Learn/21_Tables/archive_delta/01_When_to_use_archival_support"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/archive-delta"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Archival support in Azure Databricks - When to use archival support

[← overview](<_index.md>) · [Why should you enable archival support? →](<02_Why_should_you_enable_archival_sup.md>) · section 1/7 of [Archival support in Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Archival support in Azure Databricks keeps Delta Lake table queries working when cloud lifecycle policies move older files to archival storage tiers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/archive-delta](https://learn.microsoft.com/en-us/azure/databricks/optimizations/archive-delta); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Enable archival support on a table when all of the following are true:

- You use a lifecycle policy that archives the table's data files based on file creation time.
- Most queries against the table read recent data or filter out archived files.
- Queries that need archived data are infrequent, and you can wait for someone to restore those files in your cloud provider's storage before you rerun the query. See [Restore archived files](#restore).

Don't use archival support if your queries regularly scan the full history of the table. Queries that require archived files fail. Archival support also doesn't work with lifecycle policies based on access time or tags. See [Limitations](#limitations).

## Requirements

Azure Databricks has archival support for only Azure Archive. See [Azure docs on optimizing costs with lifecycle management](https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-overview).
