---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/key_info_extraction/01_What_is_Information_Extraction"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/key-info-extraction"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Information Extraction (legacy) - What is Information Extraction?

[← overview](<_index.md>) · [Requirements →](<02_Requirements.md>) · section 1/8 of [Use Information Extraction (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Learn how to extract information from a large volume of unlabeled or labeled text documents using Information Extraction.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/key-info-extraction](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/key-info-extraction); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Information Extraction supports information extraction and simplifies the process of transforming a large volume of unlabeled text documents into a structured table with extracted information for each document.

Examples of information extraction include:

- Extracting prices and lease information from contracts.
- Organizing data from customer notes.
- Getting important details from news articles.

Information Extraction leverages automated evaluation capabilities, including MLflow and [Agent Evaluation](<../eval_monitor.md>), to enable rapid assessment of the cost-quality tradeoff for your specific extraction task. This assessment allows you to make informed decisions about the balance between accuracy and resource investment.

Information Extraction uses [default storage](<../../25_Administration/default_storage.md>) to store temporary data transformations, model checkpoints, and internal metadata that power each agent. On agent deletion, all data associated with the agent is removed from default storage.
