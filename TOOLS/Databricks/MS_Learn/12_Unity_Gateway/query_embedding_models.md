---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/query_embedding_models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-embedding-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query an embedding model

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-embedding-models)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to write query requests for foundation models for embedding tasks served by Unity Gateway.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-embedding-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-embedding-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this article, you learn how to write query requests for foundation models that are optimized for embeddings tasks and served by [Unity Gateway](<../28_AI_governance/ai_gateway.md>).

The examples in this article apply to querying foundation models that are made available using either:

- [Foundation Models APIs](<foundation_model_apis.md>) which are referred to as **Databricks-hosted foundation models**.
- [External models](<external_models/_index.md>) which are referred to as **foundation models hosted outside of Databricks**.

## Requirements

- See [Requirements](<score_foundation_models/_index.md>).
- [Install the appropriate package](<score_foundation_models/_index.md>) to your cluster based on the [querying client option](<score_foundation_models/_index.md>) you choose.

## Query examples

Note

The following examples are based on Unity Gateway and model services. If you use model serving endpoints instead of model services, replace the model service name with an endpoint name. See [Detailed list of models supported by Databricks Foundation Model APIs](<supported_models/_index.md>) for a list of available foundation models and their model service and endpoint names.

Tip

[Genie Code](<../11_Genie/genie_code.md>) can do this for you. Try this example prompt:

```
Show query examples that send embedding requests to the databricks-gte-large-en model using the DatabricksOpenAI helper, the plain OpenAI client, and a curl REST API call.
```

The following is an embeddings request for the `gte-large-en` model made available by Foundation Model APIs pay-per-token, using the different [client options](<score_foundation_models/_index.md>).

### OpenAI client

To use the OpenAI client, specify the model serving endpoint name as the `model` input.

```python
from databricks_openai import DatabricksOpenAI

client = DatabricksOpenAI()

response = client.embeddings.create(
  model="system.ai.gte-large-en",
  input="what is databricks"
)
```

To query foundation models outside your workspace, you must use the OpenAI client directly, as demonstrated below. The following example assumes you have a Databricks API token and `openai` installed on your compute. You also need your Databricks workspace instance to connect the OpenAI client to Databricks.

```python
import os
import openai
from openai import OpenAI

client = OpenAI(
    api_key="dapi-your-databricks-token",
    base_url="https://example.staging.cloud.databricks.com/ai-gateway/mlflow/v1"
)

response = client.embeddings.create(
  model="system.ai.gte-large-en",
  input="what is databricks"
)
```

### SQL

Important

The following example uses the built-in SQL function, [ai\_query](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_query). This function is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types) and the definition might change.

```sql
SELECT ai_query(
    "system.ai.gte-large-en",
    "Can you explain AI in ten words?"
  )
```

### REST API

Important

The following example uses REST API parameters for querying serving endpoints that serve foundation models or external models. These parameters are in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types) and the definition might change. See [POST /serving-endpoints/{name}/invocations](https://docs.databricks.com/api/workspace/servingendpoints/query).

```bash
curl \
-u token:$DATABRICKS_TOKEN \
-X POST \
-H "Content-Type: application/json" \
-d  '{
  "model": "system.ai.gte-large-en",
  "input": "Embed this sentence!"
}' \
https://<workspace_host>.databricks.com/ai-gateway/mlflow/v1/embeddings
```

### MLflow Deployments SDK

Important

The following example uses the `predict()` API from the [MLflow Deployments SDK](https://mlflow.org/docs/latest/python_api/mlflow.deployments.html#mlflow.deployments.DatabricksDeploymentClient.predict).

```python
import os
import mlflow.deployments

os.environ["DATABRICKS_HOST"] = "https://<workspace_host>.databricks.com"
os.environ["DATABRICKS_TOKEN"] = "dapi-your-databricks-token"

client = mlflow.deployments.get_deploy_client("databricks")

embeddings_response = client.predict(
    endpoint="system.ai.gte-large-en",
    inputs={
        "input": "Here is some text to embed"
    }
)
```

### Databricks Python SDK

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.serving import ChatMessage, ChatMessageRole

w = WorkspaceClient()
response = w.serving_endpoints.query(
    name="system.ai.gte-large-en",
    input="Embed this sentence!"
)
print(response.data[0].embedding)
```

### LangChain

To use a Databricks Foundation Model APIs model in LangChain as an embedding model, import the `DatabricksEmbeddings` class and specify the `endpoint` parameter as follows:

```bash
%pip install databricks-langchain
```

```python
from databricks_langchain import DatabricksEmbeddings

embeddings = DatabricksEmbeddings(endpoint="system.ai.gte-large-en")
embeddings.embed_query("Can you explain AI in ten words?")
```

The following is the expected request format for an embeddings model. For external models, you can include additional parameters that are valid for a given provider and endpoint configuration. See [Additional query parameters](<external_models/_index.md>).

```json
{
  "input": ["embedding text"]
}
```

The following is the expected response format:

```json
{
  "object": "list",
  "data": [
    {
      "object": "embedding",
      "index": 0,
      "embedding": []
    }
  ],
  "model": "text-embedding-ada-002-v2",
  "usage": {
    "prompt_tokens": 2,
    "total_tokens": 2
  }
}
```

## Supported models

See  [Foundation model types](<score_foundation_models/_index.md>) for supported embedding models.

## Check whether embeddings are normalized

Use the following to check if the embeddings generated by your model are normalized.

```python
import numpy as np

def is_normalized(vector: list[float], tol=1e-3) -> bool:
    magnitude = np.linalg.norm(vector)
    return abs(magnitude - 1) < tol
```

## Additional resources

- [Query a chat model](<query_chat_models/_index.md>).
- [Query reasoning models](<query_reason_models/_index.md>).
- [Query vision models](<query_vision_models/_index.md>).
