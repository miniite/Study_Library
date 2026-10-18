---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/build_eval_dataset/04_Update_existing_datasets"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/build-eval-dataset"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Building MLflow evaluation datasets - Update existing datasets

[← Create a dataset using the SDK](<03_Create_a_dataset_using_the_SDK.md>) · [overview ↑](<_index.md>) · section 4/4 of [Building MLflow evaluation datasets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Build MLflow evaluation datasets for your agents using various methods, including from traces, from scratch, from existing data, or synthetic generation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/build-eval-dataset](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/build-eval-dataset); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use the UI or the SDK to update an evaluation dataset.

### Databricks UI

Use the UI to add records to an existing evaluation dataset.

1. Open the dataset page in the Databricks workspace:

   1. In the Databricks workspace, navigate to your experiment.
   2. In the sidebar at left, click **Datasets**.
   3. Click on the name of the dataset in the list.

   ![Datasets tab in sidebar](<../../_media/datasets_tab_4d1a5c_39801b.png>)
2. Click **Add record**. A new row appears with generic content.
3. Edit the new row directly to enter the input and expectations for the new record. Optionally, set any tags for the new record.
4. Click **Save changes**.

### MLflow SDK

Use the MLflow SDK to update and existing evaluation dataset:

```python
import mlflow.genai.datasets
import pandas as pd

# Load existing dataset
dataset = mlflow.genai.datasets.get_dataset(name="catalog.schema.eval_dataset")

# Add new test cases
new_cases = [
    {
        "inputs": {"question": "What are MLflow models?"},
        "expectations": {
            "expected_facts": ["model packaging", "deployment", "registry"],
            "min_response_length": 100
        }
    }
]

# Merge new cases
dataset = dataset.merge_records(new_cases)
```

## Limitations

- Evaluation datasets cannot be stored in catalogs encrypted with [customer-managed keys (CMK)](<../../26_Security_compliance/cmek_unity_catalog.md>). Workspaces with CMK are supported as long as the dataset is stored in a non-CMK catalog.
- Maximum of 2000 rows per evaluation dataset.
- Maximum of 20 expectations per dataset record.

If you need any of these limitations relaxed for your use case, contact your Databricks representative.

## Additional resources

- [Evaluate your app](<../evaluate_app/_index.md>) - Use your newly created dataset for evaluation
- [Create custom judges](<../create_custom_judge/_index.md>) - Build custom LLM judges to evaluate your application outputs
- [Align judges with feedback](<../align_judges/_index.md>) - Continuously improve your evaluations by aligning judges with expert feedback
- [Query traces via SDK](<../query_via_sdk/_index.md>) - Advanced programmatic trace analysis for dataset selection

**Next step:** [Create and manage labeling schemas](<../labeling_schemas/_index.md>)
