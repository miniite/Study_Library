---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/privacy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/privacy/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compliance

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how Databricks supports auditing, privacy, and compliance in highly regulated industries, including compliance profiles for HIPAA, IRAP, PCI-DSS, FedRAMP High, and FedRAMP Moderate.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/privacy/](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks has put in place controls to meet the unique compliance needs of highly regulated industries.

To learn how you can use Delta Lake on Azure Databricks to manage General Data Protection Regulation (GDPR) and California Consumer Privacy Act (CCPA) compliance for your data lake, see [Prepare your data for GDPR compliance](<../07_Data_Engineering/gdpr/_index.md>). For guidance on exporting workspace data for compliance, backup, or data portability requirements, see [Export workspace data](<export_workspace_data/_index.md>).

For more information about privacy and compliance and Azure Databricks, see the [Databricks Security and Trust Center](https://databricks.com/trust).

## Enhanced Security and Compliance add-on

Enhanced Security and Compliance is a platform add-on that provides enhanced security and controls for your compliance needs. See the [pricing page](https://www.databricks.com/product/pricing/platform-addons). The Enhanced Security and Compliance add-on includes:

- **Compliance security profile**: The compliance security profile provides additional security monitoring, a hardened host OS image, and enforces automatic cluster update to ensure that your clusters are running with the latest security updates.

  When you enable the compliance security profile, you make a selection for the compliance standards. The options available for compliance standards are:

  - [C5](<c5/_index.md>)
  - [Canada Protected B](<cccs_medium_protected_b/_index.md>)
  - [HIPAA](<hipaa/_index.md>)
  - [HITRUST](<hitrust/_index.md>)
  - [IRAP](<irap/_index.md>)
  - [ISMAP](<ismap/_index.md>)
  - [Korean Financial Security Institute (K-FSI)](<k_fsi/_index.md>)
  - [PCI-DSS](<pci/_index.md>)
  - [TISAX](<tisax/_index.md>)

You can also choose to enable the compliance security profile for its enhanced security features without the need to conform to a compliance standard. See [Compliance security profile](<security_profile.md>).

- **Enhanced security monitoring**: Enhanced security monitoring provides the workspace with an enhanced hardened host OS image and additional security monitoring agents to improve your threat detection capabilities. For more information, see [Enhanced security monitoring](<enhanced_security_monitoring/_index.md>).
- **Automatic cluster update**: Automatic cluster update ensures that all the clusters in a workspace are periodically updated to the latest host OS image and security updates. For more information, see [Automatic cluster update](<../25_Administration/automatic_cluster_update.md>).
