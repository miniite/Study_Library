---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/evaluate_app/04_Step_3_Create_evaluation_dataset"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-app"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Evaluate and improve an agent - Step 3: Create evaluation dataset

[← Step 2: Simulate production traffic](<03_Step_2_Simulate_production_traffic.md>) · [Step 4: Run evaluation with LLM judges →](<05_Step_4_Run_evaluation_with_LLM_jud.md>) · section 4/10 of [Tutorial: Evaluate and improve an agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/10)** - Evaluate and improve an agent in MLflow using evaluation datasets and LLM judges to assess quality, detect regressions, and compare app versions with `mlflow.genai.evaluate()`.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-app](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-app); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step you save the traces to an evaluation dataset. Storing the traces in an evaluation dataset allows you to link evaluation results to the dataset so you can track changes to the dataset over time and see all evaluation results generated using this dataset.

### UI

1. Click **Experiments** in the sidebar to display the Experiments page.
2. Click on the name of your experiment to open it.

   ![Open experiment](<../../_media/experiments_page_68f012_abf354.png>)
3. In the left sidebar, click **Traces**.
4. Use the checkboxes on the left side of the trace list to select the traces you want to add. To select all traces on the current page, click the checkbox next to **Trace ID** in the column header.

   
5. Click **Actions**. The button label shows the number of selected traces, for example **Actions (3)**.

   ![Actions menu](<../../_media/actions_menu_eval_dataset_6a638c_c8717a.png>)
6. Under **Use for evaluation**, select **Add to evaluation dataset**. The **Add traces to evaluation dataset** dialog opens.
7. If no evaluation datasets exist for this experiment, or if you want to add traces to a new dataset, follow these steps to create a new evaluation dataset:

   1. Click **Create new dataset**.
   2. Select the Unity Catalog schema to hold the new dataset.
   3. Enter a name for the dataset and click **Create Dataset**.
   4. Click **Export** and then click **Done**.

   ![Add traces dialog if no evaluation datasets exist](<../../_media/add_traces_dialog_none_existing_f7efcf_7787c1.png>)

   If evaluation datasets already exist for the experiment, click **Export** to the right of the dataset you want to add the traces to. You can export to more than one dataset. When you've finished exporting, click **Done**.

   ![Add traces dialog if with existing evaluation datasets](<../../_media/add_traces_eval_set_dialog_6c485b_756636.png>)

### SDK

Create an evaluation dataset programmatically by searching for traces and adding them to the dataset.

```python
import mlflow
import mlflow.genai.datasets
import time
from databricks.connect import DatabricksSession

# 0. If you are using a local development environment, connect to Serverless Spark which powers MLflow's evaluation dataset service
spark = DatabricksSession.builder.remote(serverless=True).getOrCreate()

# 1. Create an evaluation dataset

# Replace with a Unity Catalog schema where you have CREATE TABLE permission
uc_schema = "workspace.default"
# This table will be created in the above UC schema
evaluation_dataset_table_name = "email_generation_eval"

eval_dataset = mlflow.genai.datasets.create_dataset(
    uc_table_name=f"{uc_schema}.{evaluation_dataset_table_name}",
)
print(f"Created evaluation dataset: {uc_schema}.{evaluation_dataset_table_name}")

# 2. Search for the simulated production traces from step 2: get traces from the last 20 minutes with our trace name.
ten_minutes_ago = int((time.time() - 10 * 60) * 1000)

traces = mlflow.search_traces(
    filter_string=f"attributes.timestamp_ms > {ten_minutes_ago} AND "
                 f"attributes.status = 'OK' AND "
                 f"tags.`mlflow.traceName` = 'generate_sales_email'",
    order_by=["attributes.timestamp_ms DESC"]
)

print(f"Found {len(traces)} successful traces from beta test")

# 3. Add the traces to the evaluation dataset
eval_dataset = eval_dataset.merge_records(traces)
print(f"Added {len(traces)} records to evaluation dataset")

# Preview the dataset
df = eval_dataset.to_df()
print(f"\nDataset preview:")
print(f"Total records: {len(df)}")
print("\nSample record:")
sample = df.iloc[0]
print(f"Inputs: {sample['inputs']}")
```
