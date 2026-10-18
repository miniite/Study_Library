---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_python/14_Build_and_deployment"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions developer reference guide for Python apps - Build and deployment

[← Running and deploying](<13_Running_and_deploying.md>) · [Observability and testing →](<15_Observability_and_testing.md>) · section 14/16 of [Azure Functions developer reference guide for Python apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/16)** - Understand how to develop, validate, and deploy your Python code projects to Azure Functions using the Python library for Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To learn more about the recommended build mechanism for your scenario, see [Build Options](<../python_build_options/_index.md>). For a general overview of deployment, see [Deployment technologies in Azure Functions](<../../08_Deployment_and_Integration/functions_deployment_technologies/_index.md>).

**Deployment mechanisms quick comparison**

| **Tool / Platform**                                                                             | **Command / Action**                                                                                                                  | **Best Use Case**                                                                                                                                             |
|-------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [**Azure Functions Core Tools**](<../functions_run_local/_index.md>)                                      | [`func azure functionapp publish <APP_NAME>`](<../../11_Reference/functions_core_tools_reference/13_func_azure_functionapp_publish.md#func-azure-functionapp-publish>)                     | Ideal for CI runs, local automation, or when working cross-platform.                                                                                          |
| [**AZ CLI**](https://learn.microsoft.com/en-us/cli/azure/functionapp)                                                            | [`az functionapp deployment source config-zip`](https://learn.microsoft.com/en-us/cli/azure/functionapp/deployment/source#az-functionapp-deployment-source-config-zip) | Useful when scripting deployments outside of Core Tools. Works well in automated pipelines or cloud-based terminals (Azure Cloud Shell).                      |
| [**Visual Studio Code (Azure Functions Extension)**](<../functions_develop_vs_code/_index.md>)            | **Command Palette → “Azure Functions: Deploy to Azure…”**                                                                             | Best for beginners or interactive deployments. Automatically handles packaging and build.                                                                     |
| [**GitHub Actions**](<../../08_Deployment_and_Integration/functions_how_to_github_actions/_index.md>)                                      | `Azure/functions-action@v1`                                                                                                           | Ideal for GitHub-based CI/CD. Enables automated deployments on push or PR merges.                                                                             |
| [**Azure Pipelines**](<../../08_Deployment_and_Integration/functions_how_to_azure_devops.md>)                                       | `AzureFunctionApp@2` task                                                                                                             | Enterprise CI/CD using Azure DevOps. Best for controlled release workflows, gated builds, and multi-stage pipelines.                                          |
| [**Custom Container Deployment**](<../../08_Deployment_and_Integration/functions_how_to_custom_container/_index.md>) | Push container → `az functionapp create --image <container>`                                                                          | Required when you need OS-level packages, custom Python builds, pinned runtimes, or unsupported dependencies (for example, system libraries, local binaries). |
| [**Portal-based Function Creation**](<../functions_create_function_app_portal/_index.md>)                 | Create function in the [Azure portal](https://portal.azure.com) → inline editor                                                       | Use only for **simple**, dependency-free functions. Great for demos or learning, but **not recommended** for apps requiring third-party packages.             |

> **Note**
> [**Portal-based Function Creation**](<../functions_create_function_app_portal/_index.md>) doesn't support third-party dependencies and isn't recommended for creating production apps. You can't install or reference packages outside `azure-functions` and the built-in Python standard library.

> **Important**
> Function apps still running the [end-of-life v3 runtime](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-versions#retired-versions) on Linux in a Consumption plan stop running after September 30, 2026. To avoid service disruption, [migrate your app to the v4 runtime](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migrate-version-3-version-4).
>
> The option to host function apps on Linux in a Consumption plan is retiring on 30 September 2028. The Linux Consumption plan isn't getting any new features or [language versions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/supported-languages). Apps running on Windows in a Consumption plan aren't currently affected. [Migrate your apps to the Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migration/migrate-plan-consumption-to-flex) before the retirement date.

### Python 3.13+ updates
Starting with Python 3.13, Azure Functions introduces several major runtime and performance improvements that affect how you build and run your apps.
Key changes include:

- Runtime version control: You can now optionally pin or upgrade your app to specific Python worker versions by referencing the [`azure-functions-runtime`](https://pypi.org/project/azure-functions-runtime/) package in your `requirements.txt`.
   - Without version control enabled, your app runs on a default version of the Python runtime, which Functions manages. You must modify your *requirements.txt* file to request the latest released version, a prereleased version, or to pin your app to a specific version of the Python runtime.
   - You enable runtime version control by adding a reference to the Python runtime package to your *requirements.txt* file, where the value assigned to the package determines the runtime version used.
   - Avoid pinning any production app to prerelease (alpha, beta, or dev) runtime versions.
   - To be aware of changes, review [Python runtime release notes](https://github.com/Azure/azure-functions-python-worker/releases) regularly.  
   - The following table indicates the versioning behavior based on the version value of this setting in your *requirements.txt* file:
      
      | Version                      | Example                          | Behavior                                                                                                                                                                                                                                                                                                                                                                                                                            |
      |------------------------------|----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
      | No value set                 | `azure-functions-runtime`        | Your Python 3.13+ app runs on the latest available version of the Functions Python runtime. This option is best for staying current with platform improvements and features, since your app automatically receives the latest stable runtime updates.                                                                                                                                                                               |
      | Pinned to a specific version | `azure-functions-runtime==1.2.0` | Your Python 3.13+ app stays on the pinned runtime version and doesn't receive automatic updates. You must instead manually update your pinned version to take advantage of new features, fixes, and improvements in the runtime. Pinning is recommended for critical production workloads where stability and predictability are essential. Pinning also lets you test your app on prereleased runtime versions during development. |
      | No package reference         | n/a                              | By not setting the `azure-functions-runtime`, your Python 3.13+ app runs on a default version of the Python runtime that is behind the latest released version. Updates are made periodically by Functions. This option ensures stability and broad compatibility. However, access to the newest features and fixes are delayed until the default version is updated.                                                               |

- Dependency isolation: Your app’s dependencies (like `grpcio` or `protobuf`) are fully isolated from the worker’s dependencies, preventing version conflicts. The app setting [`PYTHON_ISOLATE_WORKER_DEPENDENCIES`](<../../11_Reference/functions_app_settings/_index.md>) has no impact for apps running on Python 3.13 or later.
- Simplified [HTTP streaming](<../../05_Triggers_and_Bindings/functions_bindings_http_webhook_trigger/_index.md>) setup—no special app settings required.
- Removed support for worker extensions and shared memory features.

- Runtime version control: You can now optionally pin or upgrade your app to specific Python worker versions by referencing the [`azure-functions-runtime-v1`](https://pypi.org/project/azure-functions-runtime-v1/) package in your `requirements.txt`.
   - Without version control enabled, your app runs on a default version of the Python runtime, which Functions manages. You must modify your *requirements.txt* file to request the latest released version, a prereleased version, or to pin your app to a specific version of the Python runtime.
   - You enable runtime version control by adding a reference to the Python runtime package to your *requirements.txt* file, where the value assigned to the package determines the runtime version used.
   - Avoid pinning any production app to prerelease (alpha, beta, or dev) runtime versions.
   - To be aware of changes, review [Python runtime release notes](https://github.com/Azure/azure-functions-python-worker/releases) regularly.    
   - The following table indicates the versioning behavior based on the version value of this setting in your *requirements.txt* file:
      
      | Version                      | Example                             | Behavior                                                                                                                                                                                                                                                                                                                                                                                                                            |
      |------------------------------|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
      | No value set                 | `azure-functions-runtime-v1`        | Your Python 3.13+ app runs on the latest available version of the Functions Python runtime. This option is best for staying current with platform improvements and features, since your app automatically receives the latest stable runtime updates.                                                                                                                                                                               |
      | Pinned to a specific version | `azure-functions-runtime-v1==1.2.0` | Your Python 3.13+ app stays on the pinned runtime version and doesn't receive automatic updates. You must instead manually update your pinned version to take advantage of new features, fixes, and improvements in the runtime. Pinning is recommended for critical production workloads where stability and predictability are essential. Pinning also lets you test your app on prereleased runtime versions during development. |
      | No package reference         | n/a                                 | By not setting the `azure-functions-runtime-v1`, your Python 3.13+ app runs on a default version of the Python runtime that is behind the latest released version. Updates are made periodically by Functions. This option ensures stability and broad compatibility. However, access to the newest features and fixes are delayed until the default version is updated.                                                            |

- Dependency isolation: Your app’s dependencies (like `grpcio` or `protobuf`) are fully isolated from the worker’s dependencies, preventing version conflicts. The app setting [`PYTHON_ISOLATE_WORKER_DEPENDENCIES`](<../../11_Reference/functions_app_settings/_index.md>) has no impact for apps running on Python 3.13 or later.
- Removed support for worker extensions and shared memory features.
