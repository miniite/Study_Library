---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/cmk_managed_disks_azure_d66570/07_Step_4_Create_or_update_a_workspac"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-managed-disks-azure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure customer-managed keys for Azure managed disks - Step 4: Create or update a workspace - Use Powershell (no template)

[← Step 4: Create or update a workspace - Use the Azure CLI (no template)](<06_Step_4_Create_or_update_a_workspac.md>) · [Step 4: Create or update a workspace - Use an ARM template (Azure portal or CLI) →](<08_Step_4_Create_or_update_a_workspac.md>) · section 7/10 of [Configure customer-managed keys for Azure managed disks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/10)** - Learn how to configure your own keys (customer-managed keys) for Azure managed disk encryption.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-managed-disks-azure](https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-managed-disks-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For both new and updated workspaces, add these parameters to your command:

- `location`: Workspace location
- `ManagedDiskKeyVaultPropertiesKeyName`: Key name
- `ManagedDiskKeyVaultPropertiesKeyVaultUri`: Key Vault URI
- `ManagedDiskKeyVaultPropertiesKeyVersion`: Key version. Use the specific key version and not `latest`.
- `ManagedDiskRotationToLatestKeyVersionEnabled`: Enable auto-rotation of the key (`true` or `false`). This is an optional field. The default is false.

1. Create or update a workspace:

   - Example creating a workspace using managed disk parameters:

     ```powershell
     $workspace = New-AzDatabricksWorkspace -Name <workspace-name> \
     -ResourceGroupName <resource-group-name> \
     -location $keyVault.Location \
     -Sku premium \
     -ManagedDiskKeyVaultPropertiesKeyName $key.Name \
     -ManagedDiskKeyVaultPropertiesKeyVaultUri $keyVault.VaultUri \
     -ManagedDiskKeyVaultPropertiesKeyVersion $key.Version -ManagedDiskRotationToLatestKeyVersionEnabled
     ```
   - Example updating a workspace using managed disk parameters:

     ```powershell
     $workspace = Update-AzDatabricksworkspace -Name <workspace-name> \
     -ResourceGroupName <resource-group-name> \
     -ManagedDiskKeyVaultPropertiesKeyName $key.Name \
     -ManagedDiskKeyVaultPropertiesKeyVaultUri $keyVault.VaultUri \
     -ManagedDiskKeyVaultPropertiesKeyVersion $key.Version -ManagedDiskRotationToLatestKeyVersionEnabled
     ```
2. Grant the Key Vault Crypto Service Encryption User role to the Azure Databricks managed disk identity on your key vault:

   ```powershell
    New-AzKeyVaultRoleAssignment -RoleDefinitionName "Key Vault Crypto Service Encryption User" -ObjectId $workspace.ManagedDiskIdentityPrincipalId
   ```

Note

If your key vault is using access policies instead of RBAC, use the following command:

```powershell
Set-AzKeyVaultAccessPolicy -VaultName $keyVault.VaultName \
-ObjectId $workspace.ManagedDiskIdentityPrincipalId \
-PermissionsToKeys wrapkey,unwrapkey,get
```
