---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/disaster_recovery/03_Failover_and_failback"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/disaster-recovery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase Disaster Recovery (DR) - Failover and failback

[← Disaster recovery vs. high availability](<02_Disaster_recovery_vs_high_availabi.md>) · [What's not supported →](<04_What_s_not_supported.md>) · section 3/4 of [Lakebase Disaster Recovery (DR)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Lakebase Disaster Recovery (DR) replicates a Lakebase project data to a Secondary Workspace in another region to help give you greater resiliency
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/disaster-recovery](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Failover switches writes from the Primary to the Secondary and promotes the Secondary to be the new Primary. The original Primary stops accepting writes. Because each region has its own endpoints, the new Primary has a different connection string. After a failover, update your application to use the new Primary's connection string, along with a new authentication token, before resuming traffic.

![Failover states: before failover the Primary compute is active (read/write) and the Secondary is idle (standby); after failover the former Primary is stopped and not accepting writes, the Secondary is promoted to the new Primary with active read/write compute, and the application reconnects to the new endpoint](<../../_media/lakebase_dr_failover_240c4a_a1ae51.png>)

Failover is always manual. Because replication is periodic, the data in the Secondary may be behind the Primary, so at any moment it might not have the most recently committed transactions. Promoting it is therefore a business decision: you're choosing to resume service on a slightly stale copy and accept that recent transactions are deferred to a recovery branch until you reconcile them. Lakebase doesn't make that trade-off for you, so a Lakebase Project Admin triggers every failover.

Failback uses the same failover mechanism, run in the opposite direction, once the original primary region recovers and rejoins the replication group as a Secondary. To reach RPO=0 during failback, stop write traffic on the current Primary first, so replication can fully catch up before you fail back.

![Failback states: the original region rejoins as an idle Secondary and catches up via replication, then is promoted back to Primary with active read/write compute; the failover region stops writes, drains until replication catches up, hands the Primary role back, and steps down to an idle Secondary](<../../_media/lakebase_dr_failback_c9e765_726f8c.png>)

## Recovery branches

If a region becomes unavailable before all transactions replicate to the Secondary, those unreplicated transactions are preserved. Lakebase preserves the divergent timeline as a recovery branch on the original Primary. Recovery branches stay hidden until divergence is detected, and become accessible after failback, when the original Primary comes back online. Lakebase then surfaces a notification so you can inspect the divergent timeline. You decide when to reconcile the data, and Lakebase never automatically merges or deletes a recovery branch.

To inspect and reconcile a recovery branch, see [Inspect and reconcile recovery branches](<../manage_disaster_recovery/_index.md>).
