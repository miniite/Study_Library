---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/track_cost_tutorial/03_Step_3_Analyze_usage_by_team_or_pr"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/track-cost-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Track foundation model spend by user, team, or project - Step 3: Analyze usage by team or project

[← Step 2: Set up usage and spend tracking by team or project](<02_Step_2_Set_up_usage_and_spend_trac.md>) · [Step 4: Analyze dollar spend by team or project →](<04_Step_4_Analyze_dollar_spend_by_tea.md>) · section 3/5 of [Tutorial: Track foundation model spend by user, team, or project](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Track foundation model spend with Unity Gateway: attribute cost by user across model services, then by team or project with service tags and request tags.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/track-cost-tutorial](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/track-cost-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Tip

[Genie Code](<../../11_Genie/genie_code.md>) can do this for you. Try this example prompt:

```
Query system.ai_gateway.usage for the past 30 days to show request count and total tokens by the 'team' service tag in endpoint_tags, model service, and destination model. Sort by total tokens, highest first.
```

With tags in place, aggregate usage in `system.ai_gateway.usage`, which captures request and token metrics for **every request routed to Azure Databricks-provided and external provider models**. Group by `endpoint_tags['team']` for service tags, or by `request_tags['project']` for request tags:

### Service tags

```sql
SELECT
  endpoint_tags['team'] AS team,
  endpoint_name,
  destination_model,
  COUNT(*) AS request_count,
  SUM(total_tokens) AS total_tokens
FROM system.ai_gateway.usage
WHERE endpoint_tags['team'] IS NOT NULL
GROUP BY endpoint_tags['team'], endpoint_name, destination_model
ORDER BY total_tokens DESC;
```

### Request tags

```sql
SELECT
  request_tags['project'] AS project,
  endpoint_name,
  destination_model,
  COUNT(*) AS request_count,
  SUM(total_tokens) AS total_tokens
FROM system.ai_gateway.usage
WHERE request_tags['project'] IS NOT NULL
GROUP BY request_tags['project'], endpoint_name, destination_model
ORDER BY total_tokens DESC;
```

To explore either breakdown without SQL, use the tag filters on the [Cost analysis page](<../cost_observability/03_Observability.md#observability>).
