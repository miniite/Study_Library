---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_python/13_Running_and_deploying"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions developer reference guide for Python apps - Running and deploying

[← Getting started + Building your function app - Package management](<12_Getting_started_Building_your_func.md>) · [Build and deployment →](<14_Build_and_deployment.md>) · section 13/16 of [Azure Functions developer reference guide for Python apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/16)** - Understand how to develop, validate, and deploy your Python code projects to Azure Functions using the Python library for Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section provides information about [running functions locally](#running-locally), [Python version support](#supported-python-versions), [build and deployment options](#build-and-deployment), and runtime configuration. Use this information to successfully run your function app in both local and Azure environments.

### Running locally
You can run and test your Python function app on your local machine before deploying to Azure. 

#### Using Azure Functions Core Tools
Install [Azure Functions Core Tools](<../functions_run_local/_index.md>) and start the local runtime by running the `func start` command from your project root:

```bash
func start
```

When you start the function app locally, Core Tools displays all the functions it finds for your app:

```output
Functions:
        http_trigger:  http://localhost:7071/api/http_trigger
```

You can learn more about how to use Core Tools by visiting [Develop Azure Functions locally using Core Tools](<../functions_run_local/_index.md>).

#### Invoking the function directly

By using `azure-functions >= 1.21.0`, you can also call functions directly by using the Python interpreter without running Core Tools. This approach is useful for quick unit tests:

```python
# function_app.py
import azure.functions as func

app = func.FunctionApp(http_auth_level=func.AuthLevel.ANONYMOUS)

@app.route(route="http_trigger")
def http_trigger(req: func.HttpRequest) -> func.HttpResponse:
    return "Hello, World!"

# Test the function directly
print(http_trigger(None))
```

To see the output, run the file directly with Python:

```bash
> python function_app.py

Hello, World!
```

```python
# __init__.py
import azure.functions as func

def main(req: func.HttpRequest) -> func.HttpResponse:
    return func.HttpResponse("Hello, World!")

# Test the function directly
print(main(None))
```

To see the output, run the file directly with Python:

```bash
> python __init__.py

Hello, World!
```

This approach doesn't require any extra packages or setup and is ideal for quick validation during development. For more in-depth testing, see [Unit testing](#unit-testing).

### Supported Python versions
Azure Functions supports the Python versions listed in [Supported languages in Azure Functions](<../supported_languages/_index.md>).
For more general information, see the [Azure Functions runtime support policy](<../../01_Overview_and_Resources/language_support_policy.md>).

Keep these considerations in mind when you update your app:

- If an existing Python 3.11 app on a Linux Elastic Premium or Dedicated (App Service) plan uses a Debian Bullseye managed image, [update the app to a Debian Bookworm image](<../../06_Hosting_Scale_and_Networking/set_runtime_version/05_Update_the_managed_Linux_image.md#update-the-managed-linux-image>) to stay on a supported Linux distribution.
- Rebuild the app and its dependencies by using the new version if you change the Python version for your function app.
- Redeploy the rebuilt app. Changing the Python version doesn't automatically rebuild existing deployment artifacts and dependencies.
