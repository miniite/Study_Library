---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/upgrade/02_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Upgrade an Azure Databricks workspace to Unity Catalog - Requirements

[← Overview of upgrade steps](<01_Overview_of_upgrade_steps.md>) · [Provision users, groups, and service principals to your account →](<03_Provision_users_groups_and_service.md>) · section 2/9 of [Upgrade an Azure Databricks workspace to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Learn how to upgrade legacy Azure Databricks workspaces to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you begin, you should familiarize yourself with the basic Unity Catalog concepts, including metastores and managed storage. See [What is Unity Catalog?](<../unity_catalog.md>).

You should also confirm that you meet the following requirements:

- For most setup steps, you must be an Azure Databricks account admin. For any task that follows for which there are other permission requirements, they are listed in the task-specific documentation.

  The first Azure Databricks account admin must be a Microsoft Entra ID Global Administrator at the time that they first log in to the Azure Databricks account console. Upon first login, that user becomes an Azure Databricks account admin and no longer needs the Microsoft Entra ID Global Administrator role to access the Azure Databricks account. The first account admin can assign users in the Microsoft Entra ID tenant as additional account admins (who can themselves assign more account admins). Additional account admins do not require specific roles in Microsoft Entra ID.
- The workspaces that you attach to the metastore must be on the Azure Databricks [Premium plan](https://databricks.com/product/pricing/platform-addons).

### Upgrade to Unity Catalog demos

Watch the following short, guided demos to see key upgrade tasks in action. Each demo covers a specific step and links to detailed documentation where applicable.

- [Convert workspace-local groups to account-level groups](https://app.getreprise.com/launch/myM3VNn/)
- Upgrade tables in your Hive metastore to Unity Catalog tables
  - [Upgrade foreign tables to managed tables using `SET MANAGED`](https://www.youtube.com/watch?v=0suBlnwHLUY)
  - [Upgrade external tables using `SYNC`](https://app.getreprise.com/launch/m6ErK0n/).
  - [Upgrade managed tables using `SYNC`](https://app.getreprise.com/launch/MXxjgN6/).
  - [Upgrade managed tables using `CREATE TABLE AS SELECT`](https://app.getreprise.com/launch/dyRBKBy/)
- Update compute for Unity Catalog
  - [All-purpose compute](https://app.getreprise.com/launch/MXxj186/)
  - [SQL warehouses](https://app.getreprise.com/launch/V6WabBX/)
- [Update queries and jobs to work with your upgraded tables](https://app.getreprise.com/launch/m6ErgVn/)

Alternatively, you can follow the demo [Use UCX to upgrade to Unity Catalog](https://app.getreprise.com/launch/96m2d3n/).
