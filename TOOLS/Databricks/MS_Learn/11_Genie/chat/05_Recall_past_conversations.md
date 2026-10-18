---
id: "TOOLS/Databricks/MS_Learn/11_Genie/chat/05_Recall_past_conversations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-one/chat"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Chat in Genie One - Recall past conversations

[← Scheduled tasks](<04_Scheduled_tasks.md>) · [Personalized starter questions →](<06_Personalized_starter_questions.md>) · section 5/8 of [Chat in Genie One](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Chat in Genie One answers business questions from your Genie Agents, dashboards, queries, metric views, and connected external sources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-one/chat](https://learn.microsoft.com/en-us/azure/databricks/genie-one/chat); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Genie One remembers your past conversations and can draw on them to shape its answers, so you can build on earlier work without repeating yourself. Genie One only references your own conversations. This capability is always available and requires no setup.

Most of the time, Genie One draws on your conversation history automatically when earlier context is relevant, rather than only when you ask it to recall a past thread. When a previous conversation is used for context, it adds a citation that links back to the original conversation, just like any other source.

You can also draw on your past conversations yourself in two ways:

- **Bring past context into your current conversation.** Reference an earlier conversation to pull its context into the chat you're already in, without navigating away.
- **Find and reopen a past conversation.** Search by content to locate an earlier conversation, then reopen it to continue that thread.

For example, to drill down from a past conversation without leaving your current one:

Tip

```
Remember when we talked about ARR last quarter? Let's drill down from that conversation and break it out by region.
```
