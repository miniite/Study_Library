---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/genie_slack/03_Use_the_Databricks_Genie_app_for_S"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-one/genie-slack"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Genie app for Slack - Use the Databricks Genie app for Slack

[← Set up the Databricks Genie app for Slack](<02_Set_up_the_Databricks_Genie_app_fo.md>) · [Configuration levels and overrides →](<04_Configuration_levels_and_overrides.md>) · section 3/7 of [Databricks Genie app for Slack](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - The Databricks Genie app for Slack lets users ask natural-language data questions in a Slack DM, group, or channel by mentioning @Genie for instant answers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-one/genie-slack](https://learn.microsoft.com/en-us/azure/databricks/genie-one/genie-slack); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use the Databricks Genie app for Slack through direct messages, group DMs, or channel conversations on your Slack workspace. Genie answers each question using the credentials of the Slack user who mentions `@Genie`, so each user sees only the data they are already permitted to access in Azure Databricks, governed by Unity Catalog. See [Use Genie One](<../../11_Genie/genie_one/_index.md>).

When message visibility is public, a Genie response is visible to everyone in the channel or group DM, including members who do not have access to the underlying data. To keep a response visible only to the person who asked, set message visibility to private.

Note

Genie responses in Slack include a **View in Genie** button. Click it to open Azure Databricks Genie for more context.

From the Databricks Genie app for Slack, you can create [Genie skills](<../../11_Genie/chat/_index.md>) and [scheduled tasks](<../../11_Genie/chat/04_Scheduled_tasks.md#scheduled-tasks>).

### Direct messages

Users in the Slack workspace can start a 1:1 conversation with the Databricks Genie app for Slack:

1. Find the Databricks Genie app for Slack in the Apps section and click the **Chat** tab.
2. Send your question, or select one of the starter questions shown when you open a new conversation. The Databricks Genie app for Slack routes the question to the most appropriate Genie Agent and returns an answer with sources and suggested follow-up prompts.

### Group messages

Users can add the Databricks Genie app for Slack to group DMs:

- **New group messages**: Add the Databricks Genie app for Slack when creating the channel, then send `@Genie` to start the conversation.
- **Existing group messages**: Apps cannot be added to existing groups.

### Channel conversations

Channel members can use the Databricks Genie app for Slack in a Slack channel by mentioning `@Genie`. A channel owner can configure the Genie scope and message visibility for the channel.

1. In the channel, type `@Genie`.
2. If prompted, add the Databricks Genie app for Slack to the channel.
3. Configure the Databricks Genie app for Slack by selecting the following:

   - The connected Azure Databricks workspace.
   - The message visibility (public or private).
   - The **Genie scope**: Genie One or a specific Genie Agent.

   Note

   If you are the channel owner, you can apply this configuration for yourself or for the entire channel.

To change the configuration later, run `/databricks-genie config` in the channel to reopen the configuration window.

After configuration, channel members can mention `@Genie` in the channel to ask questions.

### Visualizations

When a Genie response includes a visualization, the chart appears as an image in the reply.

Visualizations are not shown when message visibility is set to private, because private messages are visible only to the user who asked. If visualizations do not appear in public messages, a Slack workspace administrator must reinstall the app to grant it the `files:write` permission that lets it attach image files to messages.

![A Genie visualization shown as an image in a Slack reply](<../../_media/slack_genie_visualization_32da11_dd7961.png>)
