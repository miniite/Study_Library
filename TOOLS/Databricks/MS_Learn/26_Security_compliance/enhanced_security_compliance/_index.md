---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/enhanced_security_compliance"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/privacy/enhanced-security-compliance"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure enhanced security and compliance settings

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/enhanced-security-compliance)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the Enhanced Security and Compliance add-on.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/privacy/enhanced-security-compliance](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/enhanced-security-compliance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to configure enhanced security and compliance settings on your Azure Databricks workspace.

Important

- Enabling the compliance security profile or adding compliance standards to a workspace is intended to be a permanent change.
- You can't remove the compliance profile or individual standards from a workspace if it has ever processed regulated data—to revert you must delete the workspace and create a new one without the profile or with a different standard. If the workspace has never processed regulated data, you can request that the profile be disabled. See [Disable the compliance security profile](#disable).

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Enable enhanced security and compliance features on a workspace](<02_Enable_enhanced_security_and_compl.md>)
3. [Confirm that the compliance security profile is enabled for a workspace](<03_Confirm_that_the_compliance_securi.md>)
