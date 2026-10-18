---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/uk_cyber_essentials_plus/01_UK_Cyber_Essentials_Plus_overview"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/privacy/uk-cyber-essentials-plus"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# UK Cyber Essentials Plus - UK Cyber Essentials Plus overview + Enable UK Cyber Essentials Plus compliance controls

[← overview](<_index.md>) · [Regional support for features →](<02_Regional_support_for_features.md>) · section 1/2 of [UK Cyber Essentials Plus](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Learn about UK Essentials Plus compliance controls for a workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/privacy/uk-cyber-essentials-plus](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/uk-cyber-essentials-plus); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## UK Cyber Essentials Plus overview

Cyber Essentials Plus is a UK government-backed certification that demonstrates an organization’s commitment to cybersecurity. It requires an independent assessment of security controls to protect against common cyber threats.

## Key points

- Focuses on five key security controls (firewalls, secure configuration, user access control, malware protection, patch management).
- Involves external testing and verification.
- Recognized by UK government and industry.

To configure your workspace to support processing of data regulated by the UK Cyber Essentials Plus standard, the workspace must have the compliance security profile enabled. Only specific preview features are supported for processing regulated data. For details on the compliance security profile, supported preview features, and supported regions, see [Compliance security profile](<../security_profile.md>).

You are solely responsible for verifying that sensitive information is never entered in customer-defined input fields, such as workspace names, compute resource names, tags, job names, job run names, network names, credential names, storage account names, and Git repository IDs or URLs. These fields might be stored, processed, or accessed outside the compliance boundary.

To enable UK Cyber Essentials Plus compliance controls, see [Configure enhanced security and compliance settings](<../enhanced_security_compliance/_index.md>).
