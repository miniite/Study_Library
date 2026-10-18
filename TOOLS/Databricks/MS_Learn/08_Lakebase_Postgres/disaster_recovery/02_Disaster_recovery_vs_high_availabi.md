---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/disaster_recovery/02_Disaster_recovery_vs_high_availabi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/disaster-recovery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase Disaster Recovery (DR) - Disaster recovery vs. high availability

[← How disaster recovery works](<01_How_disaster_recovery_works.md>) · [Failover and failback →](<03_Failover_and_failback.md>) · section 2/4 of [Lakebase Disaster Recovery (DR)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Lakebase Disaster Recovery (DR) replicates a Lakebase project data to a Secondary Workspace in another region to help give you greater resiliency
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/disaster-recovery](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Disaster recovery and [high availability](<../high_availability/_index.md>) protect against different failure domains, and most production workloads use both. High availability keeps redundant compute running, so a compute or availability zone failure doesn't take your database offline. Disaster recovery keeps a replicated copy of your data in another region, so you can resume your Lakebase operations in case of a regional failure.

You can combine high availability and disaster recovery for production and critical applications to build a more resilient deployment model for your Lakebase project.

|  | High availability | Disaster recovery |
| --- | --- | --- |
| Protects against | Compute or availability zone failure within a region | Regional impairments, including outages |
| Scope | Across availability zones in one region | Across regions |
| Redundant resource | Standby compute instances, already running in other zones | A replicated data copy in a Secondary Workspace |
| Standby compute | Always running, ready to take over instantly | Periodic mode: idle until failover, so you don't pay for standby compute |
| Data loss on failover | None (RPO = 0), replication is synchronous | Data is reserved in the primary region; data may be inconsistent until later reconciled through recovery branches |
| Trigger | Automatic | Manual (you can choose to automate it, based on your requirements) |
| Application impact | Reconnect to the same connection string | Reconnect using the new primary region's connection string |

Your high availability configuration is copied to the secondary project as part of the replication group, so high availability is preserved after a failover. You don't need to reconfigure it on the new Primary.
