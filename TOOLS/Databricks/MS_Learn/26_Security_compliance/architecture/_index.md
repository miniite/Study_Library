---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/architecture"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/data-exfiltration-protection/architecture"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data exfiltration protection architecture

**Learn page, split into 5 sections** · `reference-architecture` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/data-exfiltration-protection/architecture)

<!-- explainer:start -->
> **From Microsoft Learn** - End-to-end AWS and Azure reference architectures that implement network-level data exfiltration protection for Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/data-exfiltration-protection/architecture](https://learn.microsoft.com/en-us/azure/databricks/security/network/data-exfiltration-protection/architecture); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page is a feature-by-feature reference architecture for network-level data exfiltration protection on Azure. Each section describes one control, like identity, Unity Catalog governance, workspace restrictions, monitoring, and cloud-specific network isolation, and links to its implementation guide. For the concepts and security layer priorities behind these controls, see [Data exfiltration protection](<../data_exfiltration_protection.md>).

- To deploy the full set of controls as a single bundle, use the Azure Databricks Security Reference Architecture Terraform module, which implements the [Isolated environment](<../isolated_environment/_index.md>) architecture end-to-end. See the [Azure Security Reference Architecture Terraform module](https://github.com/databricks/terraform-databricks-sra/tree/main/azure).
- To configure controls individually, use the guide below.

## Sections (read in order)

1. [Identity and access controls](<01_Identity_and_access_controls.md>)
2. [Data governance controls](<02_Data_governance_controls.md>)
3. [Workspace restrictions](<03_Workspace_restrictions.md>)
4. [Monitoring and detection](<04_Monitoring_and_detection.md>)
5. [Azure architecture](<05_Azure_architecture.md>)
