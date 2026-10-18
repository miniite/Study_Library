---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/cccs_medium_protected_b/01_Canada_Protected_B_overview_Enable"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/privacy/cccs-medium-protected-b"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Canada Protected B - Canada Protected B overview + Enable Canada Protected B compliance controls

[← overview](<_index.md>) · [Regional support for features →](<02_Regional_support_for_features.md>) · section 1/2 of [Canada Protected B](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Canadian Centre for Cybersecurity (CCCS) Medium (Protected B) compliance controls for a workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/privacy/cccs-medium-protected-b](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/cccs-medium-protected-b); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Canada Protected B overview

CCCS Medium (Protected B) compliance refers to adherence to the Canadian Centre for Cyber Security’s requirements for handling and protecting sensitive government information classified as "Protected B." This standard outlines controls for safeguarding data against unauthorized access, ensuring confidentiality, integrity, and availability for medium-impact information.

## Key points

- Designed for Canadian government workloads with medium sensitivity.
- Focuses on protecting data from compromise, loss, or unauthorized disclosure.
- Requires specific technical and organizational controls.

To configure your workspace to support processing of data regulated by the Canada Protected B standard, Databricks requires the workspace enables the compliance security profile.

Important

To use serverless compute with Canada Protected B workloads, you must use a base environment that includes environment version 5 or higher. If you do not select a compatible base environment, serverless compute will not start when the Canada Protected B compliance security profile is enabled. To select a base environment, see [Configure the serverless environment](<../../18_Compute/dependencies/_index.md>).

Only specific preview features are supported for processing regulated data. For details on the compliance security profile, supported preview features, and supported regions, see [Compliance security profile](<../security_profile.md>).

You are solely responsible for verifying that sensitive information is never entered in customer-defined input fields, such as workspace names, compute resource names, tags, job names, job run names, network names, credential names, storage account names, and Git repository IDs or URLs. These fields might be stored, processed, or accessed outside the compliance boundary.

To enable Canada Protected B compliance controls, see [Configure enhanced security and compliance settings](<../enhanced_security_compliance/_index.md>).
