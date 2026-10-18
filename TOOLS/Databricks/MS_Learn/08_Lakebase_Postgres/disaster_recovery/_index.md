---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/disaster_recovery"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/disaster-recovery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase Disaster Recovery (DR)

**Learn page, split into 4 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/disaster-recovery)

<!-- explainer:start -->
> **From Microsoft Learn** - Lakebase Disaster Recovery (DR) replicates a Lakebase project data to a Secondary Workspace in another region to help give you greater resiliency
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/disaster-recovery](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Disaster recovery is in [Private Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). During Private Preview, it provides cross-region replication. To enable disaster recovery for your account, ask your workspace admin to reach out to your Azure Databricks account representative.

**During the Private Preview, disaster recovery is not intended for production use.**

Lakebase Disaster Recovery (DR) replicates the data in your project to a Secondary Workspace in a different region, protecting against full region failures, including outages, rather than a single compute failure or availability zone (AZ) failure. Lakebase currently offers periodic replication, which synchronizes your data into another region without having to run additional compute. Periodic mode is for use cases where you need to protect against regional outages, but your use case isn't as sensitive to regional unavailability (for example, RPO windows in the minutes range). You must manually trigger a failover if you want to promote a secondary project to become a primary, though you can choose to build scripts for this behavior.

This page explains how Lakebase Disaster Recovery works. To enable it and trigger a failover or failback, see [Manage disaster recovery](<../manage_disaster_recovery/_index.md>).

During the Private Preview, you manage disaster recovery from the project's settings in the UI. Disaster recovery APIs are available but subject to change.

## Sections (read in order)

1. [How disaster recovery works](<01_How_disaster_recovery_works.md>)
2. [Disaster recovery vs. high availability](<02_Disaster_recovery_vs_high_availabi.md>)
3. [Failover and failback](<03_Failover_and_failback.md>)
4. [What's not supported](<04_What_s_not_supported.md>)
