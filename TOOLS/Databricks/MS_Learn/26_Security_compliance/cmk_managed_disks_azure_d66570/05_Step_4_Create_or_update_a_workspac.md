---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/cmk_managed_disks_azure_d66570/05_Step_4_Create_or_update_a_workspac"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-managed-disks-azure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure customer-managed keys for Azure managed disks - Step 4: Create or update a workspace - Use the Azure portal (no template)

[← Step 4: Create or update a workspace](<04_Step_4_Create_or_update_a_workspac.md>) · [Step 4: Create or update a workspace - Use the Azure CLI (no template) →](<06_Step_4_Create_or_update_a_workspac.md>) · section 5/10 of [Configure customer-managed keys for Azure managed disks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/10)** - Learn how to configure your own keys (customer-managed keys) for Azure managed disk encryption.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-managed-disks-azure](https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-managed-disks-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes how to use the Azure portal to create or update a workspace with customer-managed keys for managed disks without using a template.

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

   - In the **Key Identifier** field, paste the Key Identifier of your Azure Key Vault key.
   - In the **Subscription** dropdown, enter the subscription name of your Azure Key Vault key.
   - To enable auto-rotation of your key, enable **Enable Auto Rotation of Key**.
3. Complete the remaining tabs and click **Review + Create** (for new workspace) or **Save** (for updating a workspace).
4. After your workspace deploys, navigate to your new Azure Databricks workspace.
5. From the **Overview** tab of your Azure Databricks workspace, click **Managed Resource Group**.
6. In the **Overview** tab of the managed resource group, look for the object of type **Disk Encryption Set** that was created in this resource group. Copy the name of the Disk Encryption Set.
7. In Azure portal, go to the Azure Key Vault that was used to configure the key that you are using for this feature.
8. In the sidebar, click **Access control (IAM)**.
9. Click **+ Add > Add role assignment**.
10. On the **Role** tab, select `Key Vault Crypto Service Encryption User`.
11. On the **Members** tab, click **+ Select members**.
12. Search for and select the name of the Disk Encryption Set within the managed resource group of your Azure Databricks workspace.
13. Click **Review + assign > Review + assign**.

Note

If your key vault is using access policies instead of RBAC, follow these instructions:

1. Open the **Access policies** tab from the left-side panel. Once the tab is open, click **Create** at the top of the page.
2. In the Permissions tab under the **Key permissions** section, enable **Get**, **Unwrap Key**, and **Wrap key**.
3. Click **Next**.
4. On the **Principal** tab, enter the name of the Disk Encryption Set within the managed resource group of your Azure Databricks workspace in the search bar. Select the result and click **Next**.
5. Click the **Review + create** tab and click **Create**.
