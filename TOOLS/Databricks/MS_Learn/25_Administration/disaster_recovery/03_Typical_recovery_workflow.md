---
id: "TOOLS/Databricks/MS_Learn/25_Administration/disaster_recovery/03_Typical_recovery_workflow"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/disaster-recovery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Disaster recovery - Typical recovery workflow

[← Terminology](<02_Terminology.md>) · [Step 1: Understand your business needs →](<04_Step_1_Understand_your_business_ne.md>) · section 3/8 of [Disaster recovery](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Design and operate a cross-region disaster recovery plan for Azure Databricks workspaces, covering concepts, strategies, tooling, and test procedures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/disaster-recovery](https://learn.microsoft.com/en-us/azure/databricks/admin/disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A Azure Databricks DR scenario typically plays out as follows:

1. A failure hits a critical service in your primary region: a data source, a network, or another dependency the Azure Databricks deployment relies on.
2. You investigate with your cloud provider.
3. If the wait is unacceptable, you decide to fail over to your secondary region.
4. Confirm the same problem doesn't affect your secondary region.
5. Fail over (for detailed steps, see [Test failover](#failover)):
   1. Stop all workspace activity. Users stop workloads and back up recent changes where possible. Jobs shut down (if the outage hasn't already failed them).
   2. Run the secondary-region recovery procedure to update routing and redirect connections and network traffic.
   3. Repoint downstream systems (BI tools, schedulers, third-party integrations) to the secondary workspace and resume their connections.
   4. After testing, declare the secondary region operational. Users log in to the now-active deployment, and you retrigger scheduled or delayed jobs.
6. After the primary-region issue is mitigated, confirm the fix.
7. Fail back (for details, see [Test restore (failback)](#failback)):
   1. Stop all work in the secondary region.
   2. Run the primary-region recovery procedure to redirect routing back.
   3. Replicate any new data back to the primary region. Minimize what needs to replicate. For example, read-only jobs that ran in the secondary deployment might not require write-back.
   4. Test the primary-region deployment.
   5. Declare the primary region active and resume production workloads.

Important

Some data loss can occur during these steps. Define how much loss is acceptable for your organization, and how you mitigate it.
