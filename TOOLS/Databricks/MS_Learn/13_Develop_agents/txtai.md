---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/txtai"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/txtai"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tracing txtai

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/txtai)

<!-- explainer:start -->
> **From Microsoft Learn** - Tracing txtai
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/txtai](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/txtai); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

![txtai Tracing via autolog](<../_media/txtai_rag_tracing_0d688c_6883d6.png>)

[txtai](https://github.com/neuml/txtai?tab=readme-ov-file) is an all-in-one embeddings database for semantic search, LLM orchestration and language model workflows.

[MLflow Tracing](<overview.md>) provides automatic tracing capability for txtai. Auto tracing for txtai can be enabled by calling the [`mlflow.autolog`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html?highlight=autolog#mlflow.autolog) function, MLflow will capture traces for LLM invocation, embeddings, AI Search, and log them to the active MLflow Experiment.

## Prerequisites

To use MLflow Tracing with txtai, you need to install MLflow, the `txtai` library, and the `mlflow-txtai` extension.

### Development

For development environments, install the full MLflow package with Databricks extras, `txtai`, and `mlflow-txtai`:

```bash
pip install --upgrade "mlflow[databricks]>=3.14.0" txtai mlflow-txtai
```

The full `mlflow[databricks]` package includes all features for local development and experimentation on Databricks.

### Production

For production deployments, install `mlflow-tracing`, `txtai`, and `mlflow-txtai`:

```bash
pip install --upgrade mlflow-tracing txtai mlflow-txtai
```

The `mlflow-tracing` package is optimized for production use.

Note

MLflow 3 is highly recommended for the best tracing experience with txtai.

Before running the examples, you'll need to configure your environment:

**For users outside Databricks notebooks**: Set your Databricks environment variables:

```bash
export DATABRICKS_HOST="https://your-workspace.cloud.databricks.com"
export DATABRICKS_TOKEN="your-personal-access-token"
```

**For users inside Databricks notebooks**: These credentials are automatically set for you.

**API Keys**: Ensure your LLM provider API keys are set:

```bash
export OPENAI_API_KEY="your-openai-api-key"
# Add other provider keys as needed if using txtai with different models
```

### Basic Example

The first example traces a [Textractor pipeline](https://neuml.github.io/txtai/pipeline/data/textractor/).

Note

On serverless compute clusters, autologging for genAI tracing frameworks is not automatically enabled. You must explicitly enable autologging by calling the appropriate `mlflow.<library>.autolog()` function for the specific integrations you want to trace.

```python
import mlflow
from mlflow.entities.trace_location import UnityCatalog
from txtai.pipeline import Textractor
import os

# Ensure any necessary LLM provider API keys are set in your environment if Textractor uses one
# For example, if it internally uses OpenAI:
# os.environ["OPENAI_API_KEY"] = "your-openai-key"

# Enable MLflow auto-tracing for txtai
mlflow.txtai.autolog()

# Set up MLflow tracking to Databricks
mlflow.set_tracking_uri("databricks")
mlflow.set_experiment(
    experiment_name="/Shared/txtai-demo",
    trace_location=UnityCatalog(
        catalog_name="<UC_CATALOG_NAME>",
        schema_name="<UC_SCHEMA_NAME>",
        table_prefix="<UC_TABLE_PREFIX>",
    ),
)

# Define and run a simple Textractor pipeline.
textractor = Textractor()
textractor("https://github.com/neuml/txtai")
```

![txtai Textractor Tracing via autolog](<../_media/txtai_textractor_tracing_10829e_130551.png>)

### Retrieval Augmented Generation (RAG)

The next example traces a [RAG pipeline](https://neuml.github.io/txtai/pipeline/text/rag/).

```python
import mlflow
from txtai import Embeddings, RAG
import os

# Ensure your LLM provider API key (e.g., OPENAI_API_KEY for the Llama model via some services) is set
# os.environ["OPENAI_API_KEY"] = "your-key" # Or HUGGING_FACE_HUB_TOKEN, etc.

# Enable MLflow auto-tracing for txtai
mlflow.txtai.autolog()

# Set up MLflow tracking to Databricks if not already configured
# mlflow.set_tracking_uri("databricks")
# mlflow.set_experiment("/Shared/txtai-rag-demo")

wiki = Embeddings()
wiki.load(provider="huggingface-hub", container="neuml/txtai-wikipedia-slim")

# Define prompt template
template = """
Answer the following question using only the context below. Only include information
specifically discussed.

question: {question}
context: {context} """

# Create RAG pipeline
rag = RAG(
    wiki,
    "hugging-quants/Meta-Llama-3.1-8B-Instruct-AWQ-INT4",
    system="You are a friendly assistant. You answer questions from users.",
    template=template,
    context=10,
)

rag("Tell me about the Roman Empire", maxlength=2048)
```

![txtai Rag Tracing via autolog](<../_media/txtai_rag_tracing_0d688c_6883d6.png>)

### Agent

The last example runs a [txtai agent](https://neuml.github.io/txtai/agent/) designed to research questions on astronomy.

```python
import mlflow
from txtai import Agent, Embeddings
import os

# Ensure your LLM provider API key (e.g., OPENAI_API_KEY for the Llama model via some services) is set
# os.environ["OPENAI_API_KEY"] = "your-key" # Or HUGGING_FACE_HUB_TOKEN, etc.

# Enable MLflow auto-tracing for txtai
mlflow.txtai.autolog()

# Set up MLflow tracking to Databricks if not already configured
# mlflow.set_tracking_uri("databricks")
# mlflow.set_experiment("/Shared/txtai-agent-demo")

def search(query):
    """
    Searches a database of astronomy data.

    Make sure to call this tool only with a string input, never use JSON.

    Args:
        query: concepts to search for using similarity search

    Returns:
        list of search results with for each match
    """

    return embeddings.search(
        "SELECT id, text, distance FROM txtai WHERE similar(:query)",
        10,
        parameters={"query": query},
    )

embeddings = Embeddings()
embeddings.load(provider="huggingface-hub", container="neuml/txtai-astronomy")

agent = Agent(
    tools=[search],
    llm="hugging-quants/Meta-Llama-3.1-8B-Instruct-AWQ-INT4",
    max_iterations=10,
)

researcher = """
{command}

Do the following.
 - Search for results related to the topic.
 - Analyze the results
 - Continue querying until conclusive answers are found
 - Write a Markdown report
"""

agent(
    researcher.format(
        command="""
Write a detailed list with explanations of 10 candidate stars that could potentially be habitable to life.
"""
    ),
    maxlength=16000,
)
```

![txtai Agent Tracing via autolog](<../_media/txtai_agent_tracing_8a3587_42b55f.png>)

### Additional resources

For more examples and guidance on using txtai with MLflow, see the [MLflow txtai extension documentation](https://github.com/neuml/mlflow-txtai/tree/master).

## Additional resources

- [Understand tracing concepts](<overview.md>) - Learn how MLflow captures and organizes trace data for RAG and agent workflows
- [Debug and observe your app](<observe_with_traces.md>) - Use the Trace UI to analyze your txtai application's behavior
- [Evaluate your app's quality](<evaluate_app/_index.md>) - Set up quality assessment for your semantic search and RAG applications
