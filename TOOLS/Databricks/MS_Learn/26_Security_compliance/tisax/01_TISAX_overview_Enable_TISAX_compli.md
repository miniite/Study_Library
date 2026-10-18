---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/tisax/01_TISAX_overview_Enable_TISAX_compli"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/privacy/tisax"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Trusted Information Security Assessment Exchange (TISAX) - TISAX overview + Enable TISAX compliance controls

[← overview](<_index.md>) · [Regional support for features →](<02_Regional_support_for_features.md>) · section 1/2 of [Trusted Information Security Assessment Exchange (TISAX)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Learn about TISAX compliance controls for a workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/privacy/tisax](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/tisax); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## TISAX overview

TISAX (Trusted Information Security Assessment Exchange) is an information security assessment and exchange mechanism defined by the ENX Association on behalf of the German Association of the Automotive Industry (VDA). It standardizes how organizations in the automotive sector assess and share information security compliance, based on ISO/IEC 27001 and VDA ISA (Information Security Assessment) requirements.

## Key points

- Developed for the automotive industry to ensure consistent information security assessments and trust between partners.
- Based on ISO/IEC 27001 with additional automotive-specific security and data protection requirements.
- Requires assessment by an accredited TISAX audit provider.
- Certification results are shared via the TISAX online platform managed by ENX.

To configure your workspace to support processing of data regulated by the TISAX standard, the workspace must have the compliance security profile enabled. Only specific preview features are supported for processing regulated data. For details on the compliance security profile, supported preview features, and supported regions, see [Compliance security profile](<../security_profile.md>).

You are solely responsible for verifying that sensitive information is never entered in customer-defined input fields, such as workspace names, compute resource names, tags, job names, job run names, network names, credential names, storage account names, and Git repository IDs or URLs. These fields might be stored, processed, or accessed outside the compliance boundary.

To enable TISAX compliance controls, see [Configure enhanced security and compliance settings](<../enhanced_security_compliance/_index.md>).
