---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/admin_privileges/04_Metastore_admins"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/admin-privileges"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Admin privileges in Unity Catalog - Metastore admins

[← Workspace admins](<03_Workspace_admins.md>) · [overview ↑](<_index.md>) · section 4/4 of [Admin privileges in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn about the three Databricks admin roles — account admin, workspace admin, and metastore admin — their scopes, and the Unity Catalog privileges each role controls.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/admin-privileges](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/admin-privileges); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The metastore admin is an optional but highly privileged user or group in Unity Catalog. Metastore admins have privileges from two sources: default privileges granted by the role, and ownership privileges because they are the owners of the metastore.

### When to assign a metastore admin

For workspaces created after November 9, 2023, the metastore admin role is optional. This is because workspace admins receive sufficient metastore-level privileges by default (see [Workspace admin privileges when workspaces are enabled for Unity Catalog automatically](#workspace-admins-auto)). However, you must assign a metastore admin if you need to perform the following actions:

- [Change ownership](<../manage_privileges/_index.md>) of objects or grant privileges on objects that you do not own. For example, this is required when taking over a catalog after the original owning account is removed. Workspace admins can create objects but cannot make grants on or change ownership of existing objects they do not own.
- Remove [default workspace admin permissions](#workspace-admins-auto).
- Add managed storage to the metastore, if it has none. This requires an account admin to add the storage location to the metastore definition. See [Add managed storage to an existing metastore](<../manage_metastore/_index.md>).
- Enable default access request destinations for objects that don't have destinations explicitly set. See [Configure access request destinations for a metastore](<../access_request_destinations.md#default-destinations>).

### Default metastore admin privileges

Metastore admins have the following privileges on the metastore by default:

| Privilege | Description |
| --- | --- |
| `CREATE CATALOG` | Create [catalogs](<../../06_Data_guides/create_catalog/_index.md>) in the metastore |
| `CREATE CLEAN ROOM` | Create a [clean room](<../../10_Data_sharing/clean_rooms/_index.md>) for securely collaborating on projects with other organizations without sharing underlying data |
| `CREATE CONNECTION` | Create a [connection](<../../06_Data_guides/database_federation/_index.md>) to an external database in a Lakehouse Federation scenario |
| `CREATE EXTERNAL LOCATION` | Create [external locations](<../../06_Data_guides/cloud_storage/_index.md>) |
| `CREATE SERVICE CREDENTIAL` | Create [service credentials](<../../06_Data_guides/service_credentials.md>) |
| `CREATE STORAGE CREDENTIAL` | Create [storage credentials](<../../06_Data_guides/cloud_storage/_index.md>) |
| `CREATE FOREIGN CATALOG` | Create [foreign catalogs](<../../06_Data_guides/database_federation/_index.md>) using a connection to an external database in a Lakehouse Federation scenario |
| `CREATE SHARE` | Create a [share in OpenSharing](<../../10_Data_sharing/create_share/_index.md>) as a data provider |
| `CREATE RECIPIENT` | Create a [recipient in OpenSharing](<../../10_Data_sharing/create_recipient.md>) as a data provider |
| `CREATE PROVIDER` | Create a [provider in OpenSharing](<../../10_Data_sharing/manage_provider/_index.md>) as a data recipient |
| `CREATE MATERIALIZED VIEW` | Create [materialized views](<../../09_Data_warehousing/materialized/_index.md>) |
| `MANAGE ALLOWLIST` | Update [allowlists](<../../18_Compute/allowlist.md>) that manage cluster access to init scripts and libraries |

### Ownership privileges

As owners of the metastore, metastore admins have the following privileges:

| Privilege | Description |
| --- | --- |
| Manage privileges and transfer ownership | Manage privileges or transfer ownership of any object within the metastore, including storage credentials, external locations, connections, shares, recipients, and providers |
| Grant access to data | Grant anyone read and write access to any data in the metastore. This ability is indirect because metastore admins can transfer ownership of any object to themselves. There is no direct access by default. Permission grants are audit-logged. |
| Manage object metadata | Read and update the metadata of all objects in the metastore |
| Manage tags | Set tags on all objects in the metastore |
| Configure access request destinations | Enable default access request destinations in the metastore |
| Delete metastore | Delete the metastore |

### Who has initial metastore admin privileges?

If an account admin creates the metastore manually, that account admin is the metastore's initial owner and metastore admin. All metastores created before November 9, 2023 were created manually by an account admin.

If the metastore was provisioned as part of automatic Unity Catalog enablement, the metastore was created without a metastore admin. Workspace admins in that case are automatically granted privileges that make the metastore admin optional. If needed, account admins can assign the metastore admin role to a user, service principal, or group. Groups are strongly recommended. See [Get started with Unity Catalog](<../get_started.md>).

### Assign a metastore admin

Metastore admin is a highly privileged role that you should distribute carefully. It is optional.

Account admins can assign the metastore admin role. Databricks recommends nominating a group as the metastore admin. By doing this, any member of the group is automatically a metastore admin.

To assign the metastore admin role to a group:

1. As an account admin, log in to the [account console](https://accounts.azuredatabricks.net).
2. Click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
3. Click the name of a metastore to open its properties.
4. Under **Metastore Admin**, click **Edit**.
5. Select a group from the drop-down. You can enter text in the field to search for options.
6. Click **Save**.

Important

It can take up to 30 seconds for a metastore admin assignment change to be reflected in your account, and it may take longer to take effect in some workspaces than others. This delay is due to caching protocols.
