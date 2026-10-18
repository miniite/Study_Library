---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/serve_declarative_features/03_Query_the_endpoint_with_RequestSou"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/serve-declarative-features"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serve Feature Views - Query the endpoint with RequestSource features

[← Deploy a model serving endpoint](<02_Deploy_a_model_serving_endpoint.md>) · [Serve features with a `FeatureSpec` →](<04_Serve_features_with_a_FeatureSpec.md>) · section 3/4 of [Serve Feature Views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Serve Feature Views online using model serving endpoints and Feature Serving endpoints backed by a FeatureSpec.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/serve-declarative-features](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/serve-declarative-features); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If the model was trained with `RequestSource` features, the request payload must also include all `RequestSource` columns. These columns were added to the MLflow model signature during `log_model`, so the endpoint's API schema reflects the required request fields.

```python
response = w.serving_endpoints.query(
    name="fraud-detection-endpoint",
    dataframe_records=[
        {
            "user_id": "user_123",
            "transaction_time": "2026-03-01T12:00:00",
            "transaction_amount": 275.30,  # RequestSource column
            "vendor_id": "v_42",           # RequestSource column (also used as entity key)
        },
    ],
)
```

Entity keys are used for looking up table-backed features from the online store. A `ColumnSelection` feature can pass a `RequestSource` value through to the model. A `CustomUDF` feature transforms its request inputs before the model uses the result.

You can also use `curl`:

```bash
curl -X POST "https://<workspace>.cloud.databricks.com/serving-endpoints/<endpoint>/invocations" \
  -H "Authorization: Bearer $DATABRICKS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "dataframe_records": [
      {
        "user_id": "user_123",
        "transaction_time": "2026-03-01T12:00:00",
        "transaction_amount": 275.30,
        "vendor_id": "v_42"
      }
    ]
  }'
```
