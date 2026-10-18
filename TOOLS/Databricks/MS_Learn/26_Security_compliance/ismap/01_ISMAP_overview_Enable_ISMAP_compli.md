---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/ismap/01_ISMAP_overview_Enable_ISMAP_compli"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/privacy/ismap"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Information system Security Management and Assessment Program (ISMAP) - ISMAP overview + Enable ISMAP compliance controls

[← overview](<_index.md>) · [Regional support for features →](<02_Regional_support_for_features.md>) · section 1/2 of [Information system Security Management and Assessment Program (ISMAP)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Learn about ISMAP compliance controls for a workspace and how to configure the compliance security profile.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/privacy/ismap](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/ismap); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## ISMAP overview

ISMAP is a Japanese government initiative that certifies cloud service providers for handling government data. It involves independent assessment against the Japanese government's cloud security standards.

## Key points

- Applies to cloud service providers operating in Japan and handling government data.
- Involves assessment by an accredited ISMAP assessor.
- Focuses on compliance with Japanese government cloud security controls.

To configure your workspace to support processing of data regulated by the ISMAP standard, the workspace must have the compliance security profile enabled. Only specific preview features are supported for processing regulated data. For details on the compliance security profile, supported preview features, and supported regions, see [Compliance security profile](<../security_profile.md>).

You are solely responsible for verifying that sensitive information is never entered in customer-defined input fields, such as workspace names, compute resource names, tags, job names, job run names, network names, credential names, storage account names, and Git repository IDs or URLs. These fields might be stored, processed, or accessed outside the compliance boundary.

To enable ISMAP compliance controls, see [Configure enhanced security and compliance settings](<../enhanced_security_compliance/_index.md>).
