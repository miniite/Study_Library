---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/cmk_hsm_managed_disks_azure/03_Step_4_Configure_the_Managed_HSM_r"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-hsm-managed-disks-azure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure HSM customer-managed keys for Azure managed disks - Step 4: Configure the Managed HSM role assignment

[← Step 3: Create or update a workspace](<02_Step_3_Create_or_update_a_workspac.md>) · [overview ↑](<_index.md>) · section 3/3 of [Configure HSM customer-managed keys for Azure managed disks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to configure your own HSM keys (customer-managed keys) for Azure managed disk encryption.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-hsm-managed-disks-azure](https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-hsm-managed-disks-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Configure a role assignment for the Key Vault Managed HSM so that your Azure Databricks workspace has permission to access it. You can configure a role assignment using the Azure portal, Azure CLI, or powershell.

### Use the Azure portal

1. Go to your Managed HSM resource in the Azure portal.
2. In the left menu, under **Settings**, select **Local RBAC**.
3. Click **Add**.
4. In the **Role** field, select **Managed HSM Crypto Service Encryption User**.
5. In the **Scope** field, choose `All keys (/)`.
6. In the **Security principal** field, enter the name of the Disk Encryption Set within the managed resource group of your Azure Databricks workspace in the search bar. Select the result.
7. Click **Create**.

### Use Azure CLI

Configure the Managed HSM role assignment. Replace `<hsm-name>` with your Managed HSM name and replace `<principal-id>` with the principalId ID of the `managedDiskIdentity` from the previous step.

```bash
az keyvault role assignment create --role "Managed HSM Crypto Service Encryption User"
    --scope "/" --hsm-name <hsm-name>
    --assignee-object-id <principal-id>
```

### Use Azure Powershell

Replace `<hsm-name>` with the Managed HSM name.

```powershell
New-AzKeyVaultRoleAssignment -HsmName <hsm-name> \
-RoleDefinitionName "Managed HSM Crypto Service Encryption User" \
-ObjectId $workspace.ManagedDiskIdentityPrincipalId
```

## Step 5: Start previously-terminated compute resources

1. Ensure that the workspace update is complete. If the key was the only change to the template, this typically completes in less than five minutes, otherwise it could take more time.
2. Manually start any compute resources that you terminated earlier.

If any compute resources fail to start successfully, it typically is because you need to grant the disk encryption set permission to access your Key Vault.

## Rotate the key at a later time

There are two types of key rotations on an existing workspace that already has a key:

- Auto-rotation: If `rotationToLatestKeyVersionEnabled` is `true` for your workspace, the disk encryption set detects the key version change and points to the latest key version.
- Manual rotation: You can update an existing managed disk customer-managed key workspace with a new key. Follow the instructions above as if you were initially adding a key to existing workspace.
