---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_disaster_recovery/02_Enable_disaster_recovery"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-disaster-recovery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage disaster recovery - Enable disaster recovery

[← Prerequisites](<01_Prerequisites.md>) · [Trigger a failover →](<03_Trigger_a_failover.md>) · section 2/5 of [Manage disaster recovery](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Enable disaster recovery on a Lakebase project, trigger a failover or failback, and inspect recovery branches after an outage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-disaster-recovery](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A Project Admin turns on replication from the **primary project**, in the Workspace that hosts it.

1. In the Primary Workspace, open your project and select **Settings**.
2. In the **Cross-Workspace Replication** section, confirm the **Primary workspace**. This is set to the Workspace that hosts the project and can't be changed.
3. Under **Secondary**, select the Workspace where the secondary project runs.
4. Select **Save and Enable**.

![The Cross-Workspace Replication section of a Lakebase project's Settings page, showing the Primary workspace, a Secondary workspace picker, and the Save and Enable button](<../../_media/lakebase_dr_enable_cross_workspace_repli_8c074c.png>)

Lakebase creates the replication group and begins periodic replication from the Primary to the Secondary.

In the Secondary Workspace, Lakebase creates a secondary project with the same name as the Primary. To find it, switch to the Secondary Workspace and open the Lakebase console. The new project appears in the **Autoscaling Database Projects** list.

![The Autoscaling Database Projects list in the Secondary Workspace, showing the newly created secondary project with the same name as the primary](<../../_media/lakebase_dr_secondary_project_9bf326_397c49.png>)

The secondary project includes all of the primary project's branches, and each branch has its own regional endpoints. During periodic replication, this secondary project is read-only. Its compute stays idle and you can't connect to it until a failover promotes it. The branch configuration, including compute ranges and high availability, is copied from the Primary so that matching compute can start immediately on failover.
