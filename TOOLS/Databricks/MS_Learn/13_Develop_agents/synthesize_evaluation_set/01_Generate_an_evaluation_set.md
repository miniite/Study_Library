---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/synthesize_evaluation_set/01_Generate_an_evaluation_set"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-evaluation/synthesize-evaluation-set"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Synthesize evaluation sets - Generate an evaluation set

[← overview](<_index.md>) · [Example →](<02_Example.md>) · section 1/4 of [Synthesize evaluation sets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn about how to synthesize evaluation sets from documents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-evaluation/synthesize-evaluation-set](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-evaluation/synthesize-evaluation-set); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To synthesize evaluations for an agent that uses document retrieval, use the `generate_evals_df` method that is part of the `databricks-agents` Python package. For details about the API, see the [Python SDK reference](https://api-docs.databricks.com/python/databricks-agents/latest/databricks_agent_eval.html#databricks.agents.evals.generate_evals_df).

This method requires you to provide your documents as a Pandas DataFrame or a Spark DataFrame.

The input dataframe must have the following columns:

- `content`: The parsed document content as a string.
- `doc_uri`: The document URI.

You can use three additional parameters to help control the generation:

- `num_evals`: The total number of evaluations to generate across all of the documents. The function tries to distribute generated evals over all of your documents, taking into consideration their size. If `num_evals` is less than the number of documents, not all documents will be covered in the evaluation set.

  For details about how `num_evals` is used to distribute evaluations across the documents, see [How `num_evals` is used](#num-evals).
- `agent_description`: A task description of the agent
- `question_guidelines`: A set of guidelines that help guide the synthetic question generation. This is a free-form string that will be used to prompt the generation. See the example below.

The output of `generate_evals_df` is a DataFrame. The columns in the DataFrame depend on whether you are using MLflow 3 or MLflow 2.

### MLflow 3

- `request_id`: A unique request id.
- `inputs`: The synthesized inputs, in [Chat Completion API](https://platform.openai.com/docs/api-reference/chat)
- `expectations`: A dictionary with two fields:
  - `expected_facts`: A list of expected facts in the response. This column has dtype list[string].
  - `expected_retrieved_context`: The context this evaluation has been synthesized from, including the document content and the doc\_uri.

### MLflow 2

- `request_id`: A unique request id.
- `request`: The synthesized request.
- `expected_facts`: A list of expected facts in the response. This column has dtype list[string].
- `expected_retrieved_context`: The context this evaluation has been synthesized from, including the document content and the doc\_uri.
