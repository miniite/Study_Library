---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/vector_search_python_sdk_example"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/vector-search-python-sdk-example"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI Search Python SDK example usage

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-search/vector-search-python-sdk-example)

<!-- explainer:start -->
> **From Microsoft Learn** - Use the AI Search Python SDK to create an endpoint, build a Delta Sync index, run similarity searches, and convert results to LangChain documents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/vector-search-python-sdk-example](https://learn.microsoft.com/en-us/azure/databricks/ai-search/vector-search-python-sdk-example); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Open notebook version of this page](https://docs.databricks.com/notebooks/source/generative-ai/vector-search-python-sdk-example.html)

This notebook shows how to use the AI Search Python SDK, which provides `AISearchClient` as a primary API for working with AI Search.

Alternatively, you can call the REST API directly.

## Requirements

This notebook assumes that a Model Serving endpoint named `databricks-gte-large-en` exists. To create that endpoint, see the notebook [Call a GTE embeddings model using Model Serving](<vector_search_foundation_embedding_model_gte.md>).

```python
%pip install --upgrade --force-reinstall databricks-ai-search langchain
dbutils.library.restartPython()
```

```python
from databricks.ai_search.client import AISearchClient
vsc = AISearchClient()
```

```python
help(AISearchClient)
```

## Load toy dataset into source Delta table

The following creates the source Delta table.

```python
# Specify the catalog and schema to use. You must have USE_CATALOG privilege on the catalog and USE_SCHEMA and CREATE_TABLE privileges on the schema.
# Change the catalog and schema here if necessary.

catalog_name = "main"
schema_name = "default"
```

```python
source_table_name = "en_wiki"
source_table_fullname = f"{catalog_name}.{schema_name}.{source_table_name}"
```

```python
# Uncomment this line to start from scratch.

# spark.sql(f"DROP TABLE {source_table_fullname}")
```

```python
source_df = spark.read.parquet("/databricks-datasets/wikipedia-datasets/data-001/en_wikipedia/articles-only-parquet").limit(10)
display(source_df)
```

```python
source_df.write.format("delta").option("delta.enableChangeDataFeed", "true").saveAsTable(source_table_fullname)
```

```python
display(spark.sql(f"SELECT * FROM {source_table_fullname}"))
```

## Create endpoint

```python
ai_search_endpoint_name = "ai-search-demo-endpoint"
```

```python
vsc.create_endpoint(
    name=ai_search_endpoint_name,
    endpoint_type="STANDARD" # or "STORAGE_OPTIMIZED"
)
```

```python
endpoint = vsc.get_endpoint(
  name=ai_search_endpoint_name)
endpoint
```

## Create index

```python
# AI Search index
vs_index = "en_wiki_index"
vs_index_fullname = f"{catalog_name}.{schema_name}.{vs_index}"

embedding_model_endpoint = "databricks-qwen3-embedding-0-6b"
```

```python
index = vsc.create_delta_sync_index(
  endpoint_name=ai_search_endpoint_name,
  source_table_name=source_table_fullname,
  index_name=vs_index_fullname,
  pipeline_type='TRIGGERED',
  primary_key="id",
  embedding_source_column="text",
  embedding_model_endpoint_name=embedding_model_endpoint
)
index.describe()
```

## Get the index

Use `get_index()` to retrieve the AI Search index object using the index name. You can also use `describe()` on the index object to see a summary of the index's configuration information.

```python
index = vsc.get_index(endpoint_name=ai_search_endpoint_name, index_name=vs_index_fullname)

index.describe()
```

```python
# Wait for index to come online. Expect this command to take several minutes.
import time
while not index.describe().get('status').get('detailed_state').startswith('ONLINE'):
  print("Waiting for index to be ONLINE...")
  time.sleep(5)
print("Index is ONLINE")
index.describe()
```

## Similarity search

Query the AI Search Index to find similar documents.

```python
# Returns [col1, col2, ...]
# You can set this to any subset of the columns.
all_columns = spark.table(source_table_fullname).columns

results = index.similarity_search(
  query_text="Greek myths",
  columns=all_columns,
  num_results=2)

results
```

```python
# Search with a filter. Note that the syntax depends on the endpoint type.

# Standard endpoint syntax
results = index.similarity_search(
  query_text="Greek myths",
  columns=all_columns,
  filters={"id NOT": ("13770", "88231")},
  num_results=2)

# Storage-optimized endpoint syntax
# results = index.similarity_search(
#   query_text="Greek myths",
#   columns=all_columns,
#   filters='id NOT IN ("13770", "88231")',
#   num_results=2)

results
```

## Convert results to LangChain documents

The first column retrieved is loaded into `page_content`, and the rest into metadata.

```python
from langchain_core.documents import Document
from typing import List

def convert_vector_search_to_documents(results) -> List[Document]:
  column_names = []
  for column in results["manifest"]["columns"]:
      column_names.append(column)

  langchain_docs = []
  for item in results["result"]["data_array"]:
      metadata = {}
      score = item[-1]
      # print(score)
      i = 1
      for field in item[1:-1]:
          # print(field + "--")
          metadata[column_names[i]["name"]] = field
          i = i + 1
      doc = Document(page_content=item[0], metadata=metadata)  # , 9)
      langchain_docs.append(doc)
  return langchain_docs

langchain_docs = convert_vector_search_to_documents(results)

langchain_docs
```

## Delete the index

```python
vsc.delete_index(index_name=vs_index_fullname)
```

## Example notebook

#### AI Search Python SDK example usage

[Get notebook](https://docs.databricks.com/notebooks/source/generative-ai/vector-search-python-sdk-example.html)
