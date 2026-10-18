---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/info_extraction"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/info-extraction"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Information Extraction

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/info-extraction)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to extract information from a large volume of unlabeled or labeled text documents using Information Extraction.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/info-extraction](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/info-extraction); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This page covers the new version of Information Extraction. For information about the previous version, see [Use Information Extraction (legacy)](<../key_info_extraction/_index.md>)

Information Extraction transforms unstructured documents and text into key, structured insights using a defined schema. This lets you use information embedded in unstructured text, PDFs, images, or tables directly for analysis, reporting, or downstream agents and applications.

Examples of Information Extraction include:

- Extracting legal parties and terms from contracts.
- Extracting line items and payment terms from invoices.
- Pulling key details from medical records and notes.

Information Extraction uses [default storage](<../../25_Administration/default_storage.md>) to store temporary data transformations, model checkpoints, and internal metadata that power each agent. When you delete an agent, Databricks removes all data associated with the agent from default storage.

Information extraction is available through the [Agent Bricks UI](#ui), in [SQL](#sql), and with the [REST API](#rest-api).

## Sections (read in order)

1. [Create an information extraction agent in the UI](<01_Create_an_information_extraction_a.md>)
2. [Extract information in SQL](<02_Extract_information_in_SQL.md>)
3. [Extract information with the REST API](<03_Extract_information_with_the_REST.md>)
