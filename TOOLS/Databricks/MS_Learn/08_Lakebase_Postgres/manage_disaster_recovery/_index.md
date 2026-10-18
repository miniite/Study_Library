---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_disaster_recovery"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-disaster-recovery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage disaster recovery

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-disaster-recovery)

<!-- explainer:start -->
> **From Microsoft Learn** - Enable disaster recovery on a Lakebase project, trigger a failover or failback, and inspect recovery branches after an outage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-disaster-recovery](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Disaster recovery is in [Private Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). During Private Preview, it provides cross-region replication, and you manage it from the project's settings in the UI. To enable it for your account, ask your workspace admin to reach out to your Azure Databricks account representative.

**During the Private Preview, disaster recovery is not intended for production use.**

This guide covers enabling disaster recovery for a project, triggering a failover or failback, and inspecting recovery branches. For background on how disaster recovery works and how it differs from high availability, see [Disaster recovery](<../disaster_recovery/_index.md>).

Only a Lakebase Project Admin (someone with the [`CAN_MANAGE` Access Control List (ACL)](<../manage_project_permissions/_index.md>)) can enable or disable disaster recovery, or trigger a failover. To see who has `CAN_MANAGE`, check the **Project permissions** section of the project's [settings](<../manage_project_permissions/_index.md>).

Disaster recovery spans two Workspaces, so each task is performed in a specific one:

| Task | Where you perform it |
| --- | --- |
| Enable or disable | The primary project, in the Primary Workspace |
| Trigger a failover | The secondary project, in the Secondary Workspace |
| Fail back | The original primary project, in the original Primary Workspace (now the Secondary) |
| Inspect recovery branches | The original primary project, in the original Primary Workspace, after failback |

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Enable disaster recovery](<02_Enable_disaster_recovery.md>)
3. [Trigger a failover](<03_Trigger_a_failover.md>)
4. [Fail back to your original region](<04_Fail_back_to_your_original_region.md>)
5. [Inspect and reconcile recovery branches](<05_Inspect_and_reconcile_recovery_bra.md>)
