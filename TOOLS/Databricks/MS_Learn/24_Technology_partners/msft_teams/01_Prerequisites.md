---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/msft_teams/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-teams"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Genie app in Microsoft Teams - Prerequisites

[← overview](<_index.md>) · [Use the Databricks Genie app in Microsoft Teams →](<02_Use_the_Databricks_Genie_app_in_Mi.md>) · section 1/8 of [Databricks Genie app in Microsoft Teams](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - The Databricks Genie app in Microsoft Teams lets users ask natural-language data questions and get answers in a Microsoft Teams DM, channel, or group chat.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-teams](https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-teams); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before installing the Databricks Genie app in Microsoft Teams:

- An account admin must enable the **Databricks Genie for Microsoft Teams** preview in the account console.
- To let users upload files in direct messages, a workspace admin must enable the **Genie One File Upload** preview, and each user's Microsoft Teams account must have OneDrive for Business. See [Upload files](#upload-files).
- To let users save documents as PDFs in direct messages, each user needs OneDrive and version 1.0.17 and above of the Databricks Genie app in Microsoft Teams. See [Save documents as PDFs](#save-pdf).
- If your workspace uses an IP access list, add the outbound IPs of the Azure Databricks control plane in the East US 2 region. See the Outbound IPs in [the Azure Databricks documentation](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region#outbound).

## Install the Databricks Genie app in Microsoft Teams

A Microsoft 365 admin installs the Databricks Genie app in Microsoft Teams from the Microsoft marketplace:

1. In the Microsoft marketplace, search for and find **Databricks Genie**.
2. Install the app.
3. Approve the app permissions when prompted during installation.

For a list of required permissions, see  [Required app permissions on Microsoft](#app-permissions).

After installation, users can start using the app.
