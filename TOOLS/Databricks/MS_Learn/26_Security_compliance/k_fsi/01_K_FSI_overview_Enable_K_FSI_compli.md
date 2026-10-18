---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/k_fsi/01_K_FSI_overview_Enable_K_FSI_compli"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/privacy/k-fsi"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Korean Financial Security Institute (K-FSI) compliance controls - K-FSI overview + Enable K-FSI compliance controls

[← overview](<_index.md>) · [Regional support for features →](<02_Regional_support_for_features.md>) · section 1/2 of [Korean Financial Security Institute (K-FSI) compliance controls](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - K-FSI compliance controls of a workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/privacy/k-fsi](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/k-fsi); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## K-FSI overview

K-FSI compliance refers to meeting the security and regulatory requirements established by the Korean Financial Security Institute for financial institutions and their service providers. It ensures robust protection of financial data and compliance with local regulations.

## Key points

- Applies to financial organizations operating in South Korea.
- Addresses data residency, encryption, and access control requirements.
- Ensures alignment with Korean financial regulations.

To configure your workspace to support processing of data regulated by the K-FSI standard, the workspace must have the compliance security profile enabled. Only specific preview features are supported for processing regulated data. For details on the compliance security profile, supported preview features, and supported regions, see [Compliance security profile](<../security_profile.md>).

You are solely responsible for verifying that sensitive information is never entered in customer-defined input fields, such as workspace names, compute resource names, tags, job names, job run names, network names, credential names, storage account names, and Git repository IDs or URLs. These fields might be stored, processed, or accessed outside the compliance boundary.

To enable K-FSI compliance controls, see [Configure enhanced security and compliance settings](<../enhanced_security_compliance/_index.md>).
