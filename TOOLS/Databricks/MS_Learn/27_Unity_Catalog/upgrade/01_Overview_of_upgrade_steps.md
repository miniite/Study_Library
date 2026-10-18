---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/upgrade/01_Overview_of_upgrade_steps"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Upgrade an Azure Databricks workspace to Unity Catalog - Overview of upgrade steps

[← overview](<_index.md>) · [Requirements →](<02_Requirements.md>) · section 1/9 of [Upgrade an Azure Databricks workspace to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Learn how to upgrade legacy Azure Databricks workspaces to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To upgrade to Unity Catalog, you must:

1. Provision identities (users, groups, and service principals) directly to your Azure Databricks account, if you aren't doing so already. Turn off any workspace-level identity provisioning.
2. Convert any workspace-local groups to account-level groups. Unity Catalog centralizes identity management at the account level.
3. Attach the workspace to a Unity Catalog metastore. If no metastore exists for your workspace region, an account admin must create one.
4. Upgrade tables and views managed in Hive metastore to Unity Catalog.
5. Grant account-level users, groups, or service principals access to the upgraded tables.
6. Update queries and jobs to reference the new Unity Catalog tables instead of the old Hive metastore tables.
7. Migrate files, notebooks, and scripts from DBFS.
8. Upgrade active compute resources to supported Databricks Runtime versions.
9. Disable access to legacy features in your workspaces. See [Disable access to legacy features in your workspaces](#disable-legacy).

UCX, a Databricks Labs project, provides tools that help you upgrade your non-Unity-Catalog workspace to Unity Catalog. UCX is a good choice for larger-scale migrations. See [Use the UCX utilities to upgrade your workspace to Unity Catalog](<../ucx/_index.md>).
