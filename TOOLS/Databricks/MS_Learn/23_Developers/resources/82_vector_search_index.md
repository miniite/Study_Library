---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/82_vector_search_index"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - vector\_search\_index

[← vector\_search\_endpoint](<81_vector_search_endpoint.md>) · [volume (Unity Catalog) →](<83_volume_Unity_Catalog.md>) · section 82/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 82/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The vector\_search\_index resource allows you to define [vector search indexes](https://docs.databricks.com/api/workspace/vectorsearchindexes/createindex) in a bundle. For information about vector search, see [Databricks AI Search](<../../13_Develop_agents/ai_search/_index.md>).

Vector search indexes are supported in [Python for Declarative Automation Bundles](<../python_f37fab/_index.md>). See [databricks.bundles.vector\_search\_indexes](https://databricks.github.io/cli/python/databricks.bundles.vector_search_indexes.html).

*Added in Databricks CLI version 1.1.0*

```yaml
vector_search_indexes:
  <vector_search_index-name>:
    <vector_search_index-field-name>: <vector_search_index-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `delta_sync_index_spec` | Map | Specification for Delta Sync Index. Required if `index_type` is `DELTA_SYNC`. See [vector\_search\_index.delta\_sync\_index\_spec](#vector_search_index-delta_sync_index_spec). *Added in Databricks CLI version 1.1.0* |
| `direct_access_index_spec` | Map | Specification for Direct Vector Access Index. Required if `index_type` is `DIRECT_ACCESS`. See [vector\_search\_index.direct\_access\_index\_spec](#vector_search_index-direct_access_index_spec). *Added in Databricks CLI version 1.1.0* |
| `endpoint_name` | String | Required. Name of the endpoint to be used for serving the index. *Added in Databricks CLI version 1.1.0* |
| `grants` | Sequence | The grants associated with the vector search index. See [grant](#grants). *Added in Databricks CLI version 1.1.0* |
| `index_subtype` | String | (Beta) The subtype of the index. Valid values are `HYBRID` and `FULL_TEXT`. `VECTOR` is not supported. *Added in Databricks CLI version 1.1.0* |
| `index_type` | String | Required. The type of the index. Valid values are:   - `DELTA_SYNC`: An index that automatically syncs with a source Delta Table, automatically and incrementally updating the index as the underlying data changes. - `DIRECT_ACCESS`: An index that supports direct read and write of vectors and metadata through the REST and SDK APIs. With this model, the user manages index updates.   *Added in Databricks CLI version 1.1.0* |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 1.1.0* |
| `name` | String | Required. Name of the index. *Added in Databricks CLI version 1.1.0* |
| `primary_key` | String | Required. Primary key of the index. *Added in Databricks CLI version 1.1.0* |

### vector\_search\_index.delta\_sync\_index\_spec

**`Type: Map`**

Specification for a Delta Sync Index.

*Added in Databricks CLI version 1.1.0*

| Key | Type | Description |
| --- | --- | --- |
| `columns_to_index` | Sequence | Optional. Alias for `columns_to_sync`. Select the columns to include in the vector index. If this field is blank, all columns from the source table are included. The primary key column and embedding source column or embedding vector column are always included. Only one of `columns_to_sync` or `columns_to_index` may be specified. |
| `columns_to_sync` | Sequence | Optional. Select the columns to sync with the vector index. If this field is blank, all columns from the source table are synced with the index. The primary key column and embedding source column or embedding vector column are always synced. |
| `embedding_source_columns` | Sequence | The columns that contain the embedding source. |
| `embedding_vector_columns` | Sequence | The columns that contain the embedding vectors. |
| `embedding_writeback_table` | String | Optional. Name of the Delta table to sync the vector index contents and computed embeddings to. |
| `pipeline_type` | String | Pipeline execution mode. Valid values are:   - `TRIGGERED`: The system stops processing after successfully refreshing the source table in the pipeline once, ensuring the table is updated based on the data available when the update started. - `CONTINUOUS`: The pipeline processes new data as it arrives in the source table to keep the vector index fresh. |
| `source_table` | String | The name of the source table. |

### vector\_search\_index.direct\_access\_index\_spec

**`Type: Map`**

Specification for a Direct Vector Access Index.

*Added in Databricks CLI version 1.1.0*

| Key | Type | Description |
| --- | --- | --- |
| `embedding_source_columns` | Sequence | The columns that contain the embedding source. The format should be `array[double]`. |
| `embedding_vector_columns` | Sequence | The columns that contain the embedding vectors. The format should be `array[double]`. |
| `schema_json` | String | The schema of the index in JSON format. Supported types are `integer`, `long`, `float`, `double`, `boolean`, `string`, `date`, `timestamp`. Supported types for vector columns: `array<float>`, `array<double>`. |

#### Example

The following example defines a Delta Sync vector search index:

```yaml
resources:
  vector_search_endpoints:
    my_endpoint:
      name: my-endpoint
      endpoint_type: STANDARD
  vector_search_indexes:
    my_index:
      name: main.default.my_index
      endpoint_name: ${resources.vector_search_endpoints.my_endpoint.name}
      primary_key: id
      index_type: DELTA_SYNC
      delta_sync_index_spec:
        source_table: main.default.source
        pipeline_type: TRIGGERED
      grants:
        - principal: data-engineers
          privileges: [SELECT]
```
