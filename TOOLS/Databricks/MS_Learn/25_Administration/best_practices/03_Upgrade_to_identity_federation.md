---
id: "TOOLS/Databricks/MS_Learn/25_Administration/best_practices/03_Upgrade_to_identity_federation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Identity best practices - Upgrade to identity federation

[← Enable identity federation](<02_Enable_identity_federation.md>) · [Assign groups workspace permissions →](<04_Assign_groups_workspace_permission.md>) · section 3/4 of [Identity best practices](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to migrate to identity federation, which enables you to manage all of your users, groups, and service principals in the Azure Databricks account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/best-practices](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you are enabling identity federation on an existing workspace, do the following:

1. Migrate workspace-level SCIM provisioning to the account level

   If you have a workspace-level SCIM provisioning set up your workspace, you should set up account-level SCIM provisioning and turn off the workspace-level SCIM provisioner. Workspace-level SCIM will continue to create and update workspace-local groups. Databricks recommends using account groups instead of workspace-local groups to take advantage of centralized workspace assignment and data access management using Unity Catalog. Workspace-level SCIM also does not recognize account groups that are assigned to your identity federated workspace and workspace-level SCIM API calls will fail if they involve account groups. For more information about how to disable workspace-level SCIM, see [Migrate workspace-level SCIM provisioning to the account level](<../scim.md#migrate>).
2. Convert workspace-local groups to account groups

   Databricks recommends converting your existing workspace-local groups to account groups. See [Migrate workspace-local groups to account groups](<../workspace_local_groups.md#migrate>) for instructions.
