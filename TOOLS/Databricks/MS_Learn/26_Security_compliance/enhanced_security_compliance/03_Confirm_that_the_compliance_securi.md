---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/enhanced_security_compliance/03_Confirm_that_the_compliance_securi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/privacy/enhanced-security-compliance"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure enhanced security and compliance settings - Confirm that the compliance security profile is enabled for a workspace

[← Enable enhanced security and compliance features on a workspace](<02_Enable_enhanced_security_and_compl.md>) · [overview ↑](<_index.md>) · section 3/3 of [Configure enhanced security and compliance settings](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn about the Enhanced Security and Compliance add-on.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/privacy/enhanced-security-compliance](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/enhanced-security-compliance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can confirm a workspace is using the compliance security profile in the **Security and compliance** tab on the workspace page in the account console.

![Shield account.](<../../_media/shield_account_c2e604_93d4a1.png>)

The workspace also has a shield logo displayed in the workspace UI. A shield logo appears in the top-right of the page, to the right of the workspace name. Click the workspace name to see a list of the workspaces that you have access to. The workspaces that enable the compliance security profile have a shield icon.

![Shield logo from workspace.](<../../_media/shield_logo_1b70c0_258f99.png>)

If the shield icons are missing for a workspace with the compliance security profile enabled, contact your Azure Databricks account team.

## Disable the compliance security profile

Enabling the compliance security profile is intended to be a permanent change. How you can disable it depends on whether the workspace has ever processed regulated data:

- **The workspace has never processed regulated data**: Contact support to request that the compliance security profile be disabled.
- **The workspace has processed regulated data**: You can't disable the compliance security profile. To stop using it, you must delete the workspace and create a new one without the compliance security profile enabled.

The same rules apply to removing one or more compliance standards that were previously selected. You can remove a selected compliance standard from the compliance security profile configuration only if the workspace has never processed regulated data under that standard.
