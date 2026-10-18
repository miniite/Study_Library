---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/enhanced_security_compliance/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/privacy/enhanced-security-compliance"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure enhanced security and compliance settings - Requirements

[← overview](<_index.md>) · [Enable enhanced security and compliance features on a workspace →](<02_Enable_enhanced_security_and_compl.md>) · section 1/3 of [Configure enhanced security and compliance settings](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn about the Enhanced Security and Compliance add-on.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/privacy/enhanced-security-compliance](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/enhanced-security-compliance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Your Azure Databricks workspace is on the [Premium pricing tier](https://www.databricks.com/product/azure-pricing).
- Your Databricks account must include the Enhanced Security and Compliance add-on.

- You are solely responsible for verifying that sensitive information is never entered in customer-defined input fields, such as workspace names, compute resource names, tags, job names, job run names, network names, credential names, storage account names, and Git repository IDs or URLs. These fields might be stored, processed, or accessed outside the compliance boundary.

### Compliance security profile requirements

The following requirements are mandatory. You must implement both before you enable the compliance security profile. If you don't, clusters might fail to start. For details on the enforcement timeline, see the following note.

- Azure Virtual Network encryption must be enabled on your workspace. See [What is Azure Virtual Network encryption?](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-encryption-overview)
- You must use a VM instance type that supports Azure Virtual Network encryption. See [Azure Virtual Network encryption requirements](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-encryption-overview#requirements).

Important

When the compliance security profile is enabled, only CPU-based VM instance types that support Azure Virtual Network (VNet) encryption are permitted. However, VNet encryption itself is not yet enforced on the workspace.

Starting February 1, 2027, all workspaces with the compliance security profile (CSP), including workspaces where the profile is already enabled, will be required to enable Azure Virtual Network encryption and to use CPU-based VM types that support it.

The use of GPU-based VMs that support VNet encryption is required, but not yet enforced.

Note

On workspaces that have enabled the compliance security profile, the [Partner-powered AI features](<../../11_Genie/partner_powered.md>) setting is disabled by default. Some [Databricks AI assistive features](<../../11_Genie/databricks_ai.md>), including Genie Code, are also disabled. Workspace admins can enable these features by enabling [Partner-powered AI features](<../../11_Genie/partner_powered.md>).
