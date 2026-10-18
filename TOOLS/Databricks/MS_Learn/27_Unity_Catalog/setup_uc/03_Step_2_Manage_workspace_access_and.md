---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/setup_uc/03_Step_2_Manage_workspace_access_and"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/setup-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog setup guide - Step 2: Manage workspace access and identities

[← Step 1: Confirm that your workspace is enabled for Unity Catalog](<02_Step_1_Confirm_that_your_workspace.md>) · [Step 3: Create Unity Catalog-compliant compute →](<04_Step_3_Create_Unity_Catalog_compli.md>) · section 3/8 of [Unity Catalog setup guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Learn how to set up Unity Catalog in a new Azure Databricks workspace. Configure admin roles, users, compute, and permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/setup-uc](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/setup-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Workspace admins can add users and groups, assign admin roles, and manage service principals.

### Add users

Add individual users who need access to this workspace. For instructions, see [Manage users](<../../25_Administration/users/_index.md>).

### Organize users into groups

Databricks recommends managing access through groups rather than individual users. Granting privileges to a group applies them to all members, which reduces administrative overhead as your team grows.

- **If your organization already has groups in an identity provider (IdP)**: Sync them to Azure Databricks using automatic identity management or SCIM provisioning so that group membership stays in sync automatically. See [Automatic identity management](<../../25_Administration/automatic_identity_management/_index.md>).
- **If you don't have groups yet**: As a workspace admin, create account-level groups by navigating to **Settings** > **Identity and access** > **Manage** next to **Groups**. See [Manage groups](<../../25_Administration/manage_groups/_index.md>).

### Assign admin roles

[Workspace admins](<../admin_privileges/03_Workspace_admins.md#workspace-admins>) can perform most day-to-day administrative tasks: adding and removing users, managing compute, configuring workspace settings, and granting access to data. This role is appropriate for members of a central data platform or IT team who are responsible for maintaining the workspace. Be selective about who receives this role. Workspace admins have broad access to workspace resources and settings.

Usually, the workspace admin role is the only administrator role you need to assign. Optionally, you can assign [metastore admins](<../admin_privileges/04_Metastore_admins.md#metastore-admins>) for special use cases. For example, you might assign this role to a dedicated data governance team or a small group of senior platform engineers if you need to:

- Delegate catalog creation to non-workspace admins.
- Manage the init script and JAR [allowlist](<../../18_Compute/allowlist.md>).
- Receive shared data through [OpenSharing](<../../10_Data_sharing/read_data_databricks/_index.md>).
- Transfer object ownership when a team member leaves.

For instructions on assigning these roles, see [Admin privileges in Unity Catalog](<../admin_privileges/_index.md>).
