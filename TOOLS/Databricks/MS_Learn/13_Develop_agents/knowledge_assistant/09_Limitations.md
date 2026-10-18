---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/knowledge_assistant/09_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/knowledge-assistant"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Knowledge Assistant to create a high-quality chatbot over your documents - Limitations

[← Manage knowledge assistants using the Databricks SDK](<08_Manage_knowledge_assistants_using.md>) · [overview ↑](<_index.md>) · section 9/9 of [Use Knowledge Assistant to create a high-quality chatbot over your documents](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Learn how to create a custom AI chatbot on your documents using Knowledge Assistant.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/knowledge-assistant](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/knowledge-assistant); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Files larger than 100 MB are automatically skipped during ingestion and are not included in the knowledge base.
- PDF, DOC, DOCX, PPT, and PPTX files with more than 500 pages are skipped during ingestion. For PowerPoint files (PPT, PPTX), each slide counts as a page. TXT and MD files have no page limit. Ingestion uses [`ai_parse_document`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_parse_document), which has a 500-page limit per document.
- Files with names that start with an underscore (`_`) or period (`.`) are automatically skipped during ingestion and are not included in the knowledge base.
- For knowledge sources that use files from a Unity Catalog table, only the selected content column is ingested. Other columns in the table knowledge source are not used.
- Only AI Search indexes that use one of the following embedding models are supported: `databricks-gte-large-en`, `databricks-bge-large-en`, or `databricks-qwen3-embedding-0-6b`.
