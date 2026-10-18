---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/security_profile"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/privacy/security-profile"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compliance security profile

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/security-profile)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the compliance security profile, its compliance controls, supported features, and the regions and compute planes where each standard applies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/privacy/security-profile](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/security-profile); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes the compliance security profile, its compliance controls, and supported features. To enable the compliance security profile, see [Configure enhanced security and compliance settings](<enhanced_security_compliance/_index.md>).

## Compliance security profile overview

The compliance security profile enables additional monitoring, a hardened compute image, and other features and controls on Azure Databricks workspaces. The compliance security profile includes controls that help meet the applicable security requirements of some compliance standards.

The compliance security profile is required to use Azure Databricks to process data regulated under:

- [C5](<c5/_index.md>)
- [CCCS Medium (Protected B)](<cccs_medium_protected_b/_index.md>)
- [HIPAA](<hipaa/_index.md>)
- [HITRUST](<hitrust/_index.md>)
- [Infosec Registered Assessors Program (IRAP)](<irap/_index.md>)
- [ISMAP](<ismap/_index.md>)
- [Korean Financial Security Institute (K-FSI)](<k_fsi/_index.md>)
- [PCI-DSS](<pci/_index.md>)
- [TISAX](<tisax/_index.md>)
- [UK Cyber Essentials Plus](<uk_cyber_essentials_plus/_index.md>)

You can also select to enable the compliance security profile for its enhanced security features without conforming to a compliance standard.

Important

- You are solely responsible for ensuring your own compliance with all applicable laws and regulations.
- You are solely responsible for ensuring that the compliance security profile and the appropriate compliance standards are configured before processing regulated data.
- You are solely responsible for verifying that sensitive information is never entered in customer-defined input fields, such as workspace names, compute resource names, tags, job names, job run names, network names, credential names, storage account names, and Git repository IDs or URLs. These fields might be stored, processed, or accessed outside the compliance boundary.

If you enable this feature on any workspace, you are charged for the Enhanced Security and Compliance add-on as described on the [pricing page](https://databricks.com/product/azure-pricing).

Note

Account-level Genie One does not aggregate data from workspaces that have the compliance security profile enabled. See [Use Genie One](<../11_Genie/genie_one/_index.md>).

To provide Unity Catalog and other Azure Databricks features, Azure Databricks stores your [Azure Databricks identities](<../25_Administration/users_groups/_index.md>) and their attributes in the United States and in each region you have a workspace. For more granular control over the regions in which your identities are present, create separate Azure Databricks accounts. Please contact [Support](https://learn.microsoft.com/en-us/azure/databricks/resources/support) for assistance if needed.

### Compliance security profile security enhancements

Security enhancements include:

- A [CIS Level 1](https://www.cisecurity.org/cis-benchmarks) hardened image.
- Automatic cluster updates, ensuring clusters have the latest updates by periodically restarting them during configurable maintenance windows. See [Automatic cluster update](<../25_Administration/automatic_cluster_update.md>).
- Enhanced security monitoring, which includes monitoring agents that generate reviewable logs. See [Monitoring agents in Azure Databricks compute plane images](<enhanced_security_monitoring/_index.md>).
- Communications within the cluster and for egress use TLS 1.2 or higher, including communication with the metastore.
