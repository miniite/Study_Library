---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/info_extraction/02_Extract_information_in_SQL"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/info-extraction"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Information Extraction - Extract information in SQL

[← Create an information extraction agent in the UI](<01_Create_an_information_extraction_a.md>) · [Extract information with the REST API →](<03_Extract_information_with_the_REST.md>) · section 2/3 of [Information Extraction](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to extract information from a large volume of unlabeled or labeled text documents using Information Extraction.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/info-extraction](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/info-extraction); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Call [`ai_extract`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_extract) in SQL to extract fields at scale:

```sql
SELECT ai_extract(
  'Invoice #12345 from Acme Corp for $1,250.00 dated 2024-01-15',
  '{
    "invoice_id": {"type": "string", "description": "Unique invoice identifier"},
    "vendor_name": {"type": "string", "description": "Legal business name"},
    "total_amount": {"type": "number", "description": "Total invoice amount"},
    "invoice_date": {"type": "string", "description": "Date in YYYY-MM-DD format"}
  }',
  options => map('version', '2.1')
);
```

See the [`ai_extract`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_extract) SQL reference.
