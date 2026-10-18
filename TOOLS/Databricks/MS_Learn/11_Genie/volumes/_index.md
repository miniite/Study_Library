---
id: "TOOLS/Databricks/MS_Learn/11_Genie/volumes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/volumes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Analyze files in volumes with a Genie Agent

**Learn page, split into 7 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/volumes)

<!-- explainer:start -->
> **From Microsoft Learn** - Attach Unity Catalog volumes to a Genie Agent so business users can ask questions across PDFs and slide decks. Content search indexes them automatically.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/volumes](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/volumes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A Genie Agent can analyze the unstructured files stored in Unity Catalog volumes, such as PDFs, Word documents, slide decks, and images. An agent author attaches volumes to the agent, and business users ask questions about their content alongside the agent's structured data in a single conversation.

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use it, a workspace admin must turn on **Analyze Files in Volumes with Genie Agents** from the **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

Note

Genie Agents were formerly known as Genie Spaces.

## Sections (read in order)

1. [What you can ask a Genie Agent about your files](<01_What_you_can_ask_a_Genie_Agent_abo.md>)
2. [How a Genie Agent analyzes files](<02_How_a_Genie_Agent_analyzes_files.md>)
3. [Requirements](<03_Requirements.md>)
4. [Attach volumes to a Genie Agent](<04_Attach_volumes_to_a_Genie_Agent.md>)
5. [Content search supported regions](<05_Content_search_supported_regions.md>)
6. [Limitations](<06_Limitations.md>)
7. [Frequently asked questions](<07_Frequently_asked_questions.md>)
