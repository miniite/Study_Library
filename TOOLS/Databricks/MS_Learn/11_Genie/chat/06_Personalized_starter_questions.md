---
id: "TOOLS/Databricks/MS_Learn/11_Genie/chat/06_Personalized_starter_questions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-one/chat"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Chat in Genie One - Personalized starter questions

[← Recall past conversations](<05_Recall_past_conversations.md>) · [Add to Genie One's memory →](<07_Add_to_Genie_One_s_memory.md>) · section 6/8 of [Chat in Genie One](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Chat in Genie One answers business questions from your Genie Agents, dashboards, queries, metric views, and connected external sources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-one/chat](https://learn.microsoft.com/en-us/azure/databricks/genie-one/chat); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use it, a workspace admin must turn on **Personalized Genie One Starter Questions** from the **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

When personalized starter questions are enabled, the Genie One home page shows a small number of suggested questions tailored to you. Each one is a single-line prompt. Select a question to open a chat with it already entered, so you can start exploring your data.

### How questions are personalized

Genie One generates starter questions for you from your own recent Azure Databricks activity: the tables, AI/BI dashboards, Genie Agents, and notebooks that you frequently use, recently viewed, or marked as favorites. If you have little recent activity, Genie One suggests questions based on assets that are popular across your workspace instead.

### Data access and privacy

Starter questions only reference assets that you already have access to. They are generated using your own permissions, so they never surface data outside your access. Generation uses only asset metadata, such as names and types. It never reads the contents of your tables, dashboards, or notebooks.

### Availability

Personalized starter questions are in Beta. Workspace admins control access from the **Previews** page, as noted at the start of this section. When the feature is not enabled for a workspace, the home page shows a small set of generic default starter questions instead.

![The Genie One home page showing two personalized starter questions below the chat box.](<../../_media/personalized_starter_questions_83f819_6244cc.png>)

### Limitations for personalized starter questions

Personalized starter questions are cached for each user and refresh periodically, so they might not reflect your most recent activity immediately.

For more about Genie One, see [Use Genie One](<../genie_one/_index.md>).
