---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/msft_teams"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-teams"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Genie app in Microsoft Teams

**Learn page, split into 8 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-teams)

<!-- explainer:start -->
> **From Microsoft Learn** - The Databricks Genie app in Microsoft Teams lets users ask natural-language data questions and get answers in a Microsoft Teams DM, channel, or group chat.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-teams](https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-teams); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Account admins can manage access to this feature from the account console **Previews** page. See  [Manage account-level previews](<../../25_Administration/manage_previews.md#account>).

The Databricks Genie app in Microsoft Teams brings [Genie](<../../11_Genie/chat/_index.md>) into Microsoft Teams so users can ask data questions and get answers without leaving the Microsoft Teams workspace. Users can chat with the app in a direct message or mention `@Databricks Genie` in a Microsoft Teams channel or group chat. Questions are answered by Genie One or by a specific Genie Agent that a channel owner has pinned for consistent, use-case-specific answers.

The Databricks Genie app in Microsoft Teams relies on the Genie One API in both cases; when a Genie Agent is pinned, Genie One sends the question to only that agent. The app uses the same model providers and trust and safety guarantees as Genie. See [Hosting provider used when partner-powered AI features setting is enabled and disabled](<../../11_Genie/partner_powered.md#features>) and [Databricks AI assistive features trust and safety](<../../11_Genie/databricks_ai_trust/_index.md>).

This page describes how to download, set up, and use the Databricks Genie app in Microsoft Teams.

Important

Azure Databricks agents may generate inaccurate responses. Verify before acting on agent output.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Use the Databricks Genie app in Microsoft Teams](<02_Use_the_Databricks_Genie_app_in_Mi.md>)
3. [Configuration levels and overrides](<03_Configuration_levels_and_overrides.md>)
4. [Data routing](<04_Data_routing.md>)
5. [Monitor usage with audit logs](<05_Monitor_usage_with_audit_logs.md>)
6. [Required app permissions on Microsoft](<06_Required_app_permissions_on_Micros.md>)
7. [Troubleshooting](<07_Troubleshooting.md>)
8. [Limitations](<08_Limitations.md>)
