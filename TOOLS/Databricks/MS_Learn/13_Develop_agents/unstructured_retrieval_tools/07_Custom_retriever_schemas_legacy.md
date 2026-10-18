---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/unstructured_retrieval_tools/07_Custom_retriever_schemas_legacy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/unstructured-retrieval-tools"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect agents to unstructured data - Custom retriever schemas (legacy)

[← Query Databricks AI Search using UC functions (deprecated)](<06_Query_Databricks_AI_Search_using_U.md>) · [overview ↑](<_index.md>) · section 7/7 of [Connect agents to unstructured data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Use Custom Agents to create agent tools to query unstructured data sources, such as a document corpus, using AI Search indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/unstructured-retrieval-tools](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/unstructured-retrieval-tools); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

`mlflow.models.set_retriever_schema` is deprecated. For new retrievers, return `Document` objects using the [standard retriever schema](#retriever-tracing). The following configuration is for existing integrations that return custom fields.

To set the retriever schema manually:

1. Call [mlflow.models.set\_retriever\_schema](https://mlflow.org/docs/latest/python_api/mlflow.models.html#mlflow.models.set_retriever_schema) when you define your agent. Use `set_retriever_schema` to map the column names in the returned table to MLflow's expected fields such as `primary_key`, `text_column`, and `doc_uri`.

   ```python
   import mlflow

   # Define the retriever's schema by providing your column names
   mlflow.models.set_retriever_schema(
     name="vector_search",
     primary_key="chunk_id",
     text_column="text_column",
     doc_uri="doc_uri"
     # other_columns=["column1", "column2"],
   )
   ```
2. Specify additional columns in your retriever's schema by providing a list of column names with the `other_columns` field.
3. If you have multiple retrievers, you can define multiple schemas by using unique names for each retriever schema.

The retriever schema set during agent creation affects downstream applications and workflows, such as the review app and evaluation sets. Specifically, the `doc_uri` column serves as the primary identifier for documents returned by the retriever.

- The **review app** displays the `doc_uri` to help reviewers assess responses and trace document origins. See [Review App UI](<../human_feedback.md>).
- **Evaluation sets** use `doc_uri` to compare retriever results against predefined evaluation datasets to determine the retriever's recall and precision. See [Evaluation dataset reference](<../eval_datasets/_index.md>).
