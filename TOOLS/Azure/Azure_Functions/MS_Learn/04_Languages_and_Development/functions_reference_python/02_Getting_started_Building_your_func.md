---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_python/02_Getting_started_Building_your_func"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions developer reference guide for Python apps - Getting started + Building your function app - Programming model

[← Getting started + Building your function app](<01_Getting_started_Building_your_func.md>) · [Getting started + Building your function app - Alternative entry point →](<03_Getting_started_Building_your_func.md>) · section 2/16 of [Azure Functions developer reference guide for Python apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/16)** - Understand how to develop, validate, and deploy your Python code projects to Azure Functions using the Python library for Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Functions supports two versions of the Python programming model:

| Version | Description |
| ---- | ----- |
| 2.x | Use a decorator-based approach to define triggers and bindings directly in your Python code file. You implement each function as a global, stateless method in a `function_app.py` file or a referenced blueprint file. This model version is recommended for new Python apps. |
| 1.x | You define triggers and bindings for each function in a separate `function.json` file. You implement each function as a global, stateless method in your Python code file. This version of the model supports legacy apps. |

This article targets a specific Python model version. Choose your desired version at the [top of the article](#top).
> **Important**
> Use the v2 programming model for a **decorator-based approach** to define triggers and bindings directly in your code.

In the Python v1 programming model, each function is defined as a global, stateless `main()` method inside a file named `__init__.py`.
The function’s triggers and bindings are configured separately in a `function.json` file, and the binding `name` values are used as parameters in your `main()` method.

**Example**

Here's a simple function that responds to an HTTP request:
```python
# __init__.py
def main(req):
    user = req.params.get('user')
    return f'Hello, {user}!'
```

Here's the corresponding `function.json` file:

#### Key concepts
- The function has a single HTTP trigger.
- The [HttpRequest] object contains request headers, query parameters, route parameters, and the message body. This function gets the value of the `name` query parameter from the `params` parameter of the [HttpRequest] object.
- To send a name in this example, append `?name={name}` to the exposed function URL. For example, if running locally, the full URL might look like `http://localhost:7071/api/http_trigger?name=Test`.
For examples using bindings, see [Triggers and Bindings](#triggers-and-bindings).

Use the `azure-functions` SDK and include **type annotations** to improve IntelliSense and editor support:
```python
# __init__.py
import azure.functions as func

def http_trigger(req: func.HttpRequest) -> str:
```

```text
# requirements.txt
azure-functions
```

#### The `azure-functions` library
The `azure-functions` Python library provides the core types used to interact with the Azure Functions runtime. To see all types and methods available, visit the [`azure-functions` API](https://learn.microsoft.com/en-us/python/api/azure-functions/).
Your function code can use `azure-functions` to:
- Access trigger input data (for example, `HttpRequest`, `TimerRequest`)
- Create output values (such as `HttpResponse`)
- Interact with runtime-provided context and binding data

If you're using `azure-functions` in your app, include it in your project dependencies.

> **Note**
> The `azure-functions` library defines the programming surface for Python Azure Functions, but it isn’t a general-purpose SDK. Use it specifically for authoring and running functions within the Azure Functions runtime.
