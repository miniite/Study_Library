---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/typescript_build_options/03_Remote_build"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/typescript-build-options"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build and deploy TypeScript Azure Functions apps - Remote build

[← Local build](<02_Local_build.md>) · [Custom dependencies →](<04_Custom_dependencies.md>) · section 3/4 of [Build and deploy TypeScript Azure Functions apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Understand how to build and deploy your TypeScript code projects to Azure Functions, including local build, remote build, and custom dependencies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/typescript-build-options](https://learn.microsoft.com/en-us/azure/azure-functions/typescript-build-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you use [remote build](<../../08_Deployment_and_Integration/functions_deployment_technologies/03_Key_concepts.md#remote-build>), the Functions platform handles package installation, TypeScript compilation, and ensures compatibility with the remote runtime environment. 

By using remote build, you get a smaller deployment package because you don't need to include `node_modules` or compiled JavaScript files.

When you deploy TypeScript projects by using remote build:

1. **Automatic detection**: The platform detects TypeScript projects by the presence of `tsconfig.json`.
1. **Compilation**: The platform compiles TypeScript files by using your project's TypeScript configuration.
1. **Dependency installation**: The platform installs both `dependencies` and `devDependencies` from `package.json`, since build-time packages like `typescript` are needed for compilation.
1. **Optimization**: The platform includes only necessary files in the final deployment package.

You can use remote build when you publish your TypeScript app by using these tools:

- [**Azure Functions Core Tools**](<../functions_run_local/_index.md>): the [`func azure functionapp publish`](<../../11_Reference/functions_core_tools_reference/13_func_azure_functionapp_publish.md#func-azure-functionapp-publish>) command requires the `--build-remote=true` flag to enable remote build for Node.js apps.
- [**AZ CLI**](https://learn.microsoft.com/en-us/cli/azure/functionapp): [`az functionapp deployment source config-zip`](https://learn.microsoft.com/en-us/cli/azure/functionapp/deployment/source#az-functionapp-deployment-source-config-zip) requires the `--build-remote=true` flag to enable remote build for Node.js apps.
- [**Visual Studio Code**](<../functions_develop_vs_code/_index.md>): the **Azure Functions: Deploy to Azure...** command always uses a remote build.
- [**Continuous delivery by using GitHub Actions**](<../../08_Deployment_and_Integration/functions_how_to_github_actions/_index.md>): the **Azure/functions-action@v1** action uses remote build when the `remote-build` parameter is set to `true` for the Flex Consumption plan or when `scm-do-build-during-deployment` and `enable-oryx-build` are set to `true` for Dedicated plans.

To enable remote build for other scenarios, like [**Continuous delivery with Azure Pipelines**](<../../08_Deployment_and_Integration/functions_how_to_azure_devops.md>), see [Enabling Remote Build](<../../08_Deployment_and_Integration/functions_deployment_technologies/03_Key_concepts.md#remote-build>).
