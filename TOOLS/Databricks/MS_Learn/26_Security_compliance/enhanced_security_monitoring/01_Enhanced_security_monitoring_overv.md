---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/enhanced_security_monitoring/01_Enhanced_security_monitoring_overv"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/privacy/enhanced-security-monitoring"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enhanced security monitoring - Enhanced security monitoring overview

[← overview](<_index.md>) · [Monitoring agents in Azure Databricks compute plane images →](<02_Monitoring_agents_in_Azure_Databri.md>) · section 1/3 of [Enhanced security monitoring](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to use Databricks Enhanced security monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/privacy/enhanced-security-monitoring](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/enhanced-security-monitoring); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks enhanced security monitoring provides an enhanced hardened disk image and additional security monitoring agents that generate log rows that you can review using diagnostic logs.

The security enhancements apply only to compute resources in the [classic compute plane](<../../17_Architecture/high_level_architecture.md>), such as clusters and non-serverless SQL warehouses.

Serverless compute plane resources, such as serverless SQL warehouses, do not have extra monitoring when enhanced security monitoring is enabled.

Note

Most Azure instance types are supported, but [generation 2 (Gen2)](https://learn.microsoft.com/en-us/azure/virtual-machines/generation-2) virtual machines are unsupported. Azure Databricks does not allow starting compute with those instance types when enhanced security monitoring is enabled.

Enhanced security monitoring includes:

- An enhanced hardened operating system image based on [Ubuntu Advantage](https://ubuntu.com/advantage).

  Ubuntu Advantage is a package of enterprise security and support for open source infrastructure and applications that includes a [CIS Level 1](https://www.cisecurity.org/cis-hardened-images) hardened image.
- Antivirus and file integrity monitoring agents that generate logs that you can review.
