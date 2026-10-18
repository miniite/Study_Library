---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/disaster_recovery/01_How_disaster_recovery_works"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/disaster-recovery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase Disaster Recovery (DR) - How disaster recovery works

[← overview](<_index.md>) · [Disaster recovery vs. high availability →](<02_Disaster_recovery_vs_high_availabi.md>) · section 1/4 of [Lakebase Disaster Recovery (DR)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Lakebase Disaster Recovery (DR) replicates a Lakebase project data to a Secondary Workspace in another region to help give you greater resiliency
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/disaster-recovery](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Disaster recovery pairs your project's Primary Workspace with a Secondary Workspace in another region, forming a replication group. Lakebase periodically replicates committed data from the Primary to the Secondary. The Secondary's compute stays idle until a failover, so you aren't paying for an always-on standby. Replication happens at the storage layer, so the Secondary's compute doesn't need to run to receive replicated data.

Lakebase exposes a replication lag metric that shows how far the Secondary is behind the Primary. Lag tells you how much data you'd lose if you failed over right now, and it's how you confirm that replication has fully caught up (RPO=0) before a planned failback.

![Disaster recovery topology: an active compute in the Primary Workspace (region A) serves read/write traffic to the application and periodically replicates to an idle standby compute in the Secondary Workspace (region B), which is promoted to active on failover](<../../_media/lakebase_dr_overview_ae8079_a24259.png>)
