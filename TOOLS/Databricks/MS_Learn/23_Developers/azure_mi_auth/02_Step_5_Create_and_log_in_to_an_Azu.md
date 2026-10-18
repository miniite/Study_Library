---
id: "TOOLS/Databricks/MS_Learn/23_Developers/azure_mi_auth/02_Step_5_Create_and_log_in_to_an_Azu"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-mi-auth"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Azure managed identities with Azure Databricks - Step 5: Create and log in to an Azure VM

[← Requirements](<01_Requirements.md>) · [Step 7: Configure authentication →](<03_Step_7_Configure_authentication.md>) · section 2/3 of [Use Azure managed identities with Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to set up and use Azure managed identities authentication for Azure Databricks to authenticate managed identities for Azure resources with Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-mi-auth](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-mi-auth); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure VMs are one of the resource types that support managed identities. You'll use this VM to run the Databricks CLI with managed identities authentication.

Note

This Azure VM is for demonstration purposes only and uses settings that aren't optimized for production use.

To create and connect to an Ubuntu Server VM using SSH authentication, follow the instructions in [Quickstart: Create a Linux virtual machine in the Azure portal](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/quick-create-portal?tabs=ubuntu).

When creating the VM:

- Use **Ubuntu Server 22.04 LTS** as the image.
- Select **SSH public key** as the authentication type.
- Note the location of your downloaded private key file (`.pem`) and the VM's public IP address, as you'll need them to connect to the VM.

## Step 6: Assign the managed identity to the Azure VM

Associate your managed identity with your Azure VM so that Azure can use it for authentication. See [Assign a user-assigned managed identity to an existing VM](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/qs-configure-portal-windows-vm#assign-a-user-assigned-managed-identity-to-an-existin).

1. In the Azure portal, navigate to your Azure VM's settings page and click **Identity** in the **Settings** section.
2. On the **User assigned** tab, click **+ Add**.
3. Select the managed identity you created in Step 1 and click **Add**.
