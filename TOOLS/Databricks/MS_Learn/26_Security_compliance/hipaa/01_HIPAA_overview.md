---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/hipaa/01_HIPAA_overview"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/privacy/hipaa"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# HIPAA - HIPAA overview

[← overview](<_index.md>) · [Shared responsibility of HIPAA compliance →](<02_Shared_responsibility_of_HIPAA_com.md>) · section 1/3 of [HIPAA](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn about HIPAA compliance controls, including the compliance security profile, BAA requirements, and responsibilities for processing PHI data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/privacy/hipaa](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/hipaa); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

HIPAA is a US healthcare law that establishes national standards for protecting the privacy and security of protected health information (PHI).

**Key points:**

- Applies to healthcare providers, insurers, and vendors that handle PHI.
- Includes rules for privacy, security, and breach notification.
- Requires administrative, technical, and physical safeguards for PHI.
- Applies to cloud service providers that store or process PHI.

## Enable HIPAA compliance controls

HIPAA compliance controls require enabling the compliance security profile, which adds monitoring agents, provides a hardened compute image, and other features. Only specific preview features are supported for processing regulated data. For details on the compliance security profile and supported preview features, see [Compliance security profile](<../security_profile.md>).

To enable HIPAA compliance controls, see [Configure enhanced security and compliance settings](<../enhanced_security_compliance/_index.md>).
