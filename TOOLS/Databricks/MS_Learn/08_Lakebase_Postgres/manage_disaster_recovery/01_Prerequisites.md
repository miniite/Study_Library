---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_disaster_recovery/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-disaster-recovery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage disaster recovery - Prerequisites

[← overview](<_index.md>) · [Enable disaster recovery →](<02_Enable_disaster_recovery.md>) · section 1/5 of [Manage disaster recovery](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Enable disaster recovery on a Lakebase project, trigger a failover or failback, and inspect recovery branches after an outage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-disaster-recovery](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **A Lakebase project.**
- **Two Workspaces in different regions.** Workspaces in the same region aren't supported as a replication pair.
- **The Secondary Workspace as an eligible replication target.** The Secondary Workspace must be on your account's list of eligible replication targets. During Private Preview, your Azure Databricks account representative sets this up when they enable disaster recovery.

Note

During Private Preview, provide your account representative with the following so they can set up your replication group:

- Account ID: find it in the [account console](https://accounts.cloud.databricks.com)
- Primary Workspace ID: the Workspace where the primary Lakebase project is located
- Secondary Workspace ID: the Workspace where the secondary Lakebase project runs
- Lakebase Project ID: the project must already exist before disaster recovery can be enabled

To find a Workspace ID, see [Get identifiers for workspace objects](<../../05_Workspace_UI/workspace_details.md#workspace-url>). The Lakebase Project ID is the project's `project_id`, shown in the project list in the Lakebase console.

Disaster recovery works with [customer-managed keys](<../customer_managed_keys.md>) (CMK): CMK-encrypted projects replicate across regions like any other project.
