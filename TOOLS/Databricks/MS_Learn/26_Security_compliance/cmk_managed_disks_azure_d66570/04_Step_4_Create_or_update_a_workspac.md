---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/cmk_managed_disks_azure_d66570/04_Step_4_Create_or_update_a_workspac"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-managed-disks-azure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure customer-managed keys for Azure managed disks - Step 4: Create or update a workspace

[← Step 2: Prepare a key](<03_Step_2_Prepare_a_key.md>) · [Step 4: Create or update a workspace - Use the Azure portal (no template) →](<05_Step_4_Create_or_update_a_workspac.md>) · section 4/10 of [Configure customer-managed keys for Azure managed disks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/10)** - Learn how to configure your own keys (customer-managed keys) for Azure managed disk encryption.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-managed-disks-azure](https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-managed-disks-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To create or update a workspace with a customer-managed key for managed disks, choose one of the following deployment strategies:

- [Use the Azure portal (no template)](#create-with-ui)
- [Use the Azure CLI (no template)](#create-with-cli-no-template)
- [Use Powershell (no template)](#create-with-powershell-no-template)
- [Use an ARM template (Azure portal or CLI)](#create-with-template)
