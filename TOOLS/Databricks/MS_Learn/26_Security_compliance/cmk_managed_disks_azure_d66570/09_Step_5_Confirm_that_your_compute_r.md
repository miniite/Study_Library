---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/cmk_managed_disks_azure_d66570/09_Step_5_Confirm_that_your_compute_r"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-managed-disks-azure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure customer-managed keys for Azure managed disks - Step 5: Confirm that your compute resources use your key (optional)

[← Step 4: Create or update a workspace - Use an ARM template (Azure portal or CLI)](<08_Step_4_Create_or_update_a_workspac.md>) · [Troubleshooting →](<10_Troubleshooting.md>) · section 9/10 of [Configure customer-managed keys for Azure managed disks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/10)** - Learn how to configure your own keys (customer-managed keys) for Azure managed disk encryption.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-managed-disks-azure](https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-managed-disks-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To confirm that the managed disk customer-managed key feature is enabled for the workspace:

1. Retrieve your Azure Databricks workspace details by doing one of the following:

   - **Azure Portal**

     1. In the [Azure portal](https://portal.azure.com/), click **Workspaces**, then click the name of your workspace.
     2. On the workspace page, click **JSON view**.
     3. Click an API version equal to or higher than `2022-04-01-preview` API version.
   - **Azure CLI**

     Run the following command:

     ```bash
     az databricks workspace show --resource-group <resource group name> --name <workspace name>
     ```

     The managed disk encryption parameters are under `properties`. For example:

     ```json
     "properties": {
          "encryption": {
              "entities": {
                  "managedDisk": {
                    "keySource": "Microsoft.Keyvault",
                    "keyVaultProperties": {
                        "keyVaultUri": "<key-vault-uri>",
                        "keyName": "<key-name>",
                        "keyVersion": "<key-version>"
                    },
                    "rotationToLatestKeyVersionEnabled": "<rotation-enabled>"
                }
           }
       }
     ```
   - **Powershell**

     ```powershell
     Get-AzDatabricksWorkspace -Name <workspace-name> -ResourceGroupName <resource-group-name> |
       Select-Object -Property ManagedDiskKeySource,
        ManagedDiskKeyVaultPropertiesKeyVaultUri,
        ManagedServicesKeyVaultPropertiesKeyName,
        ManagedServicesKeyVaultPropertiesKeyVersion,
        ManagedDiskRotationToLatestKeyVersionEnabled
     ```

     Review the values for the properties that are returned in the output:

     ```
     ManagedDiskKeySource                           : Microsoft.Keyvault
     ManagedDiskKeyVaultPropertiesKeyVaultUri       : <key-vault-uri>
     ManagedServicesKeyVaultPropertiesKeyName       : <key-name>
     ManagedServicesKeyVaultPropertiesKeyVersion    : <key-version>
     ManagedDiskRotationToLatestKeyVersionEnabled   : <rotation-enabled>
     ```
2. Create any compute resource for your workspace to use for testing:

   If a compute resource fails to start successfully, it typically is because you need to grant the *disk encryption set* appropriate permissions to access your Key Vault.
3. In the [Azure portal](https://portal.azure.com/), click **Workspaces**, then click the name of your workspace.
4. On the workspace page, click the name of the managed resource group that your workspace is in.
5. On the resource group page, under **Resources**, click the name of a virtual machine.
6. On the left side of the virtual machine page, under **Settings**, click **Disks**.

   On the disks page, under **Data disks**, confirm that the **Encryption** field for your disk has the value `SSE with CMK`.

## Step 6: Start previously-terminated compute resources

1. Ensure that the workspace update is complete. If the key was the only change to the template, this typically completes in less than five minutes, otherwise it could take more time.
2. Manually start any compute resources that you terminated earlier.

If any compute resources fail to start successfully, it typically is because you need to grant the disk encryption set permission to access your Key Vault.

## Rotate the key at a later time

There are two types of key rotations on an existing workspace that already has a key:

- Auto-rotation: If `rotationToLatestKeyVersionEnabled` is `true` for your workspace, the disk encryption set detects the key version change and points to the latest key version.
- Manual rotation: You can update an existing managed disk customer-managed key workspace with a new key. Follow the instructions above as if you were initially adding a key to existing workspace.
