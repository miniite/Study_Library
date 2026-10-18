---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/python_build_options/02_Remote_build"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/python-build-options"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build your Python Azure Functions apps - Remote build

[← Quick comparison for build actions + Deployment package considerations](<01_Quick_comparison_for_build_actions.md>) · [Local build →](<03_Local_build.md>) · section 2/4 of [Build your Python Azure Functions apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Understand how to build and deploy your Python code projects to Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/python-build-options](https://learn.microsoft.com/en-us/azure/azure-functions/python-build-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> Remote build is the recommended approach for a code-only deployment of your Python app to Functions.

With [remote build](<../../08_Deployment_and_Integration/functions_deployment_technologies/03_Key_concepts.md#remote-build>), the Functions platform handles package installation and ensures compatibility with the remote 
runtime environment. Using remote build also results in a smaller deployment package.

You can use remote build when you publish your Python app using these tools: 

- [**Azure Functions Core Tools**](<../functions_run_local/_index.md>): the [`func azure functionapp publish`](<../../11_Reference/functions_core_tools_reference/13_func_azure_functionapp_publish.md#func-azure-functionapp-publish>) command requests a remote build by default when publishing Python apps.
- [**AZ CLI**](https://learn.microsoft.com/en-us/cli/azure/functionapp): [`az functionapp deployment source config-zip`](https://learn.microsoft.com/en-us/cli/azure/functionapp/deployment/source#az-functionapp-deployment-source-config-zip) uses remote build by default when deploying Python apps.
- [**Visual Studio Code**](<../functions_develop_vs_code/_index.md>): the **Azure Functions: Deploy to Azure...** command always uses a remote build.
- [**Continuous delivery by using GitHub Actions**](<../../08_Deployment_and_Integration/functions_how_to_github_actions/_index.md>): the **Azure/functions-action@v1** action uses remote build when the `remote-build` parameter is set to `true` for the Flex Consumption plan or when 
`scm-do-build-during-deployment` and `enable-oryx-build` are set to `true` for Dedicated plans.

To enable remote build for other scenarios, like [**Continuous delivery with Azure Pipelines**](<../../08_Deployment_and_Integration/functions_how_to_azure_devops.md>), see [Enabling Remote Build](<../../08_Deployment_and_Integration/functions_deployment_technologies/03_Key_concepts.md#remote-build>).

Remote build also supports custom package indexes when by using the [`PIP_EXTRA_INDEX_URL`](<../../11_Reference/functions_app_settings/_index.md>) app setting. For more information, see [Remote build](<../../08_Deployment_and_Integration/functions_deployment_technologies/03_Key_concepts.md#remote-build>).

>**Important**
> Remote build installs all dependencies listed in `requirements.txt`. To ensure all required packages are installed, be sure to include those dependencies in your `requirements.txt` file.
