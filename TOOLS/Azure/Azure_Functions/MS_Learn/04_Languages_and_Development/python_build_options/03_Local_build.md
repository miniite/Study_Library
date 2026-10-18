---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/python_build_options/03_Local_build"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/python-build-options"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build your Python Azure Functions apps - Local build

[← Remote build](<02_Remote_build.md>) · [Custom dependencies →](<04_Custom_dependencies.md>) · section 3/4 of [Build your Python Azure Functions apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Understand how to build and deploy your Python code projects to Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/python-build-options](https://learn.microsoft.com/en-us/azure/azure-functions/python-build-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you don't request a remote build, then dependencies are instead installed on your machine. The entire local project and dependencies are then packaged locally and deployed to your function app. Using local build results in a larger package upload.

You also need to install dependencies into the correct directory. Use `pip install --target="./.python_packages/lib/site-packages"` to install required dependencies into your local `.python_packages/lib/site-packages` folder.
For example, if you have your dependencies listed in a `requirements.txt` file, you can run this command:

```bash
pip install --target="./.python_packages/lib/site-packages" -r requirements.txt
```
Use local build when:

- You're developing locally on Linux or macOS.
- Remote build isn't available or is restricted.
- You want to define dependencies in a file other than `requirements.txt`, such as `pyproject.toml`.

The following tools can be configured to use local build:
- [**Azure Functions Core Tools**](<../functions_run_local/_index.md>): use [`func azure functionapp publish`](<../../11_Reference/functions_core_tools_reference/13_func_azure_functionapp_publish.md#func-azure-functionapp-publish>) with the `--no-build` flag.
- [**AZ CLI**](https://learn.microsoft.com/en-us/cli/azure/functionapp): [`az functionapp deployment source config-zip`](https://learn.microsoft.com/en-us/cli/azure/functionapp/deployment/source#az-functionapp-deployment-source-config-zip) with the `--build-remote=false` flag.
- [**Continuous delivery by using GitHub Actions**](<../../08_Deployment_and_Integration/functions_how_to_github_actions/_index.md>): set the `remote-build` parameter to `false` for the Flex Consumption plan or set 
`scm-do-build-during-deployment` and `enable-oryx-build` to `false` for Dedicated plans.

>**Important**
>When developing your Python apps on a Windows computer, don't use local build. Packages built on a Windows computer often have issues being deployed to and running on Linux in Azure Functions. 
Only use local build if you're confident the package runs on Linux based systems.
