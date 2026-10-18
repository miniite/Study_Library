---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/reranker_finetuning"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/reranker-finetuning"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Finetune an AI Search reranker

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-search/reranker-finetuning)

<!-- explainer:start -->
> **From Microsoft Learn** - Finetune a custom AI Search reranker on your own index data, then serve it so queries are reranked by a model tuned to your corpus.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/reranker-finetuning](https://learn.microsoft.com/en-us/azure/databricks/ai-search/reranker-finetuning); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use it, a workspace admin must turn on **Reranker Finetuning** from the **Previews** page. See [Manage Azure Databricks previews](<../25_Administration/manage_previews.md>).

Reranker finetuning trains a custom reranker on your own index data, then serves it so a model tuned to your corpus reranks your queries. Databricks handles training data generation, model training, registration to Unity Catalog, and deployment to a [Model Serving endpoint](<../15_Machine_learning/model_serving/_index.md>) for you.

This feature supports managed indexes only. Managed indexes are Delta Sync indexes where Databricks computes the embeddings.

## Requirements

- A Delta Sync AI Search index with Databricks-managed embeddings. Direct-access indexes and indexes with self-managed embeddings are not supported. See [Create AI Search endpoints and indexes](<create_ai_search/_index.md>).
- The feature must be enabled for your workspace. Workspace admins can control access to this feature from the **Previews** page. See [Manage Azure Databricks previews](<../25_Administration/manage_previews.md>).
- This feature is only available in the following regions:
  - `centralus`
  - `eastus`
  - `eastus2`
  - `northcentralus`
  - `westcentralus`
  - `westus`
  - `westus3`

## Permissions

The finetuning job runs as you and creates several Unity Catalog objects on your behalf, so you must hold all of the following Unity Catalog privileges before you start a job:

- `SELECT` on the index, to read its documents for training.
- `CREATE VOLUME` and `CREATE TABLE` on the index's catalog and schema, for the training data volume and intermediate tables.
- `CREATE MODEL` on the schema where the finetuned model is registered. This is the schema of your model name if you set one, otherwise the index's own schema.

If you are missing any of these privileges, Databricks rejects the request with a permission error instead of starting a job that later fails.

## How reranker finetuning works

Reranker finetuning runs the following pipeline on your data:

1. Generate training data. You start a finetuning job on an index. Databricks uses queries from a Delta table you provide or generates queries from the index documents. It then retrieves candidates and uses an LLM to judge relevance and build training data.
2. Train the reranker. Databricks trains a reranker on that data, starting from a base reranker model.
3. Register and deploy. The result is registered as a model in Unity Catalog and deployed to a Model Serving endpoint, both created automatically.
4. Query the index. You query the index with the finetuned reranker through the Python SDK or the REST API.

## Start a finetuning job

Reranker finetuning is available on the vector index details page in Catalog Explorer.

1. In Catalog Explorer, go to your vector index and open its **Overview** tab. Scroll to the **Reranker finetuning** section.

   ![Reranker finetuning section on the vector index Overview tab](<../_media/reranker_finetuning_section_c07e35_1b8609.png>)
2. Click **Run reranker finetuning**. If you have run finetuning before, this button reads **Run new finetuning** and is enabled after the previous run completes.
3. In the **Configure reranker finetuning** dialog, review and complete the following fields:

   ![Configure reranker finetuning dialog](<../_media/reranker_finetuning_configure_671024_14fb62.png>)

   - **Model name**: The Unity Catalog name for the finetuned model. This is pre-filled as `catalog.schema.reranker_<index>`. Edit it if you want a different name.
   - **Training query source**: Where the training queries come from:
     - **Generate from index documents**: Databricks synthesizes queries from your index data.
     - **From a Delta table**: Click **Select table** to select a Delta table of queries, then optionally select the **Query column**. The query column defaults to `query_text`.
   - **Advanced settings** (optional): Expand to set **Max queries**, the cap on how many queries to use for training. This defaults to 5000. If your query table has fewer queries than the cap, Databricks generates more to reach it.
4. Click **Start finetuning**. The dialog closes and a **Reranker finetuning started** confirmation appears.

## Track finetuning progress

After you start a job, the **Reranker finetuning** section shows a **Status**:

| Status | Description |
| --- | --- |
| **Starting…** | The job is queued. |
| **Running finetuning…** | Training is in progress. |
| **Completed** | The finetuned reranker is registered and deployed, ready to query. |
| **Failed** | Training did not complete. An error message is shown. |

![Reranker finetuning status showing Starting](<../_media/reranker_finetuning_status_starting_c139_5e4cb3.png>)

The status refreshes automatically. When the job completes, a **View model** link appears so you can open the deployed reranker model.

![Reranker finetuning status showing Completed with a View model link](<../_media/reranker_finetuning_status_completed_ca0_65c9f5.png>)

## Query with the finetuned reranker

After training succeeds, query your index with the finetuned reranker using the Python SDK or the REST API. For general query guidance, see [Query an AI Search index](<query_ai_search/_index.md>).

### Query with the Python SDK

Query your index with the `databricks-ai-search` Python SDK.

```python
from databricks.ai_search.client import AISearchClient
from databricks.ai_search.reranker import ExperimentalDatabricksFinetunedReranker

client = AISearchClient()
index = client.get_index(
    endpoint_name="my-endpoint",
    index_name="catalog.schema.my_index",
)

results = index.similarity_search(
    query_text="How do I create an AI Search index?",
    columns=["id", "text"],
    num_results=10,
    reranker=ExperimentalDatabricksFinetunedReranker(
        columns_to_rerank=["text"],  # must be exactly the embedding source column
    ),
)
```

- `columns_to_rerank`: Must be exactly the index's embedding source column, as a single-element list.
- The model serving endpoint is resolved automatically from your index. To target a specific endpoint, pass `endpoint_name="..."`.

To confirm the reranker ran, pass `debug_level=1` and inspect the result:

```python
results = index.similarity_search(..., debug_level=1)

dbg = results.get("debug_info", {})
if "warnings" in dbg:
    print("Reranker fell back:", dbg["warnings"])
else:
    print(f"Reranker ran, took {dbg['reranker_time']}ms")
```

### Query with the REST API

You can also query with the finetuned reranker over REST. Send a `POST` to the index's query endpoint with a `reranker` block. In the block, set `model` to the finetuned Model Serving endpoint name, `model_type` to `MODEL_TYPE_FINETUNED`, and `parameters.columns_to_rerank` to the embedding source column:

```bash
curl -X POST \
  https://<workspace-host>/api/2.0/vector-search/indexes/catalog.schema.my_index/query \
  -H "Authorization: Bearer $DATABRICKS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "query_text": "How do I create an AI Search index?",
    "columns": ["id", "text"],
    "num_results": 10,
    "debug_level": 1,
    "reranker": {
      "model": "<finetuned-endpoint-name>",
      "model_type": "MODEL_TYPE_FINETUNED",
      "parameters": {
        "columns_to_rerank": ["text"]
      }
    }
  }'
```

- `model`: The name of the Model Serving endpoint hosting the finetuned reranker, created by the finetuning job. Unlike the Python SDK, the REST API does not derive this for you.
- `parameters.columns_to_rerank`: Must be exactly the index's embedding source column, the same rule as the SDK.
- `debug_level: 1` surfaces `debug_info.reranker_time`, or `debug_info.warnings` on fallback, in the response.

## Limitations

- Reranker finetuning supports only Delta Sync indexes with Databricks-managed embeddings. You cannot finetune direct-access and self-managed-embedding indexes.
- The serving endpoint scales to zero, so the first query after a period of inactivity pays a cold-start delay. You can turn off scale to zero.
- Reranking is fixed to the embedding source column. When you query with a finetuned reranker, `columns_to_rerank` must be exactly the index's embedding source column, the column the reranker was trained on. Databricks rejects reranking any other column or set of columns.
