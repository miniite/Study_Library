---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/high_availability"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/high-availability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# High availability

**Learn page, split into 4 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/high-availability)

<!-- explainer:start -->
> **From Microsoft Learn** - High availability pairs a primary compute with secondary compute instances across availability zones for automatic failover and high availability.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/high-availability](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/high-availability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

High availability pairs a primary read/write compute with one or more secondary compute instances distributed across availability zones. When the primary becomes unavailable, a secondary compute instance is automatically promoted and your application continues from the last committed transaction. Your connection string remains unchanged.

![High availability topology showing two connection strings routing to the primary and secondary compute instances in separate availability zones, all reading from shared storage](<../../_media/ha_group_architecture_fae89b_74c481.png>)

Note

High availability configures compute redundancy only. Lakebase storage is highly available regardless of your HA setting. See [Storage architecture](<../storage_architecture.md>).

## Sections (read in order)

1. [How high availability works](<01_How_high_availability_works.md>)
2. [Failover behavior](<02_Failover_behavior.md>)
3. [Connection strings](<03_Connection_strings.md>)
4. [Best practices](<04_Best_practices.md>)
