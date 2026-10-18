---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/databricks_runtime_ml"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/databricks-runtime-ml"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Runtime for Machine Learning

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/databricks-runtime-ml)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about Databricks Runtime for Machine Learning and how to create a classic compute resource using it.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/databricks-runtime-ml](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/databricks-runtime-ml); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes the Databricks Runtime for Machine Learning and provides guidance for how to create a classic compute resource that uses it.

Important

**Recommendation for GPU workloads:** If you are using GPU compute for custom deep learning workloads such as model fine-tuning or training, Databricks recommends using [AI Runtime](<ai_runtime.md>) instead of Databricks Runtime ML. AI Runtime is a serverless GPU compute offering optimized for deep learning with simplified setup, faster provisioning, and better performance. If you are currently using Databricks Runtime ML for GPU workloads, see [Migrate classic GPU workloads to serverless](<migrate_classic_workloads.md>) for migration guidance.

## What is Databricks Runtime for Machine Learning?

Databricks Runtime for Machine Learning (Databricks Runtime ML) automates the creation of a compute resource with pre-built machine learning and deep learning infrastructure including the most common ML and DL libraries.

## Libraries included in Databricks Runtime ML

Databricks Runtime ML includes a variety of popular ML libraries. The libraries are updated with each release to include new features and fixes.

Databricks has designated a subset of the supported libraries as top-tier libraries. For these libraries, Databricks provides a faster update cadence, updating to the latest package releases with each runtime release (barring dependency conflicts). Databricks also provides advanced support, testing, and embedded optimizations for top-tier libraries. Top-tier libraries are added or removed only with major releases.

- For a full list of top-tier and other provided libraries, see the [release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/) for Databricks Runtime ML.
- For information about how often libraries are updated and when libraries are deprecated, see [Databricks Runtime ML maintenance policy](<databricks_runtime_ml_maintenance.md>).

You can install additional libraries to create a custom environment for your notebook or compute resource.

- To make a library available for all notebooks running on a compute resource, [create a compute-scoped library](<../18_Compute/cluster_libraries.md#install-libraries>). You can also use an [init script](<../18_Compute/cluster_scoped.md>) to install libraries during compute creation.
- To install a library that is available only to a specific notebook session, use [Notebook-scoped Python libraries](<../18_Compute/notebooks_python_libraries/_index.md>).

## Create a compute resource with Databricks Runtime for ML

To create a compute resource that uses Databricks Runtime for ML, select the **Machine learning** checkbox in the create compute UI. This automatically sets the access mode to **Dedicated** with your account as the dedicated user. You can manually assign the compute resource to a different user or group in the **Advanced** section of the create compute UI.

For GPU-based compute, select a GPU-enabled instance type in the **Worker type** drop-down menu. For the complete list of supported GPU types, see [Supported instance types](<../18_Compute/gpu/_index.md>).

### Photon and Databricks Runtime ML

When you create a compute resource that runs Databricks Runtime 15.2 ML or above, you can choose to enable [Photon](<../18_Compute/photon.md>). Photon improves performance for applications using Spark SQL, Spark DataFrames, feature engineering, GraphFrames, and xgboost4j. It is not expected to improve performance on applications using Spark RDDs, Pandas UDFs, and non-JVM languages such as Python. Thus, Python packages such as XGBoost, PyTorch, and TensorFlow will not see an improvement with Photon.

Spark RDD APIs and [Spark MLlib](<mllib.md>) have limited compatibility with Photon. When processing large datasets using Spark RDD or Spark MLlib, you may experience Spark memory issues. See [Spark memory issues](<../18_Compute/spark_memory_issues.md>).

## Compute access mode for Databricks Runtime ML

To access data in Unity Catalog on a compute resource running Databricks Runtime ML, you must set the access mode to [Dedicated](<../18_Compute/dedicated_overview.md>). The access mode is automatically set in the create compute UI when you select the **Machine learning** checkbox.

When a compute resource has **Dedicated** access mode, the resource can be assigned to a single user or a group. When assigned to a group, the user's permissions automatically down-scope to the group's permissions, allowing the user to securely share the resource with other members of the group.

When using dedicated access mode, the following features are only available on Databricks Runtime 15.4 LTS ML and above:

- [Fine-grained access control](<../18_Compute/single_user_fgac/_index.md>).
- [Querying tables that were created using Lakeflow pipelines](<../18_Compute/single_user_fgac/_index.md>), including [streaming tables](<../07_Data_Engineering/streaming_tables.md>) and [materialized views](<../07_Data_Engineering/materialized_views.md>).

## Train models

The following resources show you how to train machine learning and AI models.

Databricks Model Training streamlines and unifies the process of training and deploying traditional ML models through AutoML and Foundation Model Fine-tuning workloads.

### AutoML

[AutoML](<automl.md>) simplifies the process of applying machine learning to your datasets by automatically finding the best algorithm and hyperparameter configuration. AutoML offers a no-code UI as well as a Python API.

### Foundation Model Fine-tuning

[Foundation Model Fine-tuning](<foundation_model_training.md>) (now part of Databricks Model Training) on Azure Databricks lets you customize large language models (LLMs) using your own data. This process involves fine-tuning the training of a pre-existing foundation model, significantly reducing the data, time, and compute resources required compared to training a model from scratch. Key features include:

- **Instruction fine-tuning:** Adapt your model to new tasks by training on structured prompt-response data.
- **Continued pre-training:** Enhance your model with additional text data to add new knowledge or focus on a specific domain.
- **Chat completion:** Train your model on chat logs to improve conversational abilities.

### Open source library examples

See [machine learning training examples](<training_examples.md>) from a wide variety of open source machine learning libraries, including hyperparameter tuning examples using Optuna and Hyperopt.

### Deep learning

See examples and best practices for [distributed deep learning training](<deep_learning.md>) to develop and fine-tune deep learning models on Azure Databricks.

### Recommenders

Learn how to train [deep-learning-based recommendation models](<train_recommender_models.md>) on Azure Databricks. Compared to traditional recommendation models, deep learning models can achieve higher quality results and scale to larger amounts of data.
