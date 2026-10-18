---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/score_custom_model_endpoints/03_Supported_scoring_formats"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/score-custom-model-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query serving endpoints for custom models - Supported scoring formats

[← Querying methods and examples](<02_Querying_methods_and_examples.md>) · [overview ↑](<_index.md>) · section 3/3 of [Query serving endpoints for custom models](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to format scoring requests for a served custom model and how to send those requests to the endpoint that serves your model.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/score-custom-model-endpoints](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/score-custom-model-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For custom models, Model Serving supports scoring requests in Pandas DataFrame (JSON) or Tensor input (JSON or Protobuf).

### Pandas DataFrame

Requests should be sent by constructing a JSON-serialized Pandas DataFrame with one of the supported keys and a JSON object corresponding to the input format.

- (Recommended)`dataframe_split` format is a JSON-serialized Pandas DataFrame in the `split` orientation.

  ```json
  {
    "dataframe_split": {
      "index": [0, 1],
      "columns": ["sepal length (cm)", "sepal width (cm)", "petal length (cm)", "petal width (cm)"],
      "data": [
        [5.1, 3.5, 1.4, 0.2],
        [4.9, 3.0, 1.4, 0.2]
      ]
    }
  }
  ```
- `dataframe_records` is JSON-serialized Pandas DataFrame in the `records` orientation.

  Note

  This format does not guarantee the preservation of column ordering, and the `split` format is preferred over the `records` format.

  ```json
  {
    "dataframe_records": [
      {
        "sepal length (cm)": 5.1,
        "sepal width (cm)": 3.5,
        "petal length (cm)": 1.4,
        "petal width (cm)": 0.2
      },
      {
        "sepal length (cm)": 4.9,
        "sepal width (cm)": 3,
        "petal length (cm)": 1.4,
        "petal width (cm)": 0.2
      },
      {
        "sepal length (cm)": 4.7,
        "sepal width (cm)": 3.2,
        "petal length (cm)": 1.3,
        "petal width (cm)": 0.2
      }
    ]
  }
  ```

The response from the endpoint contains the output from your model, serialized with JSON, wrapped in a `predictions` key.

```json
{
  "predictions": [0, 1, 1, 1, 0]
}
```

### Tensor input

When your model expects tensors, like a TensorFlow or Pytorch model, there are two supported format options for sending requests: `instances` and `inputs`.

If you have multiple named tensors per row, then you have to have one of each tensor for every row.

- `instances` is a tensors-based format that accepts tensors in row format. Use this format if all the input tensors have the same 0-th dimension. Conceptually, each tensor in the instances list could be joined with the other tensors of the same name in the rest of the list to construct the full input tensor for the model, which would only be possible if all of the tensors have the same 0-th dimension.

  ```json
  { "instances": [1, 2, 3] }
  ```

  The following example shows how to specify multiple named tensors.

  ```json
  {
    "instances": [
      {
        "t1": "a",
        "t2": [1, 2, 3, 4, 5],
        "t3": [
          [1, 2],
          [3, 4],
          [5, 6]
        ]
      },
      {
        "t1": "b",
        "t2": [6, 7, 8, 9, 10],
        "t3": [
          [7, 8],
          [9, 10],
          [11, 12]
        ]
      }
    ]
  }
  ```
- `inputs` send queries with tensors in columnar format. This request is different because there are actually a different number of tensor instances of `t2` (3) than `t1` and `t3`, so it is not possible to represent this input in the `instances` format.

  ```json
  {
    "inputs": {
      "t1": ["a", "b"],
      "t2": [
        [1, 2, 3, 4, 5],
        [6, 7, 8, 9, 10]
      ],
      "t3": [
        [
          [1, 2],
          [3, 4],
          [5, 6]
        ],
        [
          [7, 8],
          [9, 10],
          [11, 12]
        ]
      ]
    }
  }
  ```

The response from the endpoint is in the following format.

```json
{
  "predictions": [0, 1, 1, 1, 0]
}
```

### Protobuf tensor input

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types) and is only available on endpoints deployed after July 9, 2026.

Protobuf requests are not captured in inference tables.

For models with a tensor-based input signature, you can send the request body as a serialized [KServe v2](https://github.com/kserve/open-inference-protocol) `ModelInferRequest` instead of JSON, using `Content-Type: application/x-protobuf` or `application/vnd.kserve.protobuf`. This avoids parsing numeric tensors from JSON text, so it is faster, especially for large payloads. Endpoint URL and authentication are unchanged.

Supported tensor datatypes are `BOOL`, `UINT8`, `UINT16`, `UINT32`, `UINT64`, `INT8`, `INT16`, `INT32`, `INT64`, `FP16`, `FP32`, and `FP64`.

The following example shows how to build a protobuf request body.

```python
import numpy as np
from tritonclient.grpc.service_pb2 import ModelInferRequest, ModelInferResponse  # or any other module that provides KServe v2's ModelInferRequest and ModelInferResponse classes

# FP32 tensor of shape [2, 4]
tensor = np.array([[5.1, 3.5, 1.4, 0.2], [4.9, 3.0, 1.4, 0.2]], dtype=np.float32)

request = ModelInferRequest()
request.inputs.add(name="input", datatype="FP32", shape=tensor.shape)
request.raw_input_contents.append(tensor.tobytes())

body = request.SerializeToString()
```

The response is a serialized `ModelInferResponse` with tensor data in `raw_output_contents`.

```python
response = ModelInferResponse()
response.ParseFromString(response_bytes)

values = np.frombuffer(response.raw_output_contents[0], dtype=np.float32).reshape(response.outputs[0].shape)
```

## Notebook example

See the following notebook for an example of how to test your Model Serving endpoint with a Python model:

#### Test Model Serving endpoint notebook

[Get notebook](https://docs.databricks.com/notebooks/source/machine-learning/test-serverless-endpoint-example.html)

## Additional resources

- [Log requests and responses for serving endpoints (legacy)](<../../12_Unity_Gateway/inference_tables_serving_endpoints/_index.md>).
- [Use foundation models](<../../12_Unity_Gateway/score_foundation_models/_index.md>).
- [Debugging guide for Model Serving](<../model_serving_debug/_index.md>).
