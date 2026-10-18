---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/score_foundation_models/03_Install_packages"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/score-foundation-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use foundation models - Install packages

[← Requirements](<02_Requirements.md>) · [Foundation model types →](<04_Foundation_model_types.md>) · section 3/6 of [Use foundation models](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn which options are available to write query requests for supported foundation model types and how to send those requests to a model serving endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/score-foundation-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/score-foundation-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you have selected a querying method, you must first install the appropriate package to your cluster.

### OpenAI client

To use the OpenAI client, the `databricks-openai` package needs to be installed on your cluster. This package provides an OpenAI client with authorization automatically configured to query AI models. Run the following in your notebook or your local terminal:

```
pip install -U databricks-openai
```

The following is only required when installing the package on a Databricks Notebook

```python
dbutils.library.restartPython()
```

### REST API

Access to the Serving REST API is available in Databricks Runtime for Machine Learning.

### MLflow Deployments SDK

```
!pip install mlflow
```

The following is only required when installing the package on a Databricks Notebook

```python
dbutils.library.restartPython()
```

### Databricks Python SDK

The Databricks SDK for Python is already installed on all Azure Databricks clusters that use Databricks Runtime 13.3 LTS or above. For Azure Databricks clusters that use Databricks Runtime 12.2 LTS and below, you must install the Databricks SDK for Python first. See [Databricks SDK for Python](<../../23_Developers/sdk_python/_index.md>).
