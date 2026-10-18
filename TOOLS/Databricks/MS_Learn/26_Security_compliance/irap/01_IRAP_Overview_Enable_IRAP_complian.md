---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/irap/01_IRAP_Overview_Enable_IRAP_complian"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/privacy/irap"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Infosec Registered Assessors Program (IRAP) - IRAP Overview + Enable IRAP compliance controls

[← overview](<_index.md>) · [Regional support for features →](<02_Regional_support_for_features.md>) · section 1/2 of [Infosec Registered Assessors Program (IRAP)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Learn about IRAP compliance controls, including the compliance security profile, supported Public Preview features, and region availability.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/privacy/irap](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/irap); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## IRAP Overview

IRAP is an Australian government initiative that certifies cloud service providers for handling government data. It involves independent assessment against the Australian Government Information Security Manual (ISM) controls.

## Key points

- Widely adopted in the Australian and New Zealand governments' public sectors.
- Involves assessment by an accredited IRAP assessor.
- Focuses on compliance with ISM security controls.

To configure your workspace to support processing data regulated by the IRAP standard, you must enable the compliance security profile.

Important

To use serverless compute with IRAP workloads, you must use a base environment that includes environment version 5 or higher. If you do not select a compatible base environment, serverless compute will not start when the IRAP compliance security profile is enabled. To select a base environment, see [Configure the serverless environment](<../../18_Compute/dependencies/_index.md>).

Only specific preview features are supported for processing regulated data. For details on the compliance security profile, supported preview features, and supported regions, see [Compliance security profile](<../security_profile.md>).

You are solely responsible for verifying that sensitive information is never entered in customer-defined input fields, such as workspace names, compute resource names, tags, job names, job run names, network names, credential names, storage account names, and Git repository IDs or URLs. These fields might be stored, processed, or accessed outside the compliance boundary.

To enable IRAP compliance controls, see [Configure enhanced security and compliance settings](<../enhanced_security_compliance/_index.md>).
