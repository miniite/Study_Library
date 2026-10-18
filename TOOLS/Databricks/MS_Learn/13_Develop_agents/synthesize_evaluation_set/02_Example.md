---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/synthesize_evaluation_set/02_Example"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-evaluation/synthesize-evaluation-set"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Synthesize evaluation sets - Example

[← Generate an evaluation set](<01_Generate_an_evaluation_set.md>) · [How `num_evals` is used →](<03_How_num_evals_is_used.md>) · section 2/4 of [Synthesize evaluation sets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn about how to synthesize evaluation sets from documents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-evaluation/synthesize-evaluation-set](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-evaluation/synthesize-evaluation-set); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example uses `generate_evals_df` to generate an evaluation set and then directly calls `mlflow.genai.evaluate()` to measure the performance of Meta Llama 3.1 on this eval set. The Llama 3.1 model has never seen your documents, so it is likely to hallucinate. Even so, this experiment is a good baseline for your custom agent.

```python
%pip install mlflow[databricks] databricks-agents
dbutils.library.restartPython()

import mlflow
from databricks.agents.evals import generate_evals_df
from mlflow.genai.scorers import Correctness
import pandas as pd

# `docs` can be a Pandas DataFrame or a Spark DataFrame with two columns: 'content' and 'doc_uri'.
docs = pd.DataFrame.from_records(
    [
      {
        'content': f"""
            Apache Spark is a unified analytics engine for large-scale data processing. It provides high-level APIs in Java,
            Scala, Python and R, and an optimized engine that supports general execution graphs. It also supports a rich set
            of higher-level tools including Spark SQL for SQL and structured data processing, pandas API on Spark for pandas
            workloads, MLlib for machine learning, GraphX for graph processing, and Structured Streaming for incremental
            computation and stream processing.
        """,
        'doc_uri': 'https://spark.apache.org/docs/3.5.2/'
      },
      {
        'content': f"""
            Spark's primary abstraction is a distributed collection of items called a Dataset. Datasets can be created from Hadoop InputFormats (such as HDFS files) or by transforming other Datasets. Due to Python's dynamic nature, we don't need the Dataset to be strongly-typed in Python. As a result, all Datasets in Python are Dataset[Row], and we call it DataFrame to be consistent with the data frame concept in Pandas and R.""",
        'doc_uri': 'https://spark.apache.org/docs/3.5.2/quick-start.html'
      }
    ]
)

agent_description = """
The Agent is a RAG chatbot that answers questions about using Spark on Databricks. The Agent has access to a corpus of Databricks documents, and its task is to answer the user's questions by retrieving the relevant docs from the corpus and synthesizing a helpful, accurate response. The corpus covers a lot of info, but the Agent is specifically designed to interact with Databricks users who have questions about Spark. So questions outside of this scope are considered irrelevant.
"""

question_guidelines = """
# User personas
- A developer who is new to the Databricks platform
- An experienced, highly technical Data Scientist or Data Engineer

# Example questions
- what API lets me parallelize operations over rows of a delta table?
- Which cluster settings will give me the best performance when using Spark?

# Additional Guidelines
- Questions should be succinct, and human-like
"""

num_evals = 10

evals = generate_evals_df(
    docs,
    # The total number of evals to generate. The method attempts to generate evals that have full coverage over the documents
    # provided. If this number is less than the number of documents, is less than the number of documents,
    # some documents will not have any evaluations generated. See "How num_evals is used" below for more details.
    num_evals=num_evals,
    # A set of guidelines that help guide the synthetic generation. These are free-form strings that will be used to prompt the generation.
    agent_description=agent_description,
    question_guidelines=question_guidelines
)

display(evals)

# Evaluate the model using the newly generated evaluation set. After the function call completes, click the UI link to see the results. You can use this as a baseline for your agent.
predict_fn = mlflow.genai.to_predict_fn("endpoints:/databricks-meta-llama-3-3-70b-instruct")

results = mlflow.genai.evaluate(
  predict_fn=predict_fn,
  scorers=[Correctness()],
  data=evals
)
```

Example output is shown below. The output columns depend on whether you are using MLflow 3 or MLflow 2.

### MLflow 3

In the following example output, the columns `request_id` and `expectations.expected_retrieved_context` are not shown.

| inputs.messages[0].content | expectations.expected\_facts |
| --- | --- |
| What is Spark SQL used for in Apache Spark? | - Spark SQL is used for SQL processing in Apache Spark. - Spark SQL is used for structured data processing in Apache Spark. |
| What are some high-level tools supported by Apache Spark, and what purposes do they serve? | - Spark SQL for SQL and structured data processing. - pandas API on Spark for handling pandas workloads. - MLlib for machine learning. - GraphX for graph processing. - Structured Streaming for incremental computation and stream processing. |
| What is the primary abstraction in Spark and how are Datasets represented in Python? | - The primary abstraction in Spark is a Dataset. - In Python, Spark's Datasets are referred to as DataFrame. - In Python, Datasets are represented as Dataset[Row]. |
| Why are all Datasets in Python called DataFrames in Spark? | - Datasets in Python are called DataFrames in Spark to maintain consistency with the data frame concept. - The data frame concept is standard in Pandas and R. |

### MLflow 2

In the following example output, the columns `request_id` and `expected_retrieved_context` are not shown.

| request | expected\_facts |
| --- | --- |
| What is Spark SQL used for in Apache Spark? | - Spark SQL is used for SQL processing in Apache Spark. - Spark SQL is used for structured data processing in Apache Spark. |
| What are some high-level tools supported by Apache Spark, and what purposes do they serve? | - Spark SQL for SQL and structured data processing. - pandas API on Spark for handling pandas workloads. - MLlib for machine learning. - GraphX for graph processing. - Structured Streaming for incremental computation and stream processing. |
| What is the primary abstraction in Spark and how are Datasets represented in Python? | - The primary abstraction in Spark is a Dataset. - In Python, Spark's Datasets are referred to as DataFrame. - In Python, Datasets are represented as Dataset[Row]. |
| Why are all Datasets in Python called DataFrames in Spark? | - Datasets in Python are called DataFrames in Spark to maintain consistency with the data frame concept. - The data frame concept is standard in Pandas and R. |
