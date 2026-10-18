---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_views_api_reference/10_Data_sources_RequestSource"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature Views API reference - Data sources - `RequestSource`

[← Data sources - `StreamSource`](<09_Data_sources_StreamSource.md>) · [Data sources - `FeatureViewSource` →](<11_Data_sources_FeatureViewSource.md>) · section 10/19 of [Feature Views API reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/19)** - API reference for the Databricks Feature View APIs: Feature, create\_feature, materialize\_features, time windows, data sources, and triggers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

`RequestSource` defines a schema for data that is provided at inference time in the request payload rather than looked up from a pre-materialized table. During training, these columns are extracted from the labeled DataFrame passed to `create_training_set`. During model serving, the caller must include them in the HTTP request payload.

`RequestSource` can be used with [CustomUDF](#customudf) or [ColumnSelection](#column-selection) Feature View functions. It does not support aggregation functions or time windows.

#### Defining the schema

Define the schema as a list of `FieldDefinition` objects, each specifying a column name and a `ScalarDataType`:

```python
from databricks.feature_engineering.entities import (
    FieldDefinition, RequestSource, ScalarDataType,
)

request_source = RequestSource(
    schema=[
        FieldDefinition(name="transaction_amount", data_type=ScalarDataType.DOUBLE),
        FieldDefinition(name="vendor_id", data_type=ScalarDataType.STRING),
        FieldDefinition(name="transaction_id", data_type=ScalarDataType.STRING),
        FieldDefinition(name="transaction_time", data_type=ScalarDataType.DATE),
    ]
)
```

#### Supported data types

`RequestSource` supports the scalar types defined in `ScalarDataType`: `INTEGER`, `FLOAT`, `BOOLEAN`, `STRING`, `DOUBLE`, `LONG`, `TIMESTAMP`, `DATE`, `SHORT`. Complex types like arrays, maps, and structs are not supported.

#### How request data is hydrated

| Context | Behavior |
| --- | --- |
| **Training** (`create_training_set`) | Columns are extracted from the labeled DataFrame. Types are validated against the declared schema. Mismatches raise an error (no implicit casting). |
| **Serving** (model endpoint) | Columns are pulled from `dataframe_records` or `dataframe_split` in the HTTP request. JSON values are cast to the declared types (e.g., JSON number → `DOUBLE`). |

#### Model signature

When a model is logged using `log_model` with a training set that includes `RequestSource` features, the `RequestSource` columns are added to the MLflow model signature as required inputs. This means the serving endpoint's API schema reflects which fields callers must provide at inference time.
