---
id: "TOOLS/Databricks/MS_Learn/11_Genie/volumes/01_What_you_can_ask_a_Genie_Agent_abo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/volumes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Analyze files in volumes with a Genie Agent - What you can ask a Genie Agent about your files

[← overview](<_index.md>) · [How a Genie Agent analyzes files →](<02_How_a_Genie_Agent_analyzes_files.md>) · section 1/7 of [Analyze files in volumes with a Genie Agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Attach Unity Catalog volumes to a Genie Agent so business users can ask questions across PDFs and slide decks. Content search indexes them automatically.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/volumes](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/volumes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By attaching volumes to an agent, business users can combine data from documents such as support tickets, sales call logs, and policy files with data from the agent's structured tables. Users can then answer questions such as:

- Which support issues are taking the longest to resolve, and what are customers saying in escalation requests?
- Why are late-stage sales opportunities stalling, and what objections appear most often in sales call logs?
- Which regions are underperforming, and what internal escalation policies apply?

## When to use file analysis in a Genie Agent

Attach volumes to a Genie Agent when you want a specialized agent for a specific domain. Choose a different approach when your needs are broader:

- Use [Genie One](<../genie_one/_index.md>) as a unified entry point for all questions about your structured data. Genie One can call a Genie Agent to answer questions about files.
- Build a custom [Multi-Agent Supervisor](<../../13_Develop_agents/multi_agent_supervisor/_index.md>) only when you need fine-grained control over agent behavior, such as model selection, chunking strategy, or orchestrating multiple sub-agents.
- Use [file upload](<../file_upload.md>) to blend a local CSV or Excel file into a single conversation instead of analyzing files stored in volumes.
