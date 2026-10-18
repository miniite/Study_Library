---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/python_build_options/04_Custom_dependencies"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/python-build-options"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build your Python Azure Functions apps - Custom dependencies

[← Local build](<03_Local_build.md>) · [overview ↑](<_index.md>) · section 4/4 of [Build your Python Azure Functions apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Understand how to build and deploy your Python code projects to Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/python-build-options](https://learn.microsoft.com/en-us/azure/azure-functions/python-build-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions supports custom and other non-PyPI dependencies by using the [`PIP_EXTRA_INDEX_URL`] app setting or by creating a local build on a Linux or macOS computer.

### Remote build with an extra index URL
When your private packages are available online, you can request a remote build after setting the private package location by using the [`PIP_EXTRA_INDEX_URL`] app setting.
When you set [`PIP_EXTRA_INDEX_URL`], remote builds use this package feed during deployment. [`PIP_INDEX_URL`](<../../11_Reference/functions_app_settings/_index.md>) replaces the package index,
so consider using [`PIP_EXTRA_INDEX_URL`] instead to prevent unexpected behavior.

### Local packages or wheels
Local packages and wheels are supported when building python Azure Function apps.

To install these packages or wheels using [remote build](#remote-build), you can include the dependencies in your `requirements.txt` file and deploy with [remote build enabled](<../../08_Deployment_and_Integration/functions_deployment_technologies/03_Key_concepts.md#remote-build>).

For example, your `requirements.txt` file might look like the following snippet:
```text
 # Installing a custom wheel
 <my_package_wheel>.whl
 
 # Installing a local package
 path/to/my/package
 ```

To install these dependencies using [local build](#local-build), install the dependencies into your local `.python_packages/lib/site-packages` folder and deploy with [remote build disabled](#local-build).
For example, if you have the packages defined in your `requirements.txt` file, you can install and publish using the following commands and Core Tools:
 ```bash
 pip install --target="./.python_packages/lib/site-packages" -r requirements.txt
 func azure functionapp publish <APP_NAME> --no-build
 ```

## Related articles

- [Azure Functions Developer Reference Guide (Python)](<../functions_reference_python/_index.md>)
- [Deployment technologies in Azure Functions](<../../08_Deployment_and_Integration/functions_deployment_technologies/_index.md>)

[`PIP_EXTRA_INDEX_URL`]: ./functions-app-settings.md#pip_extra_index_url
