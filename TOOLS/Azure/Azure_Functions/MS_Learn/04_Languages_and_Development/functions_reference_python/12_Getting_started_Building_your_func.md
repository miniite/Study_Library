---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_python/12_Getting_started_Building_your_func"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions developer reference guide for Python apps - Getting started + Building your function app - Package management

[← Getting started + Building your function app - Environment variables](<11_Getting_started_Building_your_func.md>) · [Running and deploying →](<13_Running_and_deploying.md>) · section 12/16 of [Azure Functions developer reference guide for Python apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/16)** - Understand how to develop, validate, and deploy your Python code projects to Azure Functions using the Python library for Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use other Python packages in your Azure Functions app, list them in a `requirements.txt` file at the root of your project. Python's import system imports these packages, and you can reference them as usual.
To learn more about building and deployment options with external dependencies, see [Build Options for Python Function Apps](<../python_build_options/_index.md>).

For example, the following sample shows how the `requests` module is included and used in the function app.
```text
<requirements.txt>
requests==2.31.0
```
Install the package locally with `pip install -r requirements.txt`.

After you install the package, you can import and use it in your function code:

```python
import azure.functions as func
import requests

def main(req: func.HttpRequest) -> func.HttpResponse:
    r = requests.get("https://api.github.com")
    return func.HttpResponse(f"Status: {r.status_code}")
```

```python
import azure.functions as func
import requests

app = func.FunctionApp()

@app.function_name(name="HttpExample")
@app.route(route="call_api")
def main(req: func.HttpRequest) -> func.HttpResponse:
    r = requests.get("https://api.github.com")
    return func.HttpResponse(f"Status: {r.status_code}")
```

#### Considerations
- Conflicts with built-in modules:
   - Avoid naming your project folders after [Python standard libraries](https://docs.python.org/3/library/) (for example, `email/`, `json/`).
   - Don't include Python native libraries (like `logging`, `asyncio`, or `uuid`) in `requirements.txt`.
- Deployment:
   - To prevent [`ModuleNotFound` errors](<../recover_python_functions/01_Troubleshoot_ModuleNotFoundError.md#troubleshoot-modulenotfounderror>), ensure you list all required dependencies in `requirements.txt`.
   - If you update your app's Python version, rebuild and redeploy your app on the new Python version to avoid dependency conflicts with previously built packages.
- Non-PyPI dependencies:
   - You can include dependencies that aren't available on PyPI in your app, such as local packages, wheel files, or private feeds. For setup instructions, see [Custom dependencies in Python Azure Functions](<../python_build_options/04_Custom_dependencies.md#custom-dependencies>).
- Azure Functions Python worker dependencies:
   - If your package contains certain libraries that might collide with the worker's dependencies (for example, `protobuf` or `grpcio`), set [PYTHON_ISOLATE_WORKER_DEPENDENCIES](<../../11_Reference/functions_app_settings/_index.md>) to `1` in app settings to prevent your application from referring to the worker's dependencies. For Python 3.13 and later, [this feature is enabled by default](#python-313-updates).
