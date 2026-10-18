---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/msft_teams/03_Configuration_levels_and_overrides"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-teams"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Genie app in Microsoft Teams - Configuration levels and overrides

[← Use the Databricks Genie app in Microsoft Teams](<02_Use_the_Databricks_Genie_app_in_Mi.md>) · [Data routing →](<04_Data_routing.md>) · section 3/8 of [Databricks Genie app in Microsoft Teams](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - The Databricks Genie app in Microsoft Teams lets users ask natural-language data questions and get answers in a Microsoft Teams DM, channel, or group chat.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-teams](https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-teams); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Run `config` in a channel to open the configuration window. The following settings are configurable:

- **Workspace Selection**: The Azure Databricks workspace the Databricks Genie app in Microsoft Teams connects to for answering questions.
- **Message visibility**: Whether `@Databricks Genie` responses in channels are visible to all channel members or only to the user who asked. By default, responses are public.
- **Genie scope**: Genie One or a specific Genie Agent. Both use the Genie One API; pinning a specific Genie Agent directs Genie One to send the question to only that agent, for consistent, use-case-specific answers.

Message visibility settings can be set at three levels. Higher levels override lower levels:

| Level | How to set it | Applies to | Precedence |
| --- | --- | --- | --- |
| Workspace | Azure Databricks workspace admin configures from workspace security settings using the **Allow connection to collaboration platforms** and **Allow public messages in collaboration platforms** fields. When **Allow public messages in collaboration platforms** is off, all responses are private to the user who asked. | All channels in the Microsoft Teams workspace | Highest, overrides channel and personal configurations |
| Channel | Channel owner sends `config` in the channel and selects **Save as channel-wide setting** | All members in that channel | Overrides personal configurations |
| Personal | Individual user sends `config` in the channel | That user's own `@Databricks Genie` mentions in the channel | Used when no channel-wide configuration is set |
