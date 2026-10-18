---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/copy_into_transact_sql/09_Permissions"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# COPY INTO (Transact-SQL) - Permissions

[← Use COPY INTO with OneLake](<08_Use_COPY_INTO_with_OneLake.md>) · [Remarks →](<10_Remarks.md>) · section 9/12 of [COPY INTO (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/12)** - Use the COPY statement in Azure Synapse Analytics and Warehouse in Microsoft Fabric to load data from Azure Storage and OneLake.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Control plane permissions

The control plane permission requirement depends on the credential used for source access:

- **Without Workspace Identity:** Grant the user at least the Viewer [workspace role through **Manage access**](https://learn.microsoft.com/en-us/fabric/data-warehouse/workspace-roles), or share the warehouse with the user through [Item Permissions](https://learn.microsoft.com/en-us/fabric/data-warehouse/share-warehouse-manage-permissions) with at least Read permission. A user with item-level access doesn't need a workspace role to run `COPY INTO`.
- **With Workspace Identity:** When you specify `CREDENTIAL = (IDENTITY = 'Workspace Identity')`, the executing user must have at least the Viewer workspace role. Item permissions alone don't authorize a user to impersonate the workspace identity.

### Data plane permissions

After you grant [control plane permissions](#control-plane-permissions) through workspace roles or item permissions, if the user only has Read permissions at the [data plane level](https://learn.microsoft.com/en-us/fabric/security/permission-model#compute-permissions), also grant the user `INSERT` and `ADMINISTER DATABASE BULK OPERATIONS` permissions by using T-SQL commands.

When you specify `CREDENTIAL = (IDENTITY = 'Workspace Identity')`, grant the executing user `INSERT` permission on the target table. `ADMINISTER DATABASE BULK OPERATIONS` permission isn't required when the workspace identity is impersonated for source access.

For example, the following T-SQL script grants these permissions to an individual user by using their Microsoft Entra ID.

```sql
GRANT ADMINISTER DATABASE BULK OPERATIONS to [mike@contoso.com];
GO

GRANT INSERT to [mike@contoso.com];
GO
```

For example, the following statement grants the table-level permission required when the user runs `COPY INTO` with Workspace Identity:

```sql
GRANT INSERT ON OBJECT::dbo.SalesOrders TO [mike@contoso.com];
GO
```

When you use the error file option, the user must have the minimal permission of Blob Storage Contributor on the Storage Account container.

When you use OneLake as the source, the user must have **Contributor** or higher permissions on both the **source workspace** (where the Lakehouse is located) and the **target workspace** (where the Warehouse resides). Microsoft Entra ID and Fabric workspace roles govern all access.

### Source permissions for Workspace Identity

Grant the workspace identity access to each source location used by `COPY INTO`:

- For Azure Blob Storage and ADLS Gen2, find the workspace identity by using the workspace name, and assign the **Storage Blob Data Reader** role on the storage account or container. For ADLS Gen2 directory-level access, grant the required ACL permissions. Assign permissions as you would for a Microsoft Entra user.
- For OneLake, add the workspace identity to the workspace that contains the source data by using the workspace name, and assign at least the Contributor workspace role.

> **Important**
> Sensitivity label policies vary by organization. `COPY INTO` can fail when the destination has a sensitivity label with restrictions that prevent the operation. If a sensitivity label causes the failure, remove the label from the destination before retrying the command.
