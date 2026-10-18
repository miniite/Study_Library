---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/info_extraction/03_Extract_information_with_the_REST"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/info-extraction"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Information Extraction - Extract information with the REST API

[← Extract information in SQL](<02_Extract_information_in_SQL.md>) · [overview ↑](<_index.md>) · section 3/3 of [Information Extraction](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to extract information from a large volume of unlabeled or labeled text documents using Information Extraction.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/info-extraction](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/info-extraction); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the REST API to extract structured fields from applications, services, and automation workflows. See the [REST API docs](https://docs.databricks.com/api/ai-functions/v1/ai-extract) for reference.

The default rate limit for `ai_extract` REST API requests is 120 requests per minute per workspace. Contact your Databricks account team to request a higher limit.

The following example extracts structured fields from invoice text:

```bash
curl -X POST "$DATABRICKS_HOST/api/2.0/ai-functions/ai-extract" \
     -H "Authorization: Bearer $DATABRICKS_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{
  "content": "Invoice #12345 from Acme Corp for $1,250.00 dated 2024-01-15",
  "schema": {
    "vendor_name": {
      "type": "string"
    },
    "total_amount": {
      "type": "number"
    }
  }
}'
```

## Limitations

- See [Limitations](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_extract#limitations)

- Information Extraction agents have a 128k token max context length.
- Union schema types are not supported.
