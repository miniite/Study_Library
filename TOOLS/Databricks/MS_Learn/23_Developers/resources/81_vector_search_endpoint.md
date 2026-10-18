---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/81_vector_search_endpoint"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - vector\_search\_endpoint

[← synced\_database\_table](<80_synced_database_table.md>) · [vector\_search\_index →](<82_vector_search_index.md>) · section 81/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 81/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The vector\_search\_endpoint resource allows you to define [AI Search endpoints](https://docs.databricks.com/api/workspace/vectorsearchendpoints/createendpoint) in a bundle. For information about AI Search, see [Databricks AI Search](<../../13_Develop_agents/ai_search/_index.md>).

Vector search endpoints are supported in [Python for Declarative Automation Bundles](<../python_f37fab/_index.md>). See [databricks.bundles.vector\_search\_endpoints](https://databricks.github.io/cli/python/databricks.bundles.vector_search_endpoints.html).

Note

Using Declarative Automation Bundles to define vector search endpoints is only supported if you are using the [direct deployment engine](<../direct.md>).

*Added in Databricks CLI version 0.298.0*

```yaml
vector_search_endpoints:
  <vector_search_endpoint-name>:
    <vector_search_endpoint-field-name>: <vector_search_endpoint-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `budget_policy_id` | String | The ID of the budget policy to use for this endpoint. *Added in Databricks CLI version 0.298.0* |
| `endpoint_type` | String | Type of endpoint. Valid values are `STORAGE_OPTIMIZED` and `STANDARD`. *Added in Databricks CLI version 0.298.0* |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 0.298.0* |
| `name` | String | The name of the AI Search endpoint. *Added in Databricks CLI version 0.298.0* |
| `permissions` | Sequence | The permissions to apply to the AI Search endpoint. Allowed levels are `CAN_CREATE`, `CAN_MANAGE`, and `CAN_USE`. See [permissions](<../reference_7081ff/05_permissions.md#permissions>). *Added in Databricks CLI version 0.298.0* |
| `target_qps` | Integer | The target queries per second for the AI Search endpoint. Mutually exclusive with `num_replicas`. The actual replica count is calculated at index creation or sync time based on this value. This is a best-effort target; the system does not guarantee that this QPS is achieved. *Added in Databricks CLI version 0.299.2* |

#### Example

The following example defines an AI Search endpoint:

```yaml
# databricks.yml
bundle:
  name: vector-search-example
  engine: direct # Vector Search requires the direct deployment engine

resources:
  vector_search_endpoints:
    my_vector_search_endpoint:
      name: my_vector_search_endpoint
      endpoint_type: STANDARD
```
