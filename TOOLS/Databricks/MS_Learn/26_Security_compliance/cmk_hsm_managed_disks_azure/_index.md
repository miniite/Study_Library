---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/cmk_hsm_managed_disks_azure"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-hsm-managed-disks-azure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure HSM customer-managed keys for Azure managed disks

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-hsm-managed-disks-azure)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure your own HSM keys (customer-managed keys) for Azure managed disk encryption.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-hsm-managed-disks-azure](https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-hsm-managed-disks-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks compute workloads in the compute plane store temporary data on Azure managed disks. By default, data stored on managed disks is encrypted at rest using server-side encryption with Microsoft-managed keys. This article describes how to configure a customer-managed key from Azure Key Vault HSM for your Azure Databricks workspace to use for managed disk encryption. For instructions on using a key from Azure Key Vault vaults, see [Configure customer-managed keys for Azure managed disks](<../cmk_managed_disks_azure_d66570/_index.md>).

Important

- Customer-managed keys for managed disk storage apply to data disks, but do *not* apply to operating system (OS) disks.
- Customer-managed keys for managed disk storage do *not* apply to serverless compute resources such as [serverless SQL warehouses](<../../25_Administration/serverless.md>) and [Model Serving](<../../15_Machine_learning/model_serving/_index.md>). The disks used for serverless compute resources are short-lived and tied to the lifecycle of the serverless workload. When compute resources are stopped or scaled down, the VMs and their storage are destroyed.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Step 3: Create or update a workspace](<02_Step_3_Create_or_update_a_workspac.md>)
3. [Step 4: Configure the Managed HSM role assignment](<03_Step_4_Configure_the_Managed_HSM_r.md>)
