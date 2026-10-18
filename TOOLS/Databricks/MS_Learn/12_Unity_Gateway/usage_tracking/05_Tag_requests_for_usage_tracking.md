---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/usage_tracking/05_Tag_requests_for_usage_tracking"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/usage-tracking"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Track model usage - Tag requests for usage tracking

[← Nested column schemas](<04_Nested_column_schemas.md>) · [overview ↑](<_index.md>) · section 5/5 of [Track model usage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to monitor model usage for Unity Gateway services using the usage tracking system table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/usage-tracking](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/usage-tracking); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Request tags are custom key-value pairs that the caller attaches to individual requests. Use request tags to attribute usage by project, team, environment, end user, or any other dimension relevant to your organization. Request tags are logged to the `system.ai_gateway.usage` table and can be used to filter, aggregate, and analyze usage data.

To tag individual requests, include the `Databricks-Ai-Gateway-Request-Tags` HTTP header with a JSON object mapping string keys to string values. Request tags are logged to the `request_tags` column in the usage table and in [inference tables](<../inference_tables.md>).

For examples showing how to set request tags with REST API, OpenAI SDK, and Anthropic SDK, see [Request tagging](<../request_tagging.md>).

For example, you can aggregate usage by project using request tags:

```sql
SELECT
  request_tags['project'] AS project,
  COUNT(*) AS request_count,
  SUM(total_tokens) AS total_tokens
FROM system.ai_gateway.usage
WHERE request_tags['project'] IS NOT NULL
GROUP BY request_tags['project']
ORDER BY total_tokens DESC;
```

## Limitations

- Unity Gateway doesn't track token usage for non-streaming, non-embedding responses larger than 1 MiB.

## Additional resources

- [AI governance with Unity Gateway](<../../28_AI_governance/ai_gateway.md>)
- [Create a custom model service](<../model_services/_index.md>)
- [Query foundation and embedding models](<../query_model_services.md>)
- [coding agent integration](<../coding_agent_quickstart.md>)
- [Log requests and responses to inference tables](<../inference_tables.md>)
- [Apply rate limits to model and MCP services](<../rate_limits.md>)
