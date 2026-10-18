---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/genie_slack"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-one/genie-slack"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Genie app for Slack

**Learn page, split into 7 sections** · `get-started` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/genie-one/genie-slack)

<!-- explainer:start -->
> **From Microsoft Learn** - The Databricks Genie app for Slack lets users ask natural-language data questions in a Slack DM, group, or channel by mentioning @Genie for instant answers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-one/genie-slack](https://learn.microsoft.com/en-us/azure/databricks/genie-one/genie-slack); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

The Databricks Genie app for Slack brings [Genie](<../../11_Genie/chat/_index.md>) into Slack so users get answers to data questions without leaving Slack. Send a DM to the app, or mention `@Genie` in a channel or group DM. Your question is answered by Genie One or by a specific Genie Agent that a channel owner has pinned for consistent, use-case-specific answers. The app relies on the Genie One API in both cases; when a Genie Agent is pinned, Genie One sends the question to only that agent. The app uses the same model providers and trust and safety guarantees as Genie; see [Hosting provider used when partner-powered AI features setting is enabled and disabled](<../../11_Genie/partner_powered.md#features>) and [Databricks AI assistive features trust and safety](<../../11_Genie/databricks_ai_trust/_index.md>).

This page describes how to download, set up, and use the Databricks Genie app for Slack.

Click the button below to install the Databricks Genie app for Slack.

[![Install Databricks Genie app for Slack](<../../_media/slack_genie_button_deb95d_61d60a.png>)](https://accounts.cloud.databricks.com/api/2.0/slack-gateway/install)

Important

Azure Databricks agents might generate inaccurate responses. Verify before acting on agent output.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Set up the Databricks Genie app for Slack](<02_Set_up_the_Databricks_Genie_app_fo.md>)
3. [Use the Databricks Genie app for Slack](<03_Use_the_Databricks_Genie_app_for_S.md>)
4. [Configuration levels and overrides](<04_Configuration_levels_and_overrides.md>)
5. [Data routing](<05_Data_routing.md>)
6. [Monitor usage with audit logs](<06_Monitor_usage_with_audit_logs.md>)
7. [Troubleshooting](<07_Troubleshooting.md>)
