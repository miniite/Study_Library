---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/cmk_hsm_managed_disks_azure/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-hsm-managed-disks-azure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure HSM customer-managed keys for Azure managed disks - Requirements

[← overview](<_index.md>) · [Step 3: Create or update a workspace →](<02_Step_3_Create_or_update_a_workspac.md>) · section 1/3 of [Configure HSM customer-managed keys for Azure managed disks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to configure your own HSM keys (customer-managed keys) for Azure managed disk encryption.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-hsm-managed-disks-azure](https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-hsm-managed-disks-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Your Azure Databricks workspace must be on the [Premium plan](https://databricks.com/product/pricing/platform-addons).
- If you want to enable auto-rotation, only RSA-HSM keys of sizes 2048-bit, 3072-bit, and 4096-bit are supported.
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

## Step 1: Create an Azure Key Vault Managed HSM and an HSM key

You can use an existing Azure Key Vault Managed HSM or create and activate a new one following the quickstarts in the Managed HSM documentation. See [Quickstart: Provision and activate a Managed HSM using Azure CLI](https://learn.microsoft.com/en-us/azure/key-vault/managed-hsm/quick-create-cli). The Azure Key Vault Managed HSM must have **Purge Protection** enabled.

To create an HSM key, follow [Create an HSM key](https://learn.microsoft.com/en-us/azure/key-vault/managed-hsm/key-management).

## Step 2: Stop all compute resources

Terminate all compute resources (clusters, pools, and SQL warehouses) in your workspace.
