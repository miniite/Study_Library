---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/embedding_with_oss_models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/embedding-with-oss-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Register and serve an OSS embedding model

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-search/embedding-with-oss-models)

<!-- explainer:start -->
> **From Microsoft Learn** - Register an open source embedding model (e5-small-v2) from Hugging Face, deploy it to a Databricks Model Serving endpoint, and use it with AI Search.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/embedding-with-oss-models](https://learn.microsoft.com/en-us/azure/databricks/ai-search/embedding-with-oss-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Open notebook version of this page](https://docs.databricks.com/notebooks/source/generative-ai/embedding-with-oss-models.html)

This notebook sets up the open source text embedding model `e5-small-v2` in a Model Serving endpoint usable for AI Search.

- Download the model from the Hugging Face Hub.
- Register it to the MLflow Model Registry.
- Start a Model Serving endpoint to serve the model.

The model `e5-small-v2` is available at <https://huggingface.co/intfloat/e5-small-v2>.

- MIT license
- Variants:
  - <https://huggingface.co/intfloat/e5-large-v2>
  - <https://huggingface.co/intfloat/e5-base-v2>
  - <https://huggingface.co/intfloat/e5-small-v2>

For a list of library versions included in Databricks Runtime, see the [release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/) for your Databricks Runtime version.

## Install Databricks Python SDK

This notebook uses its Python client to work with serving endpoints.

```python
%pip install -U databricks-sdk python-snappy
%pip install sentence-transformers
dbutils.library.restartPython()
```

## Download model

```python
# Download model using the sentence_transformers library.
from sentence_transformers import SentenceTransformer

source_model_name = 'intfloat/e5-small-v2'  # model name on Hugging Face Hub
model = SentenceTransformer(source_model_name)
```

```python
# Test the model, just to show it works.
sentences = ["This is an example sentence", "Each sentence is converted"]
embeddings = model.encode(sentences)
print(embeddings)
```

## Register model to MLflow

```python
import mlflow
mlflow.set_registry_uri("databricks-uc")
```

```python
# Specify the catalog and schema to use. You must have USE_CATALOG privilege on the catalog and USE_SCHEMA and CREATE_TABLE privileges on the schema.
# Change the catalog and schema here if necessary.
catalog = "main"
schema = "default"
model_name = "e5-small-v2"
```

```python
# MLflow model name. The Model Registry uses this name for the model.
registered_model_name = f"{catalog}.{schema}.{model_name}"
```

```python
# Compute input and output schema.
signature = mlflow.models.signature.infer_signature(sentences, embeddings)
print(signature)
```

```python
model_info = mlflow.sentence_transformers.log_model(
  model,
  artifact_path="model",
  signature=signature,
  input_example=sentences,
  registered_model_name=registered_model_name)
```

```python
inference_test = ["I enjoy pies of both apple and cherry.", "I prefer cookies."]

# Load the custom model by providing the URI for where the model was logged.
loaded_model_pyfunc = mlflow.pyfunc.load_model(model_info.model_uri)

# Perform a quick test to ensure that the loaded model generates the correct output.
embeddings_test = loaded_model_pyfunc.predict(inference_test)
embeddings_test
```

```python
# Extract the version of the model you just registered.
mlflow_client = mlflow.MlflowClient()

def get_latest_model_version(model_name):
  client = mlflow_client
  model_version_infos = client.search_model_versions("name = '%s'" % model_name)
  return max([int(model_version_info.version) for model_version_info in model_version_infos])

model_version = get_latest_model_version(registered_model_name)
model_version
```

### Create model serving endpoint

For more details, see [Create foundation model serving endpoints](https://docs.databricks.com/en/machine-learning/model-serving/create-foundation-model-endpoints).

**Note**: This example creates a *small* CPU endpoint that scales down to 0. This is for quick, small tests. For more realistic use cases, consider using GPU endpoints for faster embedding computation and not scaling down to 0 if you expect frequent queries, as Model Serving endpoints have some cold start overhead.

```python
endpoint_name = "e5-small-v2"  # Name of endpoint to create
```

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.serving import EndpointCoreConfigInput

w = WorkspaceClient()
```

```python
endpoint_config_dict = {
    "served_entities": [
        {
            "name": f'{registered_model_name.replace(".", "_")}_{1}',
            "entity_name": registered_model_name,
            "entity_version": model_version,
            "workload_type": "CPU",
            "workload_size": "Small",
            "scale_to_zero_enabled": True,
        }
    ]
}

endpoint_config = EndpointCoreConfigInput.from_dict(endpoint_config_dict)

# The endpoint may take several minutes to get ready.
w.serving_endpoints.create_and_wait(name=endpoint_name, config=endpoint_config)
```

### Query endpoint

The above `create_and_wait` command waits until the endpoint is ready. You can also check the status of the serving endpoint in the Databricks UI.

For more information, see [Query foundation models](<../12_Unity_Gateway/score_foundation_models/_index.md>).

```python
# Only run this command after the Model Serving endpoint is in the Ready state.
import time

start = time.time()

# If the endpoint is not yet ready, you might get a timeout error. If so, wait and then rerun the command.
endpoint_response = w.serving_endpoints.query(name=endpoint_name, dataframe_records=['Hello world', 'Good morning'])

end = time.time()

print(endpoint_response)
print(f'Time taken for querying endpoint in seconds: {end-start}')
```

## Example notebook

#### Register and serve an OSS embedding model

[Get notebook](https://docs.databricks.com/notebooks/source/generative-ai/embedding-with-oss-models.html)
