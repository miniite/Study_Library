---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/disaster_recovery/04_What_s_not_supported"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/disaster-recovery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase Disaster Recovery (DR) - What's not supported

[← Failover and failback](<03_Failover_and_failback.md>) · [overview ↑](<_index.md>) · section 4/4 of [Lakebase Disaster Recovery (DR)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Lakebase Disaster Recovery (DR) replicates a Lakebase project data to a Secondary Workspace in another region to help give you greater resiliency
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/disaster-recovery](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table lists features and configurations that are limited or not yet available during Private Preview. Some are planned for a later release, and others are out of scope for disaster recovery.

| Feature | Status |
| --- | --- |
| CLI and API | Preview APIs are available but subject to change during the Private Preview. |
| Cross-region read replicas | Not yet available. The Secondary's compute stays idle in periodic mode and can't serve reads until a failover. |
| Switchover (RPO=0 controlled failover) | Not yet supported. You must plan for a controlled failover. |
| Global endpoint | Not yet supported. You must manage connecting to the regional endpoints after a failover. |
| Same-region, cross-Workspace replication | Not supported. The Primary and Secondary must be in different regions. |
| PrivateLink | Not yet supported. Replication traffic between the Primary and Secondary Workspaces travels over the public internet, encrypted in transit. |

## Lakehouse integrations on failover

Synced tables and Lakebase CDF pipelines both terminate on failover and don't resume automatically. Reconfigure them manually after a failover. The data they handle behaves differently:

- **[Synced tables](<../sync_tables/_index.md>)** (lakehouse to Lakebase). The synced data is replicated to the secondary project, so it's present on the new Primary after failover. Only the pipeline needs to be reconfigured.
- **[Lakebase CDF](<../lakebase_cdf/_index.md>)** (Lakebase to lakehouse). The Delta data isn't replicated, because disaster recovery doesn't replicate Delta tables.

## Additional resources

- [Manage disaster recovery](<../manage_disaster_recovery/_index.md>) to enable disaster recovery and trigger a failover
- [High availability](<../high_availability/_index.md>) for in-region automatic failover
- [Database branches](<../branches/_index.md>) to understand how recovery branches relate to regular branches
