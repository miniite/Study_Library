---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/manage_external_locations/03_Assign_an_external_location_to_spe"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage external locations - Assign an external location to specific workspaces

[← Grant permissions on an external location](<02_Grant_permissions_on_an_external_l.md>) · [Mark an external location as read-only →](<04_Mark_an_external_location_as_read.md>) · section 3/13 of [Manage external locations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/13)** - This article describes administration tasks for Unity Catalog external locations on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, an external location is accessible from all of the workspaces in the metastore. This means that if a user has been granted a privilege (such as `READ FILES`) on that external location, they can exercise that privilege from any workspace attached to the metastore. If you use workspaces to isolate user data access, you might want to allow access to an external location only from specific workspaces. This feature is known as workspace binding or external location isolation.

Typical use cases for binding an external location to specific workspaces include:

- Ensuring that data engineers who have the `CREATE EXTERNAL TABLE` privilege on an external location that contains production data can create external tables on that location only in a production workspace.
- Ensuring that data engineers who have the `READ FILES` privilege on an external location that contains sensitive data can only use specific workspaces to access that data.

For more information about how to restrict other types of data access by workspace, see [Workspace-catalog binding](<../../27_Unity_Catalog/workspace_catalog_binding.md>).

Important

Workspace bindings are referenced at the point when privileges against the external location are exercised. For example, if a user creates an external table by issuing the statement `CREATE TABLE myCat.mySch.myTable LOCATION 'abfss://my-container-name@storage-account-name.dfs.core.windows.net/finance'` from the `myWorkspace` workspace, the following workspace binding checks are performed in addition to regular user privilege checks:

- Is the external location covering `'abfss://my-container-name@storage-account-name.dfs.core.windows.net/finance'` bound to `myWorkspace`?
- Is the catalog `myCat` bound to `myWorkspace` with access level `Read & Write`?

If the external location is subsequently unbound from `myWorkspace`, then the external table continues to function.

This feature also allows you to populate a catalog from a central workspace and make it available to other workspaces using catalog bindings, without also having to make the external location available in those other workspaces.

### Bind an external location to one or more workspaces

To assign an external location to specific workspaces, you can use Catalog Explorer or the Databricks CLI.

**Permissions required**: Metastore admin, external location owner, or `MANAGE` on the external location. To *view* an external location's workspace bindings without defining or editing them, you can instead have `READ METADATA` on the external location. Defining or editing bindings requires `MANAGE` or ownership.

Note

Metastore admins can see all external locations in a metastore using Catalog Explorer—and external location owners can see all external locations that they own in a metastore—regardless of whether the external location is assigned to the current workspace. External locations that are not assigned to the workspace appear grayed out.

#### Catalog Explorer

1. Log in to a workspace that is linked to the metastore.
2. In the sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
3. Click **Connect** > **External Locations**.
4. Select the external location and go to the **Workspaces** tab.
5. On the **Workspaces** tab, clear the **All workspaces have access** checkbox.

   If your external location is already bound to one or more workspaces, this checkbox is already cleared.
6. Click **Assign to workspaces** and enter or find the workspaces you want to assign.

To revoke access, go to the **Workspaces** tab, select the workspace, and click **Revoke**. To allow access from all workspaces, select the **All workspaces have access** checkbox.

#### CLI

There are two [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) command groups and two steps required to assign an external location to a workspace.

In the following examples, replace `<profile-name>` with the name of your Azure Databricks authentication configuration profile. It should include the value of a personal access token, in addition to the workspace instance name and workspace ID of the workspace where you generated the personal access token. See [Personal access token authentication (legacy)](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/authentication#token-auth).

1. Use the `external-locations` command group's `update` command to set the external location's `isolation mode` to `ISOLATED`:

   ```bash
   databricks external-locations update <my-location> \
   --isolation-mode ISOLATED \
   --profile <profile-name>
   ```

   The default `isolation-mode` is `OPEN` to all workspaces attached to the metastore.
2. Use the `workspace-bindings` command group's `update-bindings` command to assign the workspaces to the external location:

   ```bash
   databricks workspace-bindings update-bindings external-location <my-location> \
   --json '{
     "add": [{"workspace_id": <workspace-id>}...],
     "remove": [{"workspace_id": <workspace-id>}...]
   }' --profile <profile-name>
   ```

   Use the `"add"` and `"remove"` properties to add or remove workspace bindings.

   Note

   Read-only binding (`BINDING_TYPE_READ_ONLY`) is not available for external locations. Therefore there is no reason to set `binding_type` for the external locations binding.

To list all workspace assignments for an external location, use the `workspace-bindings` command group's `get-bindings` command:

```bash
databricks workspace-bindings get-bindings external-location <my-location> \
--profile <profile-name>
```

See also [Workspace Bindings](https://docs.databricks.com/api/workspace/workspacebindings) in the REST API reference.

### Unbind an external location from a workspace

Instructions for revoking workspace access to an external location using Catalog Explorer or the `workspace-bindings` CLI command group are included in [Bind an external location to one or more workspaces](#bind).

### Change the owner of an external location

An external location's creator is its initial owner. To change the owner to a different account-level user or group, you can use Catalog Explorer or a SQL command.

**Permissions required**: External location owner or a user with the `MANAGE` privilege.

#### Catalog Explorer

1. In the sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click **Connect** > **External Locations**.
3. Click the name of an external location.
4. Click ![Edit icon](<../../_media/pencil_edit_icon_2356a2_b48961.png>) next to **Owner**.
5. Type to search for a principal and select it.
6. Click **Save**.

#### SQL

Run the following command in a notebook or the Databricks SQL editor. Replace the placeholder values:

- `<location-name>`: The name of the credential.
- `<principal>`: The email address of an account-level user or the name of an account-level group. If a group or username contains a space or `@` symbol, use back-ticks around it (not apostrophes). For example finance team.

```sql
ALTER EXTERNAL LOCATION <location-name> OWNER TO <principal>
```
