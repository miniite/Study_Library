---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/29_genie_space"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - genie\_space

[← external\_location (Unity Catalog)](<28_external_location_Unity_Catalog.md>) · [instance\_pool →](<30_instance_pool.md>) · section 29/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 29/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The Genie agent resource allows you to define [Genie agents](https://docs.databricks.com/api/workspace/genie/createspace) in a bundle. For more information about Genie agents, see [Genie Agents](<../../11_Genie/genie_agents.md>).

Genie spaces are supported in [Python for Declarative Automation Bundles](<../python_f37fab/_index.md>). See [databricks.bundles.genie\_spaces](https://databricks.github.io/cli/python/databricks.bundles.genie_spaces.html).

Note

Using Declarative Automation Bundles to define Genie agents is only supported if you are using the [direct deployment engine](<../direct.md>).

*Added in Databricks CLI version 1.3.0*

```yaml
genie_spaces:
  <genie_space-name>:
    <genie_space-field-name>: <genie_space-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `description` | String | The Genie agent description. *Added in Databricks CLI version 1.3.0* |
| `file_path` | String | The path to a local file (for example, `sales_analytics.geniespace.json`) that will be used instead of the `serialized_space` entry. |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 1.3.0* |
| `parent_path` | String | The parent folder path where the Genie agent will be registered. *Added in Databricks CLI version 1.3.0* |
| `permissions` | Sequence | The Genie agent permissions. See [permissions](<../reference_7081ff/05_permissions.md#permissions>). *Added in Databricks CLI version 1.3.0* |
| `serialized_space` | String | Required. The contents of the Genie Agent in serialized string form. This field provides the structure of the JSON string that represents the space's layout and components. If `file_path` is specified, it takes precendence over `serialized_space`. *Added in Databricks CLI version 1.3.0* |
| `title` | String | An optional title override for the Genie agent. *Added in Databricks CLI version 1.3.0* |
| `warehouse_id` | String | Required. The ID of the SQL warehouse to associate with the new space. *Added in Databricks CLI version 1.3.0* |

#### Examples

The following example defines a Genie agent resource:

```yaml
# databricks.yml
bundle:
  name: nyc-taxi-genie
  engine: direct # genie_spaces require the direct deployment engine

resources:
  genie_spaces:
    nyc_taxi_genie:
      title: 'NYC Taxi Trip Analysis'
      description: 'Ask questions about NYC taxi trip data in natural language'
      warehouse_id: <warehouse-id>
      file_path: ./nyc_taxi_genie.geniespace.json
      permissions:
        - level: CAN_RUN
          group_name: users
```

The corresponding `nyc_taxi_genie.geniespace.json` file holds the serialized definition of the space, including its data sources, instructions, and sample questions. It can also be specified in YAML in the `serialized_space` key instead.

```json
// nyc_taxi_genie.geniespace.json
{
  "version": 2,
  "config": {
    "sample_questions": [
      {
        "id": "11111111111111111111111111111111",
        "question": ["What is the average fare per trip?"]
      }
    ]
  },
  "data_sources": {
    "tables": [
      {
        "identifier": "samples.nyctaxi.trips",
        "column_configs": [
          { "column_name": "fare_amount" },
          { "column_name": "pickup_zip" },
          { "column_name": "tpep_pickup_datetime" },
          { "column_name": "trip_distance" }
        ]
      }
    ]
  },
  "instructions": {
    "text_instructions": [
      {
        "id": "22222222222222222222222222222222",
        "content": ["Fare amounts are in USD. When asked about revenue, use SUM(fare_amount)."]
      }
    ]
  }
}
```
