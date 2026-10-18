---
id: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials/ml_get_started/04_Part_4_Deploy_model"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/ml-get-started"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started: Build your first machine learning model on Databricks - Part 4. Deploy model

[← Part 2. Hyperparameter tuning](<03_Part_2_Hyperparameter_tuning.md>) · [overview ↑](<_index.md>) · section 4/4 of [Get started: Build your first machine learning model on Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to build a simple machine learning classification model on Databricks using the scikit-learn library with Optuna.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/ml-get-started](https://learn.microsoft.com/en-us/azure/databricks/getting-started/ml-get-started); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you save your model to Unity Catalog, you can deploy it using the Serving UI. The following instructions give a brief description. For more information, see [Create custom model serving endpoints](<../../15_Machine_learning/create_manage_serving_endpoints/02_Create_an_endpoint.md#create-an-endpoint>).

1. Click **Serving** in the sidebar to display the Serving UI.

![Model serving UI](<../../_media/serving_pane_22b8a7_e1d196.png>)

1. Click **Create serving endpoint**.
2. In the **Name** field provide a name for your endpoint.
3. In the **Served entities** section

   1. Click into the **Entity** field to open the **Select served entity** form.
   2. Select **My models- Unity Catalog**. The form dynamically updates based on your selection.
   3. Select the `wine_quality_model` and model version you want to serve.
   4. Select **100** as the percentage of traffic you want to route to your served model.
   5. Select **CPU** as the compute type for this example.
   6. Under **Compute Scale-out**, select **Small** as the compute scale out size.
4. Click **Create**. The **Serving endpoints** page appears with **Serving endpoint state** shown as **Not Ready**.
5. When your endpoint is **Ready**, select **Use** to submit an inference request to the endpoint.

## Example notebook

#### Get started: Build your first machine learning model on Databricks

[Get notebook](https://docs.databricks.com/notebooks/source/getting-started/get-started-machine-learning.html)
