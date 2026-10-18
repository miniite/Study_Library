---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_cnn_mnist/01_Connect_to_serverless_GPU_compute"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-cnn-mnist"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Image classification using convolutional neural networks - Connect to serverless GPU compute + Configure checkpoint storage location

[← overview](<_index.md>) · [Define the convolutional neural network →](<02_Define_the_convolutional_neural_ne.md>) · section 1/4 of [Image classification using convolutional neural networks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Train a Convolutional Neural Network (CNN) for image classification using PyTorch and the MNIST dataset on Databricks AI Runtime (serverless GPU).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-cnn-mnist](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-cnn-mnist); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Connect to serverless GPU compute

This notebook requires a GPU to train the neural network efficiently. Follow these steps to connect to serverless GPU compute:

1. Click the **Connect** dropdown at the top of the notebook.
2. Select **Serverless GPU**.
3. Open the **Environment** side panel on the right side of the notebook.
4. Set **Accelerator** to **1xA10** for this demo.
5. Select **AI v6** from the **Environment** dropdown.
6. Select **Apply** and click **Confirm** to apply this environment to your notebook.

For more information, see [Serverless GPU compute](<../../18_Compute/serverless.md>).

The following cell creates [widget parameters](<../../20_Notebooks/widgets/_index.md>) to specify where model checkpoints will be saved in Unity Catalog. These parameters define:

- `uc_catalog`: The Unity Catalog catalog name
- `uc_schema`: The schema (database) within the catalog
- `uc_volume`: The volume for storing checkpoint files
- `uc_model_name`: The subdirectory within the volume for this specific model

These values are used throughout the notebook to construct the checkpoint path: `/Volumes/{uc_catalog}/{uc_schema}/{uc_volume}/{uc_model_name}`

The following cell uses placeholder values as defaults. Update the values using the widgets at the top of the notebook. Or, update the default values directly in the next cell.

```python
dbutils.widgets.text("uc_catalog", "main")
dbutils.widgets.text("uc_schema", "default")
dbutils.widgets.text("uc_volume", "checkpoints")
dbutils.widgets.text("uc_model_name", "cnn_mnist")
```
