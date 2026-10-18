---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/build_eval_dataset/02_Create_a_dataset_using_the_UI"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/build-eval-dataset"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Building MLflow evaluation datasets - Create a dataset using the UI

[← Requirements + Data sources for evaluation datasets](<01_Requirements_Data_sources_for_eval.md>) · [Create a dataset using the SDK →](<03_Create_a_dataset_using_the_SDK.md>) · section 2/4 of [Building MLflow evaluation datasets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Build MLflow evaluation datasets for your agents using various methods, including from traces, from scratch, from existing data, or synthetic generation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/build-eval-dataset](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/build-eval-dataset); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Follow these steps to use the UI to create a dataset from existing traces. For reference information, see  [MLflow evaluation dataset UI](<../eval_datasets/_index.md>).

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
