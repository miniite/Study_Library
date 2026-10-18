---
id: "TOOLS/Databricks/MS_Learn/11_Genie/talk_to_genie/04_Define_terms_in_a_conversation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/talk-to-genie"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use a Genie Agent to explore business data - Define terms in a conversation

[← Use Agent mode](<03_Use_Agent_mode.md>) · [Review a response →](<05_Review_a_response.md>) · section 4/9 of [Use a Genie Agent to explore business data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - Ask natural-language questions of your company data in a Genie Agent, read SQL-backed responses with visualizations, and give feedback that authors can use to improve the agent over time.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/talk-to-genie](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/talk-to-genie); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you enter a question, Genie uses table and column metadata, instructions provided by agent editors, and context from the current conversation thread to generate a response. If Genie can't answer the question, it might respond by asking a follow-up clarification question. Or, it might explain that it can't answer based on the provided information. You can continue to work with Genie to get an answer to your question by defining words, relationships, or business jargon in the conversation.

For example, if you ask something like, *“How many customers churned in the past year?”* Genie might need additional information, such as how *churn* is defined. It could respond with a clarifying question or state its limitations. You can then provide more context in the same conversation, which Genie uses to improve its understanding for future interactions in that thread.

Note

Genie, like other large language models (LLMs), can exhibit non-deterministic behaviors. This means that you might receive different outputs when submitting the same prompt multiple times.

## Edit your question

Edit your question to revise your original message and quickly iterate on a response. Refining your prompt helps Genie improve the specific answer without recalculating everything from scratch. Because Genie uses previous context to inform later responses, editing also helps keep the conversation focused and relevant. To edit a question, hover over the question you want to edit and click the pencil icon.
