---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/cmk_managed_disks_azure"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Customer-managed keys for Azure managed disks

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure your own keys (HSM and software key) for Azure managed disk encryption.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/](https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks compute workloads in the compute plane store temporary data on Azure managed disks. By default, data stored on managed disks is encrypted at rest using server-side encryption with Microsoft-managed keys. For additional control of your data, you can add your own key for managed disk encryption. Azure Databricks has three customer-managed key features for different types of data and locations. To compare them, see [Customer-managed keys for encryption](<customer_managed_keys.md>).

You can enable customer-managed keys using Azure Key Vault vaults or Azure Key Vault HSMs:

- [Configure customer-managed keys for Azure managed disks](<cmk_managed_disks_azure_d66570/_index.md>)
- [Configure HSM customer-managed keys for Azure managed disks](<cmk_hsm_managed_disks_azure/_index.md>)
