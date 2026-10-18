---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/dl_best_practices/03_Best_practices_for_training_deep_l"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/dl-best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for deep learning on Azure Databricks - Best practices for training deep learning models

[← Best practices for loading data](<02_Best_practices_for_loading_data.md>) · [Best practices for inference →](<04_Best_practices_for_inference.md>) · section 3/4 of [Best practices for deep learning on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn best practices for each stage of deep learning model development in Databricks from resource management to model serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/dl-best-practices](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/dl-best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks recommends using [Databricks Runtime for Machine Learning](<../machine_learning.md>) and [MLflow tracking](<../tracking/_index.md>) and [autologging](<../databricks_autologging/_index.md>) for all model training.

### Start with a Single Node cluster

A [Single Node](<../../18_Compute/configure/_index.md>) (driver only) [GPU cluster](<../../18_Compute/gpu/_index.md>) is typically fastest and most cost-effective for deep learning model development. One node with 4 GPUs is likely to be faster for deep learning training that 4 worker nodes with 1 GPU each. This is because distributed training incurs network communication overhead.

A Single Node cluster is a good option during fast, iterative development and for training models on small- to medium-size data. If your dataset is large enough to make training slow on a single machine, consider moving to multi-GPU and even distributed compute.

### Use TensorBoard and cluster metrics to monitor the training process

TensorBoard is preinstalled in Databricks Runtime ML. You can use it within a notebook or in a separate tab. See [TensorBoard](<../tensorboard.md>) for details.

Cluster metrics are available in all Databricks runtimes. You can examine network, processor, and memory usage to inspect for bottlenecks. See [cluster metrics](<../../18_Compute/clusters_manage/_index.md>) for details.

### Optimize performance for deep learning

You can, and should, use deep learning performance optimization techniques on Databricks.

#### Early stopping

Early stopping monitors the value of a metric calculated on the validation set and stops training when the metric stops improving. This is a better approach than guessing at a good number of epochs to complete. Each deep learning library provides a native API for early stopping; for example, see the EarlyStopping callback APIs for [TensorFlow/Keras](https://www.tensorflow.org/api_docs/python/tf/keras/callbacks/EarlyStopping) and for [PyTorch Lightning](https://pytorch-lightning.readthedocs.io/latest/common/early_stopping.html). For an example notebook, see [TensorFlow Keras example notebook](<../tensorflow.md#tensorflow-keras-example-notebook>).

#### Batch size tuning

Batch size tuning helps optimize GPU utilization. If the batch size is too small, the calculations cannot fully use the GPU capabilities. You can use [cluster metrics](<../../18_Compute/clusters_manage/_index.md>) to view GPU metrics.

Adjust the batch size in conjunction with the learning rate. A good rule of thumb is, when you increase the batch size by n, increase the learning rate by sqrt(n). When tuning manually, try changing batch size by a factor of 2 or 0.5. Then continue tuning to optimize performance, either manually or by testing a variety of hyperparameters using an automated tool like [Optuna](#optuna).

#### Transfer learning

With transfer learning, you start with a previously trained model and modify it as needed for your application. Transfer learning can significantly reduce the time required to train and tune a new model. See [Featurization for transfer learning](<../transfer_learning_tensorflow.md>) for more information and an example.

### Move to distributed training

Databricks Runtime ML includes TorchDistributor, DeepSpeed and Ray to facilitate the move from single-node to distributed training.

### TorchDistributor

TorchDistributor is an open-source module in PySpark that facilitates distributed training with PyTorch on Spark clusters, that allows you to launch PyTorch training jobs as Spark jobs. See [Distributed training with TorchDistributor](<../spark_pytorch_distributor.md>).

#### Optuna

[Optuna](<../automl_hyperparam_tuning.md#optuna-overview>) provides adaptive hyperparameter tuning for machine learning.
