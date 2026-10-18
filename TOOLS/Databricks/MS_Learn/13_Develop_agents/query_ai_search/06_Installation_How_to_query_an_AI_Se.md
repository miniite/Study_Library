---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/query_ai_search/06_Installation_How_to_query_an_AI_Se"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/query-ai-search"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query an AI Search index - Installation + How to query an AI Search index - Log query payloads (Beta)

[← Installation + How to query an AI Search index - SQL](<05_Installation_How_to_query_an_AI_Se.md>) · [Installation + How to query an AI Search index - Pagination →](<07_Installation_How_to_query_an_AI_Se.md>) · section 6/12 of [Query an AI Search index](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/12)** - Query a Databricks AI Search index with the Python SDK, REST API, or SQL using ANN, hybrid, or full-text search, plus filters, pagination, and reranking.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/query-ai-search](https://learn.microsoft.com/en-us/azure/databricks/ai-search/query-ai-search); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Query payload logging writes AI Search query requests and responses to the `system.telemetry.otel_logs` system table for monitoring and retrieval quality analysis. It is available for indexes on standard and storage-optimized endpoints. When you create an index in Catalog Explorer with the **AI Search Quality Mode** preview enabled, query payload logging is on by default.

To use query payload logging, your workspace must be Unity Catalog-enabled and enrolled in the **AI Search Quality Mode** beta on the **Previews** page. To change the setting, you must have `USE CATALOG` on the index's catalog, `USE SCHEMA` on its schema, and `MODIFY` on the index.

On the index page in Catalog Explorer, use **Query payload logging** in the right sidebar to turn logging on or off.

To turn query payload logging on or off with the Python SDK, use `update_index_payload_logging()`. Indexes created with the SDK have query payload logging off unless you pass `payload_logging_enabled=True` when you create the index.

```python
from databricks.ai_search.client import AISearchClient

client = AISearchClient()
client.update_index_payload_logging(
    index_name="catalog.schema.index_name",
    payload_logging_enabled=True,
)
```

Set `payload_logging_enabled=False` to turn off logging.

By default, only account admins who are also metastore admins can read query payload logs. To grant another user access, see [Grant access to system tables](<../../25_Administration/system_tables/_index.md>).

The following query returns AI Search payload logs for an index:

```sql
SELECT time, attributes, body
FROM system.telemetry.otel_logs
WHERE service_name = 'ai-search'
  AND attributes:['index_id']::STRING = '<index-id>'
ORDER BY time DESC;
```
