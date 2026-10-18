---
id: "TOOLS/Databricks/MS_Learn/11_Genie/chat/04_Scheduled_tasks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-one/chat"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Chat in Genie One - Scheduled tasks

[← Skills](<03_Skills.md>) · [Recall past conversations →](<05_Recall_past_conversations.md>) · section 4/8 of [Chat in Genie One](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Chat in Genie One answers business questions from your Genie Agents, dashboards, queries, metric views, and connected external sources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-one/chat](https://learn.microsoft.com/en-us/azure/databricks/genie-one/chat); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Scheduled tasks run automatically at a specified time and post the results in a chat thread. When a task runs, chat sends you an email with the results, including any visualizations, and a PDF attachment of the task's output.

You can create a scheduled task in two ways:

- Type a request in natural language in chat, for example: *"Send me a daily briefing of all new customer reviews for my store location."* Chat might ask clarifying questions, such as the time or which location to use, then creates the task and adds it to the **Schedules** section.
- In the sidebar, click **Schedules**, then click the drop-down menu next to **+ Create in chat** and select **Create manually**.

  ![Create scheduled task manually](<../../_media/create_in_chat_e91955_95bf06.png>)

  Fill in the **Title**, **Instructions**, **Connections**, **Schedule**, and **Timezone**, then click **Create**.

  ![Create scheduled task dialog](<../../_media/create_scheduled_task_57ec69_9a380c.png>)

To view past runs, edit, or delete a scheduled task, click the task in the **Scheduled tasks** section. Each run opens in a chat thread.

When you author a scheduled task, select **Run now** to run it immediately without waiting for the next scheduled time.

To reference a scheduled task in a new request, @mention it in chat.
