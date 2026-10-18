---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/unstructured_retrieval_tools/03_Add_tracing_to_a_retriever_tool"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/unstructured-retrieval-tools"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect agents to unstructured data - Add tracing to a retriever tool

[← Query a vector search index outside Databricks](<02_Query_a_vector_search_index_outsid.md>) · [Read files from a Unity Catalog volume →](<04_Read_files_from_a_Unity_Catalog_vo.md>) · section 3/7 of [Connect agents to unstructured data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Use Custom Agents to create agent tools to query unstructured data sources, such as a document corpus, using AI Search indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/unstructured-retrieval-tools](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/unstructured-retrieval-tools); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Add MLflow tracing to monitor and debug your retriever. Tracing lets you view inputs, outputs, and metadata for each step of execution.

The previous example adds the [@mlflow.trace decorator](https://mlflow.org/docs/latest/tracing/index.html#tracing-fluent-apis) to both the `__call__` and parsing methods. The decorator creates a [span](https://mlflow.org/docs/latest/tracing/tutorials/concept#concept-of-a-span) that starts when the function is invoked and ends when it returns. MLflow automatically records the function's input and output and any exceptions raised.

Note

LangChain, LlamaIndex, and OpenAI library users can use MLflow auto logging in addition to manually defining traces with the decorator. See [Tracing overview](<../overview.md>).

Return a list of `Document` objects with `page_content` and `metadata`, as the example above does. This follows the [MLflow retriever span schema](https://mlflow.org/docs/latest/genai/concepts/span/#retriever-spans), so evaluation and review tools can recognize the retrieved documents.
