---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/eval_datasets/01_Evaluation_dataset_schema"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-datasets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Evaluation dataset reference - Evaluation dataset schema

[← overview](<_index.md>) · [MLflow evaluation dataset UI →](<02_MLflow_evaluation_dataset_UI.md>) · section 1/3 of [Evaluation dataset reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Evaluation datasets in MLflow store test inputs and ground-truth expectations for GenAI evaluation, with a defined schema and built-in lineage tracking.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-datasets](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-datasets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Evaluation datasets must use the schema described in this section.

### Core fields

The following fields are used in both the evaluation dataset abstraction or if you pass data directly.

| Column | Data Type | Description | Required |
| --- | --- | --- | --- |
| `inputs` | `dict[Any, Any]` | Inputs for your app (e.g., user question, context), stored as a JSON-seralizable `dict`. | Yes |
| `expectations` | `dict[Str, Any]` | Ground truth labels, stored as a JSON-seralizable `dict`. | Optional |

#### `expectations` reserved keys

`expectations` has several reserved keys that are used by built-in LLM judges: `guidelines`, `expected_facts`, and `expected_response`.

| Field | Used by | Description |
| --- | --- | --- |
| `expected_facts` | `Correctness` judge | List of facts that should appear |
| `expected_response` | `Correctness` judge | Exact or similar expected output |
| `guidelines` | `Guidelines` judge | Natural language rules to follow |
| `expected_retrieved_context` | `document_recall` scorer | Documents that should be retrieved |

### Additional fields

The following fields are used by the evaluation dataset abstraction to track lineage and version history.

| Column | Data Type | Description | Required |
| --- | --- | --- | --- |
| `dataset_record_id` | string | The unique identifier for the record. | Automatically set if not provided. |
| `create_time` | timestamp | The time when the record was created. | Automatically set when inserting or updating. |
| `created_by` | string | The user who created the record. | Automatically set when inserting or updating. |
| `last_update_time` | timestamp | The time when the record was last updated. | Automatically set when inserting or updating. |
| `last_updated_by` | string | The user who last updated the record. | Automatically set when inserting or updating. |
| `source` | struct | The source of the dataset record. See [Source field](#source). | Optional |
| `tags` | dict[str, Any] | Key-value tags for the dataset record. | Optional |

#### Source field

The `source` field tracks where a dataset record came from. Each record can have **only one** source type.

**Human source**: Record created manually by a person

```python
{
    "source": {
        "human": {
            "user_name": "jane.doe@company.com"  # user who created the record
        }
    }
}
```

**Document source**: Record synthesized from a document

```python
{
    "source": {
        "document": {
            "doc_uri": "s3://bucket/docs/product-manual.pdf",  # URI or path to the source document
            "content": "The first 500 chars of the document..."  # Optional, excerpt or full content from the document
        }
    }
}
```

**Trace source**: Record created from a production trace

```python
{
    "source": {
        "trace": {
            "trace_id": "tr-abc123def456"  # unique identifier of the source trace
        }
    }
}
```
