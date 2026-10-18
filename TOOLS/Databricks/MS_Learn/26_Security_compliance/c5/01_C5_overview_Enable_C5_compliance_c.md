---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/c5/01_C5_overview_Enable_C5_compliance_c"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/privacy/c5"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Cloud Computing Compliance Criteria Catalog (C5) - C5 overview + Enable C5 compliance controls

[← overview](<_index.md>) · [Regional support for features →](<02_Regional_support_for_features.md>) · section 1/2 of [Cloud Computing Compliance Criteria Catalog (C5)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Learn about C5 compliance controls for a workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/privacy/c5](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/c5); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## C5 overview

C5 is a German Federal Office for Information Security (BSI) standard that defines minimum security requirements for cloud service providers. Organizations often use a C5 attestation to demonstrate the design and operating effectiveness of cloud security controls.

## Key points

- Developed and maintained by the German BSI.
- Focuses on transparency and baseline security controls for cloud services.
- Complements frameworks such as ISO/IEC 27001 and SOC 2.

To configure your workspace to support processing of data regulated by the C5 standard, the workspace must have the compliance security profile enabled. Only specific preview features are supported for processing regulated data. For details on the compliance security profile, supported preview features, and supported regions, see [Compliance security profile](<../security_profile.md>).

You are solely responsible for verifying that sensitive information is never entered in customer-defined input fields, such as workspace names, compute resource names, tags, job names, job run names, network names, credential names, storage account names, and Git repository IDs or URLs. These fields might be stored, processed, or accessed outside the compliance boundary.

To enable the compliance security profile, see [Configure enhanced security and compliance settings](<../enhanced_security_compliance/_index.md>).
