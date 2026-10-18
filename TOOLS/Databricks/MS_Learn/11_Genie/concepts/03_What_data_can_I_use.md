---
id: "TOOLS/Databricks/MS_Learn/11_Genie/concepts/03_What_data_can_I_use"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Genie Agents concepts - What data can I use?

[← Key concepts](<02_Key_concepts.md>) · [How Genie Agents generates a response →](<04_How_Genie_Agents_generates_a_respo.md>) · section 3/8 of [Genie Agents concepts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Genie Agents turn natural-language questions into SQL and return results governed by each user's own Unity Catalog permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/concepts](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A Genie Agent is based on data registered to Unity Catalog, including managed tables, external tables, foreign tables, views, metric views, and materialized views. Genie uses the metadata attached to Unity Catalog objects, as well as an author-curated agent-level knowledge store, to generate responses. Well-annotated datasets, paired with specific instructions that you provide, are key to creating a positive experience for end users.

Note

In Chat mode, Genie works with structured data only. It cannot answer questions about unstructured data such as PDFs, Word documents, or other file-based content. To query unstructured files stored in Unity Catalog volumes (Beta), use Agent mode. See [Analyze files in volumes with a Genie Agent](<../volumes/_index.md>). To give a Genie Agent access to external documents and tools such as Google Drive and Slack, attach MCP connectors and use Agent mode. See [Connect a Genie Agent to external tools and sources](<../external_tools.md>).
