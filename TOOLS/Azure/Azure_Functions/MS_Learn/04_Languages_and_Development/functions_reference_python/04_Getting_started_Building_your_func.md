---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_python/04_Getting_started_Building_your_func"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions developer reference guide for Python apps - Getting started + Building your function app - Folder structure

[← Getting started + Building your function app - Alternative entry point](<03_Getting_started_Building_your_func.md>) · [Getting started + Building your function app - Reading route parameters →](<05_Getting_started_Building_your_func.md>) · section 4/16 of [Azure Functions developer reference guide for Python apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/16)** - Understand how to develop, validate, and deploy your Python code projects to Azure Functions using the Python library for Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following structure for a Python Azure Functions project:

```cmd
<project_root>/
│
├── .venv/                   # (Optional) Local Python virtual environment
├── .vscode/                 # (Optional) VS Code workspace settings
│
├── my_first_function/       # Function directory
│   └── __init__.py          # Function code file
│   └── function.json        # Function binding configuration file
│
├── my_second_function/
│   └── __init__.py  
│   └── function.json 
│
├── shared/                  # (Optional) Pure helper code with no triggers/bindings
│   └── utils.py
│
├── additional_functions/    # (Optional) Contains blueprints for organizing related Functions
│   └── blueprint_1.py  
│
├── tests/                   # (Optional) Unit tests for your functions
│   └── test_my_function.py
│
├── .funcignore              # Excludes files from being published
├── host.json                # Global function app configuration
├── local.settings.json      # Local-only app settings (not published)
├── requirements.txt         # (Optional) Defines Python dependencies for remote build
├── Dockerfile               # (Optional) For custom container deployment
```

#### Key files and folders

| File / Folder           | Description                                                                                                      | Required for app to run in Azure       |
|-------------------------|------------------------------------------------------------------------------------------------------------------|----------------------------------------|
| `my_first_function/`    | Directory for a single function.                                                                                 | ✅                                      |
| `__init__.py/`          | Main script where the `my_first_function` function code is defined.                                              | ✅                                      |
| `function.json/`        | Contains the binding configuration for the `my_first_function` function.                                         | ✅                                      |
| `host.json`             | Global configuration for all functions in the app.                                                               | ✅                                      |
| `requirements.txt`      | Python dependencies installed during publish when using [remote build](<../python_build_options/02_Remote_build.md#remote-build>).  | ❌ (recommended for package management) |
| `local.settings.json`   | Local-only app settings and secrets (never published).                                                           | ❌ (required for local development)     |
| `.funcignore`           | Specifies files and folders to exclude from deployment (for example, `.venv/`, `tests/`, `local.settings.json`). | ❌ (recommended)                        |
| `.venv/`                | Local virtual environment for Python (excluded from deployment).                                                 | ❌                                      |
| `.vscode/`              | Editor config for Visual Studio Code. Not required for deployment.                                               | ❌                                      |
| `shared/`               | Holds helper code shared across the Function App project                                                         | ❌                                      |
| `additional_functions/` | Used for modular code organization—typically with [blueprints](#organizing-with-blueprints).                     | ❌                                      |
| `tests/`                | Unit tests for your function app. Not published to Azure.                                                        | ❌                                      |
| `Dockerfile`            | Defines a custom container for deployment.                                                                       | ❌                                      |

In the Python v2 programming model, Azure Functions uses a **decorator-based approach** to define triggers and bindings directly in your code. Each function is implemented as a **global, stateless method** within a `function_app.py` file.

**Example**

Here's a simple function that responds to an HTTP request:
```python
import azure.functions as func

app = func.FunctionApp()

@app.route("hello")
def http_trigger(req):
    user = req.params.get("user")
    return f"Hello, {user}!"
```

```text
# requirements.txt
azure-functions
```

#### Key concepts
- The code imports the `azure-functions` package and uses decorators and types to define the function app.
- The function has a single HTTP trigger.
- The [HttpRequest] object contains request headers, query parameters, route parameters, and the message body. This function gets the value of the `name` query parameter from the `params` parameter of the [HttpRequest] object.
- To send a name in this example, append `?name={name}` to the exposed function URL. For example, if running locally, the full URL might look like `http://localhost:7071/api/http_trigger?name=Test`.
For examples using bindings, see [Triggers and Bindings](#triggers-and-bindings).

#### The `azure-functions` library
The `azure-functions` Python library is a core part of the Azure Functions programming model. It provides the decorators, trigger and binding types, and request/response objects used to define and interact with functions at runtime.
To see all types and decorators available, visit the [`azure-functions` API](https://learn.microsoft.com/en-us/python/api/azure-functions/).
Your function app code depends on this library to:
- Define all functions using the `FunctionApp` object
- Declare triggers and bindings (for example, `@app.route`, `@app.timer_trigger`)
- Access typed inputs and outputs (such as `HttpRequest` and `HttpResponse`, and Out`)

You must include `azure-functions` in your project dependencies. To learn more, see [package management](#package-management).

> **Note**
> The `azure-functions` library defines the programming surface for Python Azure Functions, but it isn’t a general-purpose SDK. Use it specifically for authoring and running functions within the Azure Functions runtime.

Use **type annotations** to improve IntelliSense and editor support:
```python
def http_trigger(req: func.HttpRequest) -> str:
```
