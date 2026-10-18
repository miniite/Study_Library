---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/manage_metastore/01_Enable_a_metastore_to_be_automatic"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-metastore"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage Unity Catalog metastores - Enable a metastore to be automatically assigned to new workspaces

[← overview](<_index.md>) · [Add managed storage to an existing metastore →](<02_Add_managed_storage_to_an_existing.md>) · section 1/4 of [Manage Unity Catalog metastores](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to update, delete, and manage the behavior of Unity Catalog metastores in your Azure Databricks account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-metastore](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-metastore); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To assign an existing Unity Catalog metastore automatically to new workspaces in that metastore's region, an account admin can enable workspace auto-assignment for the metastore. If this setting is not selected, the admin who creates a workspace in the same region as the metastore must manually enable the workspace for Unity Catalog and select the metastore from a drop-down.

Before an account admin enables this option, they should be sure to understand the following impacts on new workspaces:

- A *workspace catalog* will be created, and all workspace users will have the privileges required to create objects in it. See [Get started with Unity Catalog](<../get_started.md>).
- Workspace admins will have the permissions required to create metastore-level securable objects, like catalogs and external locations. See [Workspace admin privileges when workspaces are enabled for Unity Catalog automatically](<../admin_privileges/_index.md>).
- If metastore-level storage is already enabled for the metastore, the workspace will be able to use that storage. See [Specify a managed storage location in Unity Catalog](<../../06_Data_guides/managed_storage.md>).
- If a metastore admin is defined for the metastore, they will be able to manage access to all securable objects in all workspaces attached to the metastore. See [Metastore admins](<../admin_privileges/04_Metastore_admins.md#metastore-admins>).
- The OpenSharing setting (enabled or disabled) for the metastore will apply to all workspaces attached to the metastore. See [Set up OpenSharing for your account (for providers)](<../../10_Data_sharing/set_up.md>).

To enable automatic assignment:

1. As an account admin, go to the Azure Databricks account console.
2. Click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
3. Select your metastore.
4. On the **Configuration** tab, under **Workspace assignment**, select **Automatically assign new workspaces in `<region>` to this metastore**.
5. On the confirmation dialog, click **Enable auto-assignment**.
