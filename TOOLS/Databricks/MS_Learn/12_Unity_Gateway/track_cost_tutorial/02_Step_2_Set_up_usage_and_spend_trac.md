---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/track_cost_tutorial/02_Step_2_Set_up_usage_and_spend_trac"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/track-cost-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Track foundation model spend by user, team, or project - Step 2: Set up usage and spend tracking by team or project

[← Prerequisites + Step 1: See which users are driving spend](<01_Prerequisites_Step_1_See_which_use.md>) · [Step 3: Analyze usage by team or project →](<03_Step_3_Analyze_usage_by_team_or_pr.md>) · section 2/5 of [Tutorial: Track foundation model spend by user, team, or project](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Track foundation model spend with Unity Gateway: attribute cost by user across model services, then by team or project with service tags and request tags.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/track-cost-tutorial](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/track-cost-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Spend by user tells you *who*, but not *which team or project*. To attribute token usage to a team or project, tag your traffic based on how your model services map to teams or projects:

- **Service (endpoint) tags**: when each team or project has its own model service. The tag applies to every request routed through that model service, so you set it once.
- **Request tags**: when many teams or projects share the same model service. The caller sets the tag per request, so you attribute usage *within* a shared service.

### Service tags

Add a tag such as `team` or `project` to the model service. Every request routed through it inherits the tag.

1. In the workspace UI, go to **AI Gateway** and open the model service.
2. On the model service **Overview** page, under the **Tags** section, add a tag such as `team` = `ml-platform`.

Service tags appear in the `endpoint_tags` field in `system.ai_gateway.usage` and propagate to the `custom_tags` field in `system.billing.usage`. For details on creating and configuring model services, see [Create a custom model service](<../model_services/_index.md>) .

### Request tags

Attach a tag such as `project` to individual requests with the `Databricks-Ai-Gateway-Request-Tags` HTTP header, a JSON object mapping string keys to string values:

```
Databricks-Ai-Gateway-Request-Tags: {"project": "chatbot", "team": "ml-platform"}
```

Request tags appear in the `request_tags` field in `system.ai_gateway.usage`. For examples that set the header with the OpenAI SDK, Anthropic SDK, and REST API, see [Request tagging](<../request_tagging.md>).

Note

Which tag to use for cost attribution depends on the model:

- **Azure Databricks-provided models**: use **service tags**. Only service tags propagate to `system.billing.usage`.
- **External provider models**: use **service or request tags**. Both propagate to `system.ai_gateway.external_model_spend`, which captures external model spend estimates.
