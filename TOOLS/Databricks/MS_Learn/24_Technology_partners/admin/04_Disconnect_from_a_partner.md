---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/admin/04_Disconnect_from_a_partner"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partner-connect/admin"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage connections in Partner Connect - Disconnect from a partner

[← Manage service principals and personal access tokens](<03_Manage_service_principals_and_pers.md>) · [overview ↑](<_index.md>) · section 4/4 of [Manage connections in Partner Connect](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Administer Databricks Partner Connect: manage service principals, personal access tokens, and partner account users, and disconnect a workspace from a partner.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partner-connect/admin](https://learn.microsoft.com/en-us/azure/databricks/partner-connect/admin); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If the tile for a partner has a check mark icon, this means that someone in your Azure Databricks workspace has already created a connection to that partner. To disconnect from that partner, you reset that partner's tile in Partner Connect. Resetting a partner's tile does the following:

- Clears the check mark icon from the partner's tile.
- Deletes the associated SQL warehouse or cluster if the partner requires one.
- Deletes the associated Azure Databricks service principal, if the partner requires one. Deleting a service principal also deletes that service principal's related Azure Databricks personal access token. This token's value is what completes the connection between your workspace and the partner. For more information, see [Manage service principals and personal access tokens](#service-principal-pat).

Warning

Deleting a SQL warehouse, a cluster, an Azure Databricks service principal, or an Azure Databricks service principal's personal access token is permanent and cannot be undone.

Resetting a partner's tile does not delete your organization's related partner account or change related connection settings with the partner. However, resetting a partner's tile does break the connection between the workspace and the related partner account. To reconnect, you must create a new connection from the workspace to the partner, and then you must manually edit the original connection settings in the related partner account to match the new connection settings.

To reset a partner's tile, click the tile, click **Delete Connection**, and then follow the on-screen directions.

Alternatively, you can manually disconnect an Azure Databricks workspace from a partner by deleting the related Azure Databricks service principal in your workspace that is associated with that partner. You might want to do this if you want to disconnect your workspace from a partner but still keep other associated resources and still keep the check mark icon displayed on the tile. Deleting a service principal also deletes that service principal's related personal access token. This token's value is what completes the connection between your workspace and the partner. For more information, see [Manage service principals and personal access tokens](#service-principal-pat).

To delete an Azure Databricks service principal, you use the Databricks REST API as follows:

1. Get the Azure Databricks service principal's application ID by calling the `GET /preview/scim/v2/ServicePrincipals` operation in the [Workspace Service Principals API](https://docs.databricks.com/api/workspace/serviceprincipals) for your workspace. Make a note of the service principal's `applicationId` in the response.
2. Use the service principal's `applicationId` to call the `DELETE /preview/scim/v2/ServicePrincipals` operation in the [Workspace Service Principals API](https://docs.databricks.com/api/workspace/serviceprincipals) for your workspace.

For example, to get the list of available service principal display names and application IDs for a workspace, you can call `curl` as follows:

```bash
curl --netrc --request GET \
https://<databricks-instance>/api/2.0/preview/scim/v2/ServicePrincipals \
| jq '[ .Resources[] | { displayName: .displayName, applicationId: .applicationId } ]'
```

Replace `<databricks-instance>` with the Azure Databricks [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#per-workspace-url>), for example `adb-1234567890123456.7.azuredatabricks.net` for your workspace.

The service principal's display name is in the output's `displayName` field. Partner Connect generates service principal display names using the format `<PARTNER-NAME>_USER`. For example, for the partner Fivetran, the service principal's display name is `FIVETRAN_USER`.

The service principal's application ID value is in the output's `applicationId` field, for example `123456a7-8901-2b3c-45de-f678a901b2c`.

To delete the service principal, you can call `curl` as follows:

```bash
curl --netrc --request DELETE \
https://<databricks-instance>/api/2.0/preview/scim/v2/ServicePrincipals/<application-id>
```

Replace:

- `<databricks-instance>` with the [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#per-workspace-url>), for example `adb-1234567890123456.7.azuredatabricks.net` for your workspace.
- `<application-id>` with the service principal's application ID value.

The preceding examples use a [.netrc](https://everything.curl.dev/usingcurl/netrc.html) file and [jq](https://stedolan.github.io/jq/). Note that in this case, the `.netrc` file uses *your* [personal access token](https://docs.databricks.com/api/workspace/tokenmanagement) value–*not* the one for the service principal.

After you disconnect your workspace from a partner, you might want to clean up any related resources that the partner creates in the workspace. This could include a SQL warehouse or cluster and any related data storage locations. For more information, see [Connect to a SQL warehouse](<../../18_Compute/sql_warehouse.md>) or [Delete a compute](<../../18_Compute/clusters_manage/_index.md>).

If you're sure that there are no other workspaces across your organization that are connected to the partner, you might also want to delete your organization's account with that partner. To do this, contact the partner for assistance. For support links, see the appropriate partner connection guide.
