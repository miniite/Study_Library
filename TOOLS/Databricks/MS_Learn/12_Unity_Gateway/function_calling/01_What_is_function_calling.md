---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/function_calling/01_What_is_function_calling"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/function-calling"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Function calling on Azure Databricks - What is function calling?

[← overview](<_index.md>) · [Supported models →](<02_Supported_models.md>) · section 1/3 of [Function calling on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn about function calling on Databricks, including what it is, when to use it and how to implement it with your AI applications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/function-calling](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/function-calling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Function calling provides a way for you to control the output of LLMs, so they generate structured responses more reliably. When you use a function call, you describe functions in the API call by describing the function arguments using a JSON schema. The LLM itself does not call these functions, but instead it creates a JSON object that users can use to call the functions in their code.

For function calling on Databricks, the basic sequence of steps are as follows:

1. Call the model using the submitted query and a set of functions defined in the `tools` parameter.
2. The model decides whether or not to call the defined functions. When the function is called, the content is a JSON object of strings that adheres to your custom schema.
3. Parse the strings into JSON in your code, and call your function with the provided arguments if they exist.
4. Call the model again by appending the structured response as a new message. The structure of the response is defined by the functions you previously provided in `tools`. From here, the model summarizes the results and sends that summary to the user.

## When to use function calling

The following are example use cases for function calling:

- Create assistants that can answer questions by calling other APIs. For example, you can define functions like `send_email(to: string, body: string)` or `current_weather(location: string, unit: 'celsius' | 'fahrenheit')`.
- Define and use API calls based on natural language. Like taking the statement, “Who are my top customers?” and making that into an API call named, `get_customers(min_revenue: int, created_before: string, limit: int)` and calling that API.

For batch inference or data processing tasks, like converting unstructured data into structured data. Databricks recommends using [structured outputs](<../structured_outputs.md>).
