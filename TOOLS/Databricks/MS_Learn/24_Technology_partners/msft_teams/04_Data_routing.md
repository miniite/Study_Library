---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/msft_teams/04_Data_routing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-teams"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Genie app in Microsoft Teams - Data routing

[← Configuration levels and overrides](<03_Configuration_levels_and_overrides.md>) · [Monitor usage with audit logs →](<05_Monitor_usage_with_audit_logs.md>) · section 4/8 of [Databricks Genie app in Microsoft Teams](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - The Databricks Genie app in Microsoft Teams lets users ask natural-language data questions and get answers in a Microsoft Teams DM, channel, or group chat.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-teams](https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-teams); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Genie processes your questions and stores conversation history in your workspace's region. Requests between Microsoft Teams and your workspace pass through a central Azure Databricks service in the Azure Databricks control plane. The central service runs in the East US 2 region, regardless of your workspace's region. The central service doesn't persist or log any request or answer content. It stores only the mapping between your Microsoft Teams tenant and your Azure Databricks workspace.

Microsoft Teams needs a fixed endpoint to receive requests, so the app uses a central service.

When you ask a question in Microsoft Teams:

1. Microsoft Teams sends your question to the central service.
2. The central service forwards the request to your Azure Databricks workspace.
3. Genie processes the request and generates an answer in your workspace.
4. The answer returns to Microsoft Teams through the central service.

When you save a document as a PDF, the app downloads the PDF from your workspace and uploads it to your OneDrive through East US 2. The app doesn't store the PDF.
