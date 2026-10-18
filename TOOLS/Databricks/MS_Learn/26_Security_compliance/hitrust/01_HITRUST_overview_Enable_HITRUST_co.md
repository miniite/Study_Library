---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/hitrust/01_HITRUST_overview_Enable_HITRUST_co"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/privacy/hitrust"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# HITRUST - HITRUST overview + Enable HITRUST compliance controls

[← overview](<_index.md>) · [Regional support for features →](<02_Regional_support_for_features.md>) · section 1/2 of [HITRUST](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Learn about HITRUST compliance controls, including the compliance security profile, supported Public Preview features, and region availability.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/privacy/hitrust](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/hitrust); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## HITRUST overview

HITRUST is a certifiable framework that integrates multiple compliance standards, including HIPAA, to help organizations manage risk and demonstrate security and privacy compliance.

## Key points

- Widely used in the healthcare industry.
- Based on a unified framework combining HIPAA, ISO, NIST, GDPR, and others.
- Offers a certifiable approach to managing risk and ensuring regulatory compliance.

To configure your workspace to support processing data regulated by the HITRUST standard, you must enable the compliance security profile.

Only specific preview features are supported for processing regulated data. For details on the compliance security profile, supported preview features, and supported regions, see [Compliance security profile](<../security_profile.md>).

You are solely responsible for verifying that sensitive information is never entered in customer-defined input fields, such as workspace names, compute resource names, tags, job names, job run names, network names, credential names, storage account names, and Git repository IDs or URLs. These fields might be stored, processed, or accessed outside the compliance boundary.

To enable HITRUST compliance controls, see [Configure enhanced security and compliance settings](<../enhanced_security_compliance/_index.md>).
