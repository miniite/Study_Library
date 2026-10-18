---
id: "TOOLS/Databricks/MS_Learn/11_Genie/chat/07_Add_to_Genie_One_s_memory"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-one/chat"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Chat in Genie One - Add to Genie One's memory

[← Personalized starter questions](<06_Personalized_starter_questions.md>) · [Upload a file →](<08_Upload_a_file.md>) · section 7/8 of [Chat in Genie One](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Chat in Genie One answers business questions from your Genie Agents, dashboards, queries, metric views, and connected external sources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-one/chat](https://learn.microsoft.com/en-us/azure/databricks/genie-one/chat); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Genie One can retain specific facts you provide as memories and apply them in later conversations, so you don't need to repeat the same context every time you chat. Genie One's memories are private to you and aren't shared with other users.

Genie One saves a memory when you explicitly ask it to. To create a memory, tell Genie One what to remember in a conversation:

Tip

```
Remember that I report all revenue in USD and my fiscal year starts in February.
```

Genie One automatically applies your saved memories to future conversations.

Genie One can also suggest a memory when it detects a fact worth remembering in your request that you did not explicitly ask it to save. It asks you to confirm before saving, and you can approve, modify, or reject the suggested memory.

When Genie One applies a memory, it includes a citation for the memory it used. You can give that memory a thumbs-up or thumbs-down to let Genie One know whether it's helpful. If a memory is wrong or out of date, ask Genie One to update or delete it directly in a conversation.
