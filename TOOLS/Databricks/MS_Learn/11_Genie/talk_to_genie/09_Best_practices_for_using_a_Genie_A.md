---
id: "TOOLS/Databricks/MS_Learn/11_Genie/talk_to_genie/09_Best_practices_for_using_a_Genie_A"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/talk-to-genie"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use a Genie Agent to explore business data - Best practices for using a Genie Agent

[← Share a conversation](<08_Share_a_conversation.md>) · [overview ↑](<_index.md>) · section 9/9 of [Use a Genie Agent to explore business data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Ask natural-language questions of your company data in a Genie Agent, read SQL-backed responses with visualizations, and give feedback that authors can use to improve the agent over time.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/talk-to-genie](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/talk-to-genie); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following list includes recommended best practices for using Genie Agents:

- **Ask one question at a time**: Genie is best at answering clear and precise questions directly connected to the available data. To get the best results, ask a specific question. See [What questions can I ask?](#example-questions) for examples of what constitutes a good question. You can ask additional questions that build on the previous interactions. Organize your questions by using separate conversation threads for each topic.
- **Break up complex questions**: Break up complex questions into smaller parts when asking Genie. Adding clauses incrementally often produces better results than requesting everything at once.
- **Provide feedback on response quality**: Genie Agents improve when users provide feedback. When you rate the response quality and request response reviews, agent creators can review that feedback and use it to decide how to further refine the agent.
- **Request reviews and add comments**: You can communicate asynchronously with the agent author or editor by requesting and including a comment. This flags the response for the agent authors, who can inspect the response and either confirm it is correct, or provide a correction if not.
- **Update queries with fresh data**: If you have recurring questions for which you want to refresh the query results, use the threaded chat history to open the original response and the generated SQL. You can rerun the query without having to generate a new one.
- **Communicate context to agent editors**: If you find yourself explaining the same context multiple times in your conversations, consider contacting the agent's managers so that they can incorporate that context into the agent's instructions.
- **Carefully review responses**: Genie can sometimes respond with hallucinations or errors, as with other large language model (LLM) tools. Check the accuracy of the provided responses.
