---
id: "TOOLS/Databricks/MS_Learn/25_Administration/managed_disaster_recovery"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Managed disaster recovery

**Learn page, split into 11 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery)

<!-- explainer:start -->
> **From Microsoft Learn** - Use managed disaster recovery to replicate your Azure Databricks deployment across regions and fail over from the account console.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery](https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Managed disaster recovery (DR) replicates your Azure Databricks deployment to a secondary region so you can recover from a regional outage in minutes. Azure Databricks manages the replication pipeline, the state of the replicated catalogs in the secondary, and the failover process. You do not write or maintain replication scripts.

For the manual approach to disaster recovery, including general DR concepts and best practices, see [Disaster recovery](<../disaster_recovery/_index.md>).

Important

Managed DR is gated. Apply for access through your Azure Databricks account team. Azure Databricks enables managed DR on your account after you are accepted.

## Sections (read in order)

1. [What is managed disaster recovery?](<01_What_is_managed_disaster_recovery.md>)
2. [What gets replicated](<02_What_gets_replicated.md>)
3. [Configuration prerequisites](<03_Configuration_prerequisites.md>)
4. [Optional: stable URL](<04_Optional_stable_URL.md>)
5. [Set up replication](<05_Set_up_replication.md>)
6. [Resources created by managed DR](<06_Resources_created_by_managed_DR.md>)
7. [Deploy with Databricks Asset Bundles and Terraform](<07_Deploy_with_Databricks_Asset_Bundl.md>)
8. [Monitor replication](<08_Monitor_replication.md>)
9. [Fail over and fail back](<09_Fail_over_and_fail_back.md>)
10. [Limitations](<10_Limitations.md>)
11. [Reference](<11_Reference.md>)
