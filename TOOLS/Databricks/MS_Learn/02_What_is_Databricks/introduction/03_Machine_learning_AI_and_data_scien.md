---
id: "TOOLS/Databricks/MS_Learn/02_What_is_Databricks/introduction/03_Machine_learning_AI_and_data_scien"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/02_What_is_Databricks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/introduction/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Azure Databricks? - Machine learning, AI, and data science

[← ETL and data engineering](<02_ETL_and_data_engineering.md>) · [Data warehousing, analytics, and BI →](<04_Data_warehousing_analytics_and_BI.md>) · section 3/6 of [What is Azure Databricks?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn what the Azure Databricks Data + AI Platform is.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/introduction/](https://learn.microsoft.com/en-us/azure/databricks/introduction/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks machine learning expands the core functionality of the platform with a suite of tools tailored to the needs of data scientists and ML engineers, including [MLflow](<../../15_Machine_learning/mlflow/_index.md>) and [Databricks Runtime for Machine Learning](<../../15_Machine_learning/machine_learning.md>).

### Large language models and AI

Databricks Runtime for Machine Learning includes libraries like [Hugging Face Transformers](<../../15_Machine_learning/huggingface.md>) that allow you to integrate existing pre-trained models or other open source libraries into your workflow. The Databricks MLflow integration makes it easy to use the MLflow tracking service with transformer pipelines, models, and processing components. Integrate [OpenAI](https://platform.openai.com/docs/introduction) models or solutions from partners like [John Snow Labs](<../../15_Machine_learning/natural_language_processing.md#john-snow-labs>) in your Databricks workflows.

With Azure Databricks, customize a LLM on your data for your specific task. With the support of open source tooling, such as Hugging Face and DeepSpeed, you can efficiently take a foundation LLM and start training with your own data for more accuracy for your domain and workload.

In addition, Azure Databricks provides AI functions that SQL data analysts can use to access LLMs, including from OpenAI, directly within their data pipelines and workflows. See [Transform unstructured data using AI Functions](<../../13_Develop_agents/ai_functions/_index.md>).
