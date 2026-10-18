---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/create_ai_search/04_Create_an_AI_Search_index"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/create-ai-search"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create AI Search endpoints and indexes - Create an AI Search index

[← (Optional) Create and configure an endpoint to serve the embedding model](<03_Optional_Create_and_configure_an_e.md>) · [Update an AI Search index →](<05_Update_an_AI_Search_index.md>) · section 4/5 of [Create AI Search endpoints and indexes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Create Databricks AI Search endpoints and indexes using the UI, Python SDK, or REST API, and configure an endpoint to serve the embedding model of your choice.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/create-ai-search](https://learn.microsoft.com/en-us/azure/databricks/ai-search/create-ai-search); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can create an AI Search index using the UI, the Python SDK, or the REST API. The UI is the simplest approach.

There are two types of indexes:

- **Delta Sync Index** automatically syncs with a source table, incrementally updating the index as the underlying data in the source table changes. Supported source types include Delta Lake tables, streaming tables, or managed tables using Iceberg v3 or above.
- **Direct Vector Access Index** supports direct read and write of vectors and metadata. The user is responsible for updating this table using the REST API or the Python SDK. This type of index cannot be created using the UI. You must use the REST API or the SDK.

Delta Sync Indexes support the following search modes:

- **Vector search** (ANN or hybrid): Requires embedding columns. Supports both standard and storage-optimized endpoints. You can also use `query_type="FULL_TEXT"` for keyword search on these indexes.
- **Dedicated full-text search index** (Beta): A Delta Sync Index created without any embedding columns, for keyword-only search. Available only on storage-optimized endpoints using triggered sync mode. See [Create a full-text search index](#create-full-text-index).

### Automatic language detection

During sync, Databricks detects the dominant language for each text column and uses a language-specific analyzer. This applies to indexes on standard and storage-optimized endpoints. Supported languages are English, Chinese, Japanese, Korean, German, French, Spanish, Italian, Portuguese, and Russian.

Note

The column name `_id` is reserved. If your source table has a column named `_id`, rename it before creating an AI Search index.

### Create index using the UI

1. In the left sidebar, click **Catalog** to open the Catalog Explorer UI.
2. Navigate to the source table you want to use.
3. Click the **Create** button at the upper-right, and select **Vector search index** from the drop-down menu.

   ![Create index button](<../../_media/create_index_button_cfff36_bc6084.png>)
4. Use the selectors in the dialog to configure the index.

   ![create index dialog](<../../_media/create_index_form_50ce08_cfa2c4.png>)

   #### Index structure

   **Name**: Name to use for the online table in Unity Catalog. The name requires a three-level namespace, `<catalog>.<schema>.<name>`. Names cannot contain spaces, periods, forward slashes, or control characters.

   **Index type**: Select **Hybrid** to support both semantic (vector) and keyword search on the same index. Select **Full-Text** for keyword-only search without embeddings. See [Create a full-text search index (Beta)](#create-full-text-index) for full-text index requirements.

   **Primary key**: Column to use as a primary key.

   #### Embeddings

   **Embedding source**: Indicate if you want Databricks to compute embeddings for a text column in the source table (**Compute embeddings**), or if your source table contains precomputed embeddings (**Use existing embeddings**).

   - If you selected **Compute embeddings**, select the column that you want embeddings computed for. A Databricks-managed embedding model is selected by default. To use a different model, expand **Advanced settings** and choose from the **Embedding model** dropdown. Only text columns are supported.

     - For production applications using standard endpoints, Databricks recommends using the foundation model `databricks-qwen3-embedding-0-6b` with a provisioned throughput serving endpoint.
     - For production applications using storage-optimized endpoints with Databricks-hosted models, use the model name directly (for example, `databricks-qwen3-embedding-0-6b`) as the embedding model endpoint. Storage optimized endpoints use `ai_query` with batch inference at ingestion time, providing high throughput for the embedding job. If you prefer to use a provisioned throughput endpoint for querying, specify it in the `model_endpoint_name_for_query` field when you create the index.
   - If you selected **Use existing embeddings**, select the column that contains the precomputed embeddings and the embedding dimension. The format of the precomputed embedding column should be `array[float]`. For storage-optimized endpoints, the embedding dimension must be evenly divisible by 16.

   **Save computed embeddings**: Toggle this setting to save the generated embeddings to a Unity Catalog table. For more information, see [Save generated embedding table](#sync-embeddings-table).

   #### Compute resources

   **Vector Search endpoint**: Select the vector search endpoint to store the index.

   **Sync mode**: **Continuous** keeps the index in sync with seconds of latency. However, it has a higher cost associated with it since a compute cluster is provisioned to run the continuous sync streaming pipeline.

   - For standard endpoints, both **Continuous** and **Triggered** perform incremental updates, so only data that has changed since the last sync is processed.
   - For storage-optimized endpoints, every sync partially rebuilds the index. For managed indexes on subsequent syncs, any generated embeddings where the source row has not changed are reused and do not need to be recomputed. See [Storage-optimized endpoints limitations](<../ai_search/_index.md>).

   With **Triggered** sync mode, you use the Python SDK or the REST API to start the sync. See [Update a Delta Sync Index](#update-delta-sync).

   For storage-optimized endpoints, only **Triggered** sync mode is supported.

   #### Advanced settings

   ![Advanced settings](<../../_media/vector_search_advanced_settings_f8d103_45ca97.png>)

   The **Advanced settings** section is collapsed by default. Most users can accept the defaults. Expand it to fine-tune any of the following:

   **Embedding model**: Override the default embedding model. The default Databricks-hosted model works for most workspaces. Change it here if you need a different one or if you don't have access to the default.

   **Columns to index**: Select the columns to include in the index. If you leave this field blank, all columns from the source table are indexed. The primary key and embedding columns are always included. Only indexed columns can be returned in search results or used as filters.

   **Usage policy**: Apply a usage policy to tag the index's costs for tracking by team or project. See [AI Search usage policies](<../budget_policies.md>).

   **Use a separate embedding model for queries**: If you selected **Compute embeddings**, select this option to specify a separate embedding model serving endpoint for querying the index. This can be useful if you need a high-throughput endpoint for ingestion but a lower-latency endpoint for querying. The model specified in the **Embedding model** field is always used for ingestion and is also used for querying unless you specify a different model here.
5. When you have finished configuring the index, click **Create**.

### Create index using the Python SDK

The following example creates a Delta Sync Index with embeddings computed by Databricks. For details, see the [Python SDK reference](https://api-docs.databricks.com/python/ai-search/databricks.ai_search.html).

This example also uses the optional `model_endpoint_name_for_query` parameter, which routes queries to a different serving endpoint running the same embedding model. That lets you pair a high-throughput endpoint for ingestion with a low-latency endpoint for queries.

```python
client = AISearchClient()

index = client.create_delta_sync_index(
  endpoint_name="vector_search_demo_endpoint",
  source_table_name="vector_search_demo.vector_search.en_wiki",
  index_name="vector_search_demo.vector_search.en_wiki_index",
  pipeline_type="TRIGGERED",
  primary_key="id",
  embedding_source_column="text",
  embedding_model_endpoint_name="databricks-qwen3-embedding-0-6b", # Used for ingestion, and also for querying unless model_endpoint_name_for_query is specified.
  model_endpoint_name_for_query="qwen3-embedding-low-latency"      # Optional. A separate endpoint serving the same model, used only for querying.
)
```

The following example creates a Delta Sync Index with self-managed embeddings.

```python
client = AISearchClient()

index = client.create_delta_sync_index(
  endpoint_name="vector_search_demo_endpoint",
  source_table_name="vector_search_demo.vector_search.en_wiki",
  index_name="vector_search_demo.vector_search.en_wiki_index",
  pipeline_type="TRIGGERED",
  primary_key="id",
  embedding_dimension=1024,
  embedding_vector_column="text_vector"
)
```

By default, all columns from the source table are synced with the index. To select a subset of columns to sync, use `columns_to_sync`. The primary key and embedding columns are always included in the index.

To sync *only* the primary key and the embedding column, you must specify them in `columns_to_sync` as shown:

```python
index = client.create_delta_sync_index(
  ...
  columns_to_sync=["id", "text_vector"] # to sync only the primary key and the embedding column
)
```

To sync additional columns, specify them as shown. You do not need to include the primary key and the embedding column, as they are always synced.

```python
index = client.create_delta_sync_index(
  ...
  columns_to_sync=["revisionId", "text"] # to sync the `revisionId` and `text` columns in addition to the primary key and embedding column.
)
```

### Create a full-text search index (Beta)

Important

Full-text search index creation is available as part of the **Vector Search: Full-Text Search** beta on storage-optimized endpoints only. To use it, enable **Vector Search: Full-Text Search** in **Previews**. Contact your account team or see [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>) to enable previews.

A full-text search index enables keyword-based search on text columns without requiring vector embeddings. This is useful when you want to search for exact terms, identifiers, or keywords rather than semantic similarity.

Full-text search indexes have the following requirements:

- Must use a **storage-optimized** endpoint. Standard endpoints are not supported.
- Must use **Triggered** sync mode. Continuous sync is not supported.
- The parameters `embedding_source_column`, `embedding_vector_column`, and `embedding_dimension` are not supported.

The following example creates a full-text search index using the Python SDK.

```python
client = AISearchClient()

index = client.create_delta_sync_index(
  endpoint_name="storage_optimized_endpoint",
  source_table_name="catalog.schema.source_table",
  index_name="catalog.schema.full_text_index",
  pipeline_type="TRIGGERED",
  primary_key="id",
  columns_to_sync=["id", "text", "metadata_column"],
  index_subtype="FULL_TEXT"
)
```

After creating the index, trigger a sync to populate it:

```python
index.sync()
```

To query the full-text index, use `query_type="FULL_TEXT"`. See [Query an AI Search index](<../query_ai_search/_index.md>) for details.

```python
results = index.similarity_search(
  query_text="search terms",
  columns=["id", "text"],
  num_results=10,
  query_type="FULL_TEXT"
)
```

The following example creates a Direct Vector Access Index.

```python
client = AISearchClient()

index = client.create_direct_access_index(
  endpoint_name="storage_endpoint",
  index_name=f"{catalog_name}.{schema_name}.{index_name}",
  primary_key="id",
  embedding_dimension=1024,
  embedding_vector_column="text_vector",
  schema={
    "id": "int",
    "field2": "string",
    "field3": "float",
    "text_vector": "array<float>"}
)
```

### Create index using the REST API

See the REST API reference documentation: [POST /api/2.0/vector-search/indexes](https://docs.databricks.com/api/workspace/vectorsearchindexes/createindex).

### Save generated embedding table

If Databricks generates the embeddings, you can save the generated embeddings to a table in Unity Catalog. This table is created in the same schema as the vector index and is linked from the vector index page.

The name of the table is the name of the AI Search index, appended by `_writeback_table`. The name is not editable.

You can access and query the table like any other table in Unity Catalog. However, you should not drop or modify the table, as it is not intended to be manually updated. The table is deleted automatically if the index is deleted.
