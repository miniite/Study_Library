---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/pci/01_PCI_DSS_overview_Enable_PCI_DSS_co"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/privacy/pci"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# PCI DSS v4.0 - PCI DSS overview + Enable PCI DSS compliance controls

[← overview](<_index.md>) · [Regional support for features →](<02_Regional_support_for_features.md>) · section 1/2 of [PCI DSS v4.0](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Learn about PCI DSS compliance controls of a workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/privacy/pci](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/pci); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## PCI DSS overview

PCI DSS (Payment Card Industry Data Security Standard) is a global standard for organizations that store, process, or transmit credit card information. It mandates strict security controls to protect cardholder data.

## Key points

- Applies to merchants and service providers handling payment card data.
- Requires regular vulnerability assessments and penetration testing.
- Enforces encryption, access controls, and monitoring.

To configure your workspace to support processing of data regulated by the PCI DSS standard, the workspace must have the compliance security profile enabled. Only specific preview features are supported for processing regulated data. For details on the compliance security profile, supported preview features, and supported regions, see [Compliance security profile](<../security_profile.md>).

You are solely responsible for verifying that sensitive information is never entered in customer-defined input fields, such as workspace names, compute resource names, tags, job names, job run names, network names, credential names, storage account names, and Git repository IDs or URLs. These fields might be stored, processed, or accessed outside the compliance boundary.

To enable PCI compliance controls, see [Configure enhanced security and compliance settings](<../enhanced_security_compliance/_index.md>).
