---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/upgrade/03_Provision_users_groups_and_service"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Upgrade an Azure Databricks workspace to Unity Catalog - Provision users, groups, and service principals to your account

[← Requirements](<02_Requirements.md>) · [Upgrade tables in your Hive metastore to Unity Catalog tables →](<04_Upgrade_tables_in_your_Hive_metast.md>) · section 3/9 of [Upgrade an Azure Databricks workspace to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Learn how to upgrade legacy Azure Databricks workspaces to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unity Catalog references account-level identities. Before you attach a metastore to your workspace, you should do the following:

- If you are using SCIM to provision users, groups, and service principals from your IdP to your workspace, turn it off and set up provisioning to your Azure Databricks account instead. See [Sync identities from your identity provider](<../../25_Administration/users_groups/_index.md>) and [Identities](<../best_practices_4be761/01_Identities.md#identities>).
- Update any automation that has been configured to manage users, groups, and service principals, such as SCIM provisioning connectors and Terraform automation, so that they refer to account endpoints instead of workspace endpoints. See [Account-level and workspace-level SCIM provisioning](<../../25_Administration/scim.md#account-workspace-scim>).

## Convert workspace-local groups to account-level groups

See [Migrate workspace-local groups to account groups](<../../25_Administration/workspace_local_groups.md#migrate>).

## Attach your workspace to a metastore

If your workspace is not enabled for Unity Catalog (attached to a metastore), the next step depends on whether or not you already have a Unity Catalog metastore defined for your workspace region:

- If your account already has a Unity Catalog metastore defined for your workspace region, you can simply attach your workspace to the existing metastore. Go to [Enable a workspace for Unity Catalog](<../enable_workspaces.md>).
- If there is no Unity Catalog metastore defined for your workspace's region, you must create a metastore and then attach the workspace. Go to Go to [Create a Unity Catalog metastore](<../create_metastore/_index.md>).
