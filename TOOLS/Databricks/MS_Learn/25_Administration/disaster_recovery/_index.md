---
id: "TOOLS/Databricks/MS_Learn/25_Administration/disaster_recovery"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/disaster-recovery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Disaster recovery

**Learn page, split into 8 sections** · `best-practice` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/disaster-recovery)

<!-- explainer:start -->
> **From Microsoft Learn** - Design and operate a cross-region disaster recovery plan for Azure Databricks workspaces, covering concepts, strategies, tooling, and test procedures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/disaster-recovery](https://learn.microsoft.com/en-us/azure/databricks/admin/disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Disaster recovery (DR) for Azure Databricks replicates workspaces, data, and configurations across cloud regions so your teams keep working when a regional outage takes your primary deployment offline. A complete DR plan covers not only Azure Databricks but the data sources, ingestion tools, BI tools, and schedulers it connects to.

This page covers the concepts, strategies, tooling, and test procedures you need to design and run a cross-region DR solution.

New to DR planning? Start with [Disaster recovery industry terminology](#dr-terminology) for definitions of RPO and RTO.

Important

**Use managed disaster recovery.** Azure Databricks recommends [managed disaster recovery](<../managed_disaster_recovery/_index.md>) for cross-region DR on AWS and Azure. It replicates Unity Catalog metadata, managed table data, and workspace assets on a continuous schedule, provides a stable URL that survives failover, and lets you trigger failover from the account console. No replication scripts to write or maintain. Use the DIY guidance on this page only for resources managed DR doesn't replicate, or if you require active-active topologies, cross-cloud replication, or fine-grained control over the replication pipeline.

## Sections (read in order)

1. [Intra-region high availability guarantees](<01_Intra_region_high_availability_gua.md>)
2. [Terminology](<02_Terminology.md>)
3. [Typical recovery workflow](<03_Typical_recovery_workflow.md>)
4. [Step 1: Understand your business needs](<04_Step_1_Understand_your_business_ne.md>)
5. [Step 2: Choose a process that meets your business needs](<05_Step_2_Choose_a_process_that_meets.md>)
6. [Step 3: Prep workspaces and do a one-time copy](<06_Step_3_Prep_workspaces_and_do_a_on.md>)
7. [Step 4: Prepare your data sources](<07_Step_4_Prepare_your_data_sources.md>)
8. [Step 5: Implement and test your solution](<08_Step_5_Implement_and_test_your_sol.md>)
