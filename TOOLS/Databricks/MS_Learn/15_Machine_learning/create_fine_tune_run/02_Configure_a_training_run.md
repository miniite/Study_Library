---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/create_fine_tune_run/02_Configure_a_training_run"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/large-language-models/foundation-model-training/create-fine-tune-run"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a training run using the Foundation Model Fine-tuning API (EoL) - Configure a training run

[← Requirements + Create a training run](<01_Requirements_Create_a_training_run.md>) · [overview ↑](<_index.md>) · section 2/2 of [Create a training run using the Foundation Model Fine-tuning API (EoL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - This article explains how to use the Foundation Model Fine-tuning (now part of Databricks Model Training) API to create, configure, and manage training runs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/large-language-models/foundation-model-training/create-fine-tune-run](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/foundation-model-training/create-fine-tune-run); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table summarizes the parameters for the `foundation_model.create()` function.

| Parameter | Required | Type | Description |
| --- | --- | --- | --- |
| `model` | x | str | The name of the model to use. See [Supported models](<../foundation_model_training.md#supported-model>). |
| `train_data_path` | x | str | The location of your training data. This can be a location in Unity Catalog (`<catalog>.<schema>.<table>` or `dbfs:/Volumes/<catalog>/<schema>/<volume>/<dataset>.jsonl`), or a HuggingFace dataset. For `INSTRUCTION_FINETUNE`, the data should be formatted with each row containing a `prompt` and `response` field. For `CONTINUED_PRETRAIN`, this is a folder of `.txt` files. See [Prepare data for Foundation Model Fine-tuning (EoL)](<../data_preparation.md>) for accepted data formats and [Recommended data size for model training](<../foundation_model_training.md#data-size>) for data size recommendations. |
| `register_to` | x | str | The Unity Catalog catalog and schema (`<catalog>.<schema>` or `<catalog>.<schema>.<custom-name>`) where the model is registered after training for easy deployment. If `custom-name` is not provided, this defaults to the run name. |
| `data_prep_cluster_id` |  | str | The cluster ID of the cluster to use for Spark data processing. This is required for instruction training tasks where the training data is in a Delta table. For information on how to find the cluster ID, see [Get cluster ID](#cluster-id). |
| `experiment_path` |  | str | The path to the MLflow experiment where the training run output (metrics and checkpoints) is saved. Defaults to the run name within the user's personal workspace (i.e. `/Users/<username>/<run_name>`). |
| `task_type` |  | str | The type of task to run. Can be `CHAT_COMPLETION` (default), `CONTINUED_PRETRAIN`, or `INSTRUCTION_FINETUNE`. |
| `eval_data_path` |  | str | The remote location of your evaluation data (if any). Must follow the same format as `train_data_path`. |
| `eval_prompts` |  | List[str] | A list of prompt strings to generate responses during evaluation. Default is `None` (do not generate prompts). Results are logged to the experiment every time the model is checkpointed. Generations occur at every model checkpoint with the following generation parameters: `max_new_tokens: 100`, `temperature: 1`, `top_k: 50`, `top_p: 0.95`, `do_sample: true`. |
| `custom_weights_path` |  | str | The remote location of a custom model checkpoint for training. Default is `None`, meaning the run starts from the original pretrained weights of the chosen model. If custom weights are provided, these weights are used instead of the original pretrained weights of the model. These weights must have been produced by the fine-tuning API, and match the architecture of the `model` specified. See [Build on custom model weights](#custom-model-weights). NOTE: If you trained a model before 3/26/2025, you will no longer be able to continuously train from those model checkpoints. Any previously completed training runs can still be served with provisioned throughput without issue. |
| `training_duration` |  | str | The total duration of your run. Default is one epoch or `1ep`. Can be specified in epochs (`10ep`) or tokens (`1000000tok`). |
| `learning_rate` |  | str | The learning rate for model training. All models are trained using the AdamW optimizer, with learning rate warmup. The default learning rate may vary per model. We suggest running a hyperparameter sweep trying different learning rates and training durations to get the highest quality models. |
| `context_length` |  | str | The maximum sequence length of a data sample. This is used to truncate any data that is too long and to package shorter sequences together for efficiency. The default is 8192 tokens or the maximum context length for the provided model, whichever is lower. You can use this parameter to configure the context length, but configuring beyond each model's maximum context length is not supported. See [Supported models](<../foundation_model_training.md#supported-model>) for the maximum supported context length of each model. |
| `validate_inputs` |  | Boolean | Whether to validate the access to input paths before submitting the training job. Default is `True`. |

### Build on custom model weights

NOTE: If you trained a model before 3/26/2025, you will no longer be able to continuously train from those model checkpoints. Any previously completed training runs can still be served with provisioned throughput without issue.

Foundation Model Fine-tuning supports adding custom weights using the optional parameter `custom_weights_path` to train and customize a model.

To get started, set `custom_weights_path` to the checkpoint path from a previous fine-tuning API training run. Checkpoint paths can be found in the **Artifacts** tab of a previous MLflow run. The checkpoint folder name corresponds to the batch and epoch of a particular snapshot, such as `ep29-ba30/`.

![Artifacts tab for a previous MLflow run](<../../_media/checkpoint_path_a9d996_86cd92.png>)

- To provide the latest checkpoint from a previous run, set `custom_weights_path` to the checkpoint produced by the fine-tuning API.
  For example, `custom_weights_path=dbfs:/databricks/mlflow-tracking/<experiment_id>/<run_id>/artifacts/<run_name>/checkpoints/latest-sharded-rank0.symlink`.
- To provide an earlier checkpoint, set `custom_weights_path` to a path to a folder containing `.distcp` files corresponding to the desired checkpoint, such as `custom_weights_path=dbfs:/databricks/mlflow-tracking/<experiment_id>/<run_id>/artifacts/<run_name>/checkpoints/ep#-ba#`.

Next, update the `model` parameter to match the base model of the checkpoint you passed to `custom_weights_path`.

In the following example `ift-meta-llama-3-1-70b-instruct-ohugkq` is a previous run that fine-tunes `meta-llama/Meta-Llama-3.1-70B`. To fine-tune the latest checkpoint from `ift-meta-llama-3-1-70b-instruct-ohugkq`, set the `model` and `custom_weights_path` variables as follows:

```python
from databricks.model_training import foundation_model as fm

run = fm.create(
model = 'meta-llama/Meta-Llama-3.1-70B',
custom_weights_path = 'dbfs:/databricks/mlflow-tracking/2948323364469837/d4cd1fcac71b4fb4ae42878cb81d8def/artifacts/ift-meta-llama-3-1-70b-instruct-ohugkq/checkpoints/latest-sharded-rank0.symlink'
... ## other parameters for your fine-tuning run

)
```

See [Configure a training run](#configure) for configuring other parameters in your fine-tuning run.

### Get cluster ID

To retrieve the cluster ID:

1. In the left nav bar of the Databricks workspace, click **Compute**.
2. In the table, click the name of your cluster.
3. Click ![More button](<../../_media/more_button_cd3ce2_d16663.png>) in the upper-right corner and select **View JSON** from the drop-down menu.
4. The Cluster JSON file appears. Copy the cluster ID, which is the first line in the file.

   ![cluster id](<../../_media/cluster_id_d45c3c_1f3f87.png>)

## Get status of a run

You can track the progress of a run using the Experiment page in the Databricks UI or using the API command `get_events()`. For details, see [View, manage, and analyze Foundation Model Fine-tuning runs (EoL)](<../view_manage_runs.md>).

Example output from `get_events()`:

![Use API to get run status](<../../_media/get_events_output_490a6d_501d87.png>)

Sample run details on the Experiment page:

![Get run status from the experiments UI](<../../_media/run_details_fe5f39_416cca.png>)

## Next steps

After your training run is complete, you can review metrics in MLflow and deploy your model for inference. See steps 5 through 7 of [Tutorial: Create and deploy a Foundation Model Fine-tuning run (EoL)](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/foundation-model-training/fine-tune-run-tutorial).

See the [Instruction fine-tuning: Named Entity Recognition](https://notebooks.databricks.com/demos/llm-fine-tuning/index.html) demo notebook for an instruction fine-tuning example that walks through data preparation, fine-tuning training run configuration and deployment.

## Notebook example

The following notebook shows an example of how to generate synthetic data using the Meta Llama 3.1 405B Instruct model and use that data to fine-tune a model:

#### Generate synthetic data using Llama 3.1 405B Instruct notebook

[Get notebook](https://docs.databricks.com/notebooks/source/machine-learning/large-language-models/generate-synthetic-data-distillation.html)

## Additional resources

- [Foundation Model Fine-tuning (EoL)](<../foundation_model_training.md>)
- [Tutorial: Create and deploy a Foundation Model Fine-tuning run (EoL)](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/foundation-model-training/fine-tune-run-tutorial)
- [Create a training run using the Foundation Model Fine-tuning UI (EoL)](<../ui_247efd.md>)
- [View, manage, and analyze Foundation Model Fine-tuning runs (EoL)](<../view_manage_runs.md>)
- [Prepare data for Foundation Model Fine-tuning (EoL)](<../data_preparation.md>)
