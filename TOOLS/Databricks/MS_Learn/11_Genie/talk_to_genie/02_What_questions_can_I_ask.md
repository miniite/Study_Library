---
id: "TOOLS/Databricks/MS_Learn/11_Genie/talk_to_genie/02_What_questions_can_I_ask"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/talk-to-genie"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use a Genie Agent to explore business data - What questions can I ask?

[← Overview](<01_Overview.md>) · [Use Agent mode →](<03_Use_Agent_mode.md>) · section 2/9 of [Use a Genie Agent to explore business data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Ask natural-language questions of your company data in a Genie Agent, read SQL-backed responses with visualizations, and give feedback that authors can use to improve the agent over time.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/talk-to-genie](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/talk-to-genie); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Genie's model for translating text into SQL uses Chain-of-Thought reasoning to break each question into clear steps. First, it identifies the relevant columns and instructions; next, it plans the SQL generation; and finally, it combines the parts into a single query.

This approach enables Genie to select precise filter conditions and address nuanced questions. However, it does not interpret query results or offer recommendations. For the best outcomes, ask specific, data-driven questions rather than seeking explanations or advice.

The table below outlines example question types Genie can answer and non-examples of questions it cannot process effectively.

| Questions Genie can answer | Questions Genie cannot answer |
| --- | --- |
| What were the sales this quarter? | Why were sales low this quarter? |
| Which customers generated the most revenue? | How can I get more revenue from Customer M? |
| Which sales representatives generated the most revenue? | What incentives should I offer my sales team to generate more revenue? |
| What were the top-performing marketing campaigns in 2024? | How can I improve my marketing strategy? |
| Which sales regions generated the most profit? | What are the best sales regions? |

For quick data questions that you want answered fast, use Agent mode with Flash (Beta). For complex, exploratory questions that investigate causes and patterns, use standard Agent mode. See [Use Agent mode](#agent-mode) and [Choose the right mode](<../concepts/_index.md>).
