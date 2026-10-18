---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/cmk_hsm_managed_disks_azure/02_Step_3_Create_or_update_a_workspac"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-hsm-managed-disks-azure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure HSM customer-managed keys for Azure managed disks - Step 3: Create or update a workspace

[← Requirements](<01_Requirements.md>) · [Step 4: Configure the Managed HSM role assignment →](<03_Step_4_Configure_the_Managed_HSM_r.md>) · section 2/3 of [Configure HSM customer-managed keys for Azure managed disks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to configure your own HSM keys (customer-managed keys) for Azure managed disk encryption.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-hsm-managed-disks-azure](https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-hsm-managed-disks-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can create or update a workspace with a customer-managed key for managed disks, using the Azure portal, Azure CLI, or Azure Powershell.

### Use the Azure portal

This section describes how to use the Azure portal to create or update a workspace with customer-managed keys for managed disks.

1. Start to create or update a workspace:

   **Create a new workspace with a key:**

   1. Go to the [Azure Portal homepage](https://azure.microsoft.com/get-started/azure-portal) and click **Create a resource** in the top-left corner of the page.
   2. Within the search bar, type `Azure Databricks` and click **Azure Databricks**.
   3. Select **Create** from within the Azure Databricks widget.
   4. Enter values in the form fields on the tabs **Basics** and **Networking**.
   5. In the **Encryption** tab, select the **Use your own key** checkbox in the **Managed Disks** section.

   **Initially add a key to an existing workspace:**

   1. Go to the [Azure portal's home page for Azure Databricks](https://portal.azure.com/#view/HubsExtension/BrowseResource/resourceType/Microsoft.Databricks%2Fworkspaces).
   2. Navigate to your existing Azure Databricks workspace.
   3. Open the **Encryption** tab from the left-side panel.
   4. Under the **Customer-managed keys** section, enable **Managed Disks**.
2. Set the encryption fields.

   - In the **Key Identifier** field, paste the Key Identifier of your Managed HSM key.
   - In the **Subscription** dropdown, enter the subscription name of your Managed HSM key.
   - To enable auto-rotation of your key, enable **Enable Auto Rotation of Key**.
3. Complete the remaining tabs and click **Review + Create** (for new workspace) or **Save** (for updating a workspace).
4. After your workspace deploys, navigate to your new Azure Databricks workspace.
5. From the **Overview** tab of your Azure Databricks workspace, click **Managed Resource Group**.
6. In the **Overview** tab of the managed resource group, look for the object of type **Disk Encryption Set** that was created in this resource group. Copy the name of that Disk Encryption Set.

### Use the Azure CLI

For both new and updated workspaces, add these parameters to your command:

- `disk-key-name`: Managed HSM name
- `disk-key-vault`: Managed HSM URI
- `disk-key-version`: Managed HSM version. Use the specific key version and not `latest`.
- `disk-key-auto-rotation`: Enable auto-rotation of the key (`true` or `false`). This is an optional field. The default is `false`.

1. Create or update a workspace:

   - Example creating a workspace using these managed disk parameters:

     ```bash
     az databricks workspace create --name <workspace-name> \
     --resource-group <resource-group-name> \
     --location <location> \
     --sku premium --disk-key-name <hsm-name> \
     --disk-key-vault <hsm-uri> \
     --disk-key-version <hsm-version> \
     --disk-key-auto-rotation <true-or-false>
     ```
   - Example updating a workspace using these managed disk parameters:

     ```bash
     az databricks workspace update \
     --name <workspace-name> \
     --resource-group <resource-group-name> \
     --disk-key-name <hsm-name> \
     --disk-key-vault <hsm-uri> \
     --disk-key-version <hsm-version> \
     --disk-key-auto-rotation <true-or-false>
     ```

   In the output of either of these commands, there is a `managedDiskIdentity` object. Save the value of the `principalId` property within this object. That is used in a later step as the principal ID.

### Use Powershell

For both new and updated workspaces, add these parameters to your command:

- `location`: Workspace location
- `ManagedDiskKeyVaultPropertiesKeyName`: Managed HSM name
- `ManagedDiskKeyVaultPropertiesKeyVaultUri`: Managed HSM URI
- `ManagedDiskKeyVaultPropertiesKeyVersion`: Managed HSM version. Use the specific key version and not `latest`.
- `ManagedDiskRotationToLatestKeyVersionEnabled`: Enable auto-rotation of the key (`true` or `false`). This is an optional field. The default is false.

1. Create or update a workspace:
   - Example creating a workspace using managed disk parameters:

     ```powershell
     $workspace = New-AzDatabricksWorkspace -Name <workspace-name> \
     -ResourceGroupName <resource-group-name> \
     -location <location> \
     -Sku premium \
     -ManagedDiskKeyVaultPropertiesKeyName <key-name> \
     -ManagedDiskKeyVaultPropertiesKeyVaultUri <hsm-uri> \
     -ManagedDiskKeyVaultPropertiesKeyVersion <key-version> -ManagedDiskRotationToLatestKeyVersionEnabled
     ```
   - Example updating a workspace using managed disk parameters:

     ```powershell
     $workspace = Update-AzDatabricksworkspace -Name <workspace-name> \
     -ResourceGroupName <resource-group-name> \
     -ManagedDiskKeyVaultPropertiesKeyName <key-name> \
     -ManagedDiskKeyVaultPropertiesKeyVaultUri <hsm-uri> \
     -ManagedDiskKeyVaultPropertiesKeyVersion <key-version> -ManagedDiskRotationToLatestKeyVersionEnabled
     ```
