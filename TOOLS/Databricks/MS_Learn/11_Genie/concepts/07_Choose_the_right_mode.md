---
id: "TOOLS/Databricks/MS_Learn/11_Genie/concepts/07_Choose_the_right_mode"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Genie Agents concepts - Choose the right mode

[← Agent mode](<06_Agent_mode.md>) · [How data access works →](<08_How_data_access_works.md>) · section 7/8 of [Genie Agents concepts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Genie Agents turn natural-language questions into SQL and return results governed by each user's own Unity Catalog permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/concepts](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Genie Agents answers questions in Chat mode or Agent mode. Agent mode runs as standard Agent mode or as Flash, a faster Agent mode option. Each mode suits a different kind of question:

| Mode | Best for | Trade-off |
| --- | --- | --- |
| Chat mode | Questions about structured data that Genie can answer with a single SQL query. | Cannot analyze unstructured files, use MCP connectors, or break a complex question into multiple steps. |
| Standard Agent mode | Complex, exploratory questions, such as investigating why a metric changed. Returns a detailed report with citations, visualizations, and supporting tables. | Takes longer to respond than the other modes. |
| Agent mode: Flash (Beta) | Simple questions that you want answered fast, such as "Break down customers by region" or "How many support tickets are still open?" Returns concise, accurate answers. | Prioritizes speed over depth. |

## Language support

You can use Genie Agents in languages other than English, such as Portuguese and French. However, the underlying agent framework wraps prompts in English.

Azure Databricks recommends that agent creators add as much metadata as possible in their language of choice. Genie responses might sometimes appear in English due to the underlying system prompts.
