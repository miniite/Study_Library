---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/create_custom_tool/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/create-custom-tool"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create agent tools using Unity Catalog functions - Requirements

[← overview](<_index.md>) · [Step 2: Create and test a function →](<02_Step_2_Create_and_test_a_function.md>) · section 1/5 of [Create agent tools using Unity Catalog functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Create and test a Unity Catalog function, then use UCFunctionToolkit to add it to a Python agent as a tool.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/create-custom-tool](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/create-custom-tool); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- A Azure Databricks notebook with Python 3.10 or above. On classic compute, use Databricks Runtime 15.0 or above.
- [Serverless compute](<../../18_Compute/serverless.md#requirements>) enabled in your workspace. The Function Client uses serverless general compute to run tools; a SQL warehouse alone is not sufficient.
- `USE CATALOG` and `USE SCHEMA` on the function's parent catalog and schema. Creating a function also requires `CREATE FUNCTION` on the schema; calling an existing function requires `EXECUTE` on it. See [Function privileges](<../../27_Unity_Catalog/privileges_reference/_index.md>).
- A model that supports tool calling. The LangGraph example uses a [Azure Databricks model endpoint](<../../12_Unity_Gateway/function_calling/_index.md>). The OpenAI, Anthropic, and LlamaIndex examples use provider API credentials, as described in their tabs.

## Step 1: Install the libraries

Run the installation command for your framework in a notebook cell:

| Framework | Installation command |
| --- | --- |
| LangGraph | `%pip install --upgrade unitycatalog-langchain[databricks] databricks-langchain langgraph` |
| OpenAI | `%pip install --upgrade unitycatalog-openai[databricks]` |
| Anthropic | `%pip install --upgrade unitycatalog-anthropic[databricks]` |
| LlamaIndex | `%pip install --upgrade unitycatalog-llamaindex[databricks] llama-index-llms-openai` |

For package source code, see the [Unity Catalog AI repository](https://github.com/unitycatalog/unitycatalog/tree/main/ai).

Then restart Python in a separate cell:

```python
dbutils.library.restartPython()
```
