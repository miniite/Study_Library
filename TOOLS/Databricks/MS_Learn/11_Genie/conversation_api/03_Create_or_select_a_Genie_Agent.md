---
id: "TOOLS/Databricks/MS_Learn/11_Genie/conversation_api/03_Create_or_select_a_Genie_Agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/conversation-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use the Genie Agents API - Create or select a Genie Agent

[← Getting started](<02_Getting_started.md>) · [Create or select a Genie Agent - Create a new agent →](<04_Create_or_select_a_Genie_Agent_Cre.md>) · section 3/9 of [Use the Genie Agents API](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Use the Genie API to integrate Genie Agents into apps and deploy agents across workspaces, with links to the Agent mode and Conversation API references.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/conversation-api](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/conversation-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A well-structured Genie Agent has the following characteristics:

- **Uses well-annotated data**: Genie relies on table metadata and column comments. Verify that your Unity Catalog data sources have clear, descriptive comments.
- **Is user tested**: Test your agent by asking questions you expect from end users. Use testing to create and refine example SQL queries.
- **Includes company-specific context**: Add instructions, example SQL, and functions. See  [Add SQL examples and instructions](<../tune_quality/_index.md>). Aim for at least five tested example SQL queries.
- **Uses benchmarks to test accuracy**: Add at least five benchmark questions based on anticipated user questions. See [Benchmarks](<../monitor/05_Benchmarks.md#benchmarks>).

For more information on creating an agent, see [Create and manage a Genie Agent](<../set_up/_index.md>) and [Curate an effective Genie Agent](<../best_practices.md>).

You can either create a new Genie Agent or use an existing one:
