---
id: "TOOLS/Databricks/MS_Learn/25_Administration/system_tables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# System tables reference

**Learn page, split into 5 sections** · `landing-page` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about Azure Databricks system tables for monitoring costs, auditing activity, tracking compute, and observing data and AI workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Azure Databricks highly discourages you from moving this data outside the platform because it can expose sensitive data and put your deployment at risk. Due to the nature of system table information, you are reminded that you are responsible to maintain the security, and prevent misuse, of any exported system table information.

System tables provide an Azure Databricks-hosted analytical store of your account's operational data. Use them to monitor costs, audit security events, track compute and job performance, and observe data and AI workloads.

## Sections (read in order)

1. [What are system tables? + Which system tables are available?](<01_What_are_system_tables_Which_syste.md>)
2. [System tables relationships](<02_System_tables_relationships.md>)
3. [Configure system table data retention](<03_Configure_system_table_data_retent.md>)
4. [Considerations for streaming system tables](<04_Considerations_for_streaming_syste.md>)
5. [Known issues](<05_Known_issues.md>)
