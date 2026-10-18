---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/manage_storage_credentials/02_Assign_a_storage_credential_to_spe"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-storage-credentials"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage storage credentials - Assign a storage credential to specific workspaces

[← List storage credentials](<01_List_storage_credentials.md>) · [Show grants on a storage credential →](<03_Show_grants_on_a_storage_credentia.md>) · section 2/6 of [Manage storage credentials](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - This article describes administrative tasks for Unity Catalog storage credentials on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-storage-credentials](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-storage-credentials); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, a storage credential is accessible from all of the workspaces in the metastore. This means that if a user has been granted a privilege (such as `CREATE EXTERNAL LOCATION`) on that storage credential, they can exercise that privilege from any workspace attached to the metastore. If you use workspaces to isolate user data access, you may want to allow access to a storage credential only from specific workspaces. This feature is known as workspace binding or storage credential isolation.

Cloud administrators often bind storage credentials to specific workspaces to ensure production credentials are only used to create external locations within production workspaces.

For more information about workspace binding, see [Workspace-catalog binding](<../../27_Unity_Catalog/workspace_catalog_binding.md>).

Note

Workspace bindings are referenced when permissions against storage credentials are exercised. For example, if a user creates an external location using a storage credential, the workspace binding on the storage credential is checked only when the external location is created. After the external location is created, it functions independently of the workspace bindings configured on the storage credential.

### Bind a storage credential to one or more workspaces

To assign a storage credential to specific workspaces, you can use Catalog Explorer or the Databricks CLI.

**Permissions required**: Metastore admin, storage credential owner, or `MANAGE` on the storage credential. To *view* a storage credential's workspace bindings without defining or editing them, you can instead have `READ METADATA` on the storage credential. Defining or editing bindings requires `MANAGE` or ownership.

Note

Regardless of whether the storage credential is assigned to the current workspace, metastore admins can see all storage credentials in a metastore using Catalog Explorer, and storage credential owners can see all storage credentials that they own in a metastore. Storage credentials that are not assigned to the workspace appear unavailable.

#### Catalog Explorer

1. Log in to a workspace that is linked to the metastore.
2. In the sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
3. Click **Connect** > **Credentials**.
4. Select the storage credential and go to the **Workspaces** tab.
5. On the **Workspaces** tab, clear the **All workspaces have access** checkbox.

   If your storage credential is already bound to one or more workspaces, this checkbox is already cleared.
6. Click **Assign to workspaces** and enter or find the workspaces you want to assign.

To revoke access, go to the **Workspaces** tab, select the workspace, and click **Revoke**. To allow access from all workspaces, select the **All workspaces have access** checkbox.

#### CLI

There are two [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) command groups and two steps required to assign a storage credential to a workspace.

In the following examples, replace `<profile-name>` with the name of your Azure Databricks authentication configuration profile. It should include the value of a personal access token, in addition to the workspace instance name and workspace ID of the workspace where you generated the personal access token. See [Personal access token authentication (legacy)](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/authentication#token-auth).

1. Use the `storage-credentials` command group's `update` command to set the storage credential's `isolation mode` to `ISOLATED`:

   ```bash
   databricks storage-credentials update <my-storage-credential> \
   --isolation-mode ISOLATED \
   --profile <profile-name>
   ```

   The default `isolation-mode` is `OPEN` to all workspaces attached to the metastore.
2. Use the `workspace-bindings` command group's `update-bindings` command to assign the workspaces to the storage credential:

   ```bash
   databricks workspace-bindings update-bindings storage-credential <my-storage-credential> \
   --json '{
     "add": [{"workspace_id": <workspace-id>}...],
     "remove": [{"workspace_id": <workspace-id>}...]
   }' --profile <profile-name>
   ```

   Use the `"add"` and `"remove"` properties to add or remove workspace bindings.

   Note

   Read-only binding (`BINDING_TYPE_READ_ONLY`) is not available for storage credentials. Therefore there is no reason to set `binding_type` for the storage credentials binding.

To list all workspace assignments for a storage credential, use the `workspace-bindings` command group's `get-bindings` command:

```bash
databricks workspace-bindings get-bindings storage-credential <my-storage-credential> \
--profile <profile-name>
```

### Unbind a storage credential from a workspace

Instructions for revoking workspace access to a storage credential using Catalog Explorer or the `workspace-bindings` CLI command group are included in [Bind a storage credential to one or more workspaces](#bind).
