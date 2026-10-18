---
id: "TOOLS/Databricks/MS_Learn/25_Administration/disaster_recovery/06_Step_3_Prep_workspaces_and_do_a_on"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/disaster-recovery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Disaster recovery - Step 3: Prep workspaces and do a one-time copy

[← Step 2: Choose a process that meets your business needs](<05_Step_2_Choose_a_process_that_meets.md>) · [Step 4: Prepare your data sources →](<07_Step_4_Prepare_your_data_sources.md>) · section 6/8 of [Disaster recovery](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Design and operate a cross-region disaster recovery plan for Azure Databricks workspaces, covering concepts, strategies, tooling, and test procedures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/disaster-recovery](https://learn.microsoft.com/en-us/azure/databricks/admin/disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

First, stand up a secondary Azure Databricks workspace (or workspaces) and its supporting metastore in your chosen secondary region. The secondary workspace must mirror the primary's account, region, and identity configuration before you can replicate data or assets to it.

If you use [managed disaster recovery](<../managed_disaster_recovery/_index.md>), Azure Databricks handles the initial bootstrap of in-scope catalogs and workspace assets when you create a failover group. You don't need to run a one-time copy for those resources. Continue with the rest of this section for any data sources or assets that managed DR doesn't replicate.

For a production workspace running outside managed DR's scope, run a **one-time copy** to sync the passive deployment with the active deployment. This copy handles:

- **Data replication**: Use a cloud replication solution or Delta Deep Clone.
- **Token generation**: Automate replication and future workloads with generated tokens.
- **Workspace replication**: Replicate using the methods in [Step 4: Prepare your data sources](#prepare-data-sources). For comprehensive guidance on exporting workspace configuration, data, and AI/ML assets, see [Export workspace data](<../../26_Security_compliance/export_workspace_data/_index.md>).
- **Workspace validation**: Test the workspace and process to confirm they execute successfully and produce the expected results.

Subsequent syncs run faster than the initial copy, and your tooling logs record what changed and when.
