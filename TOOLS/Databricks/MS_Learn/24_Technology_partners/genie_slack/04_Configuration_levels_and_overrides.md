---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/genie_slack/04_Configuration_levels_and_overrides"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-one/genie-slack"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Genie app for Slack - Configuration levels and overrides

[← Use the Databricks Genie app for Slack](<03_Use_the_Databricks_Genie_app_for_S.md>) · [Data routing →](<05_Data_routing.md>) · section 4/7 of [Databricks Genie app for Slack](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - The Databricks Genie app for Slack lets users ask natural-language data questions in a Slack DM, group, or channel by mentioning @Genie for instant answers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-one/genie-slack](https://learn.microsoft.com/en-us/azure/databricks/genie-one/genie-slack); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Run `/databricks-genie config` in a channel to open the configuration window. The following settings are configurable:

- **Workspace Selection**: The Azure Databricks workspace the Databricks Genie app for Slack connects to for answering questions.
- **Message visibility**: Whether `@Genie` responses in channels are visible to all channel members or only to the user who asked. By default, responses are public.
- **Genie scope**: Genie One or a specific Genie Agent. Both use the Genie One API; pinning a specific Genie Agent directs Genie One to send the question to only that agent, for consistent, use-case-specific answers.

Message visibility settings can be set at three levels. Higher levels override lower levels:

| Level | How to set it | Applies to | Precedence |
| --- | --- | --- | --- |
| Workspace | Azure Databricks workspace admin configures from workspace security settings using **Allow connection to collaboration platforms** and **Allow public messages in collaboration platforms** fields. Changes might take up to an hour to take effect. | All channels in the Slack workspace | Highest, overrides channel and personal configurations |
| Channel | Channel owner sends `/databricks-genie config` in the channel and selects **Save as channel-wide setting** | All members in that channel | Overrides personal configurations |
| Personal | Individual user sends `/databricks-genie config` in the channel | That user's own `@Genie` mentions in the channel | Used when no channel-wide configuration is set |
