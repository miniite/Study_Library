---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/cmk_managed_disks_azure_d66570/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-managed-disks-azure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure customer-managed keys for Azure managed disks - Requirements

[← overview](<_index.md>) · [Step 1: Create a Key Vault →](<02_Step_1_Create_a_Key_Vault.md>) · section 1/10 of [Configure customer-managed keys for Azure managed disks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/10)** - Learn how to configure your own keys (customer-managed keys) for Azure managed disk encryption.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-managed-disks-azure](https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-managed-disks-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Your Azure Databricks workspace must be on the [Premium plan](https://databricks.com/product/pricing/platform-addons).
- Your Azure Key Vault and Azure Databricks workspace must be in the same region and in the same Microsoft Entra ID tenant. They can be in different subscriptions.
- If you want to enable auto-rotation, only software keys and HSM RSA of sizes 2048-bit, 3072-bit, and 4096-bit are supported.
- This feature is unsupported for workspaces with [FedRAMP](https://www.gsa.gov/technology/government-it-initiatives/fedramp) compliance. Contact your Azure Databricks account team for more information.
- To use the Azure CLI for these tasks, [install the Azure CLI tool](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli#install) and install the Databricks extension:

  ```bash
  az extension add --name databricks
  ```
- To use Powershell for these tasks, [install Azure PowerShell](https://learn.microsoft.com/en-us/powershell/azure/install-az-ps) and install [the Databricks Powershell module](https://www.powershellgallery.com/packages/Az.Databricks). You must also log in:

  ```powershell
  Connect-AzAccount
  ```

  To log in to your Azure account with a user account or service principal, see [Authenticate with Azure PowerShell](<../../23_Developers/azure_powershell_login.md>).
