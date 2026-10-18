---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/typescript_build_options/02_Local_build"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/typescript-build-options"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build and deploy TypeScript Azure Functions apps - Local build

[← Choosing a build method + Package your app for deployment](<01_Choosing_a_build_method_Package_yo.md>) · [Remote build →](<03_Remote_build.md>) · section 2/4 of [Build and deploy TypeScript Azure Functions apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Understand how to build and deploy your TypeScript code projects to Azure Functions, including local build, remote build, and custom dependencies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/typescript-build-options](https://learn.microsoft.com/en-us/azure/azure-functions/typescript-build-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you don't explicitly request a remote build, your machine installs dependencies and compiles TypeScript. You then package and deploy the entire compiled project and dependencies locally to your function app. 

Local build results in a larger package upload but gives you complete control over the build process and ensures compatibility with your development environment.

For TypeScript projects that use local build:

1. **Precompile TypeScript**: Compile your TypeScript code locally before deployment.
1. **Install dependencies**: Run `npm install` or `yarn install` to install dependencies locally.
1. **Build verification**: Ensure your build outputs work correctly in your local environment.
1. **Deploy compiled output**: Deploy the compiled JavaScript along with dependencies.

Example build commands for local build:

```bash
# Install dependencies
npm install

# Compile TypeScript
npm run build
# or
tsc

# Deploy with local build (no remote compilation)
func azure functionapp publish <APP_NAME> --no-build
```

You can configure the following tools to use local build:
- [**Azure Functions Core Tools**](<../functions_run_local/_index.md>): use [`func azure functionapp publish`](<../../11_Reference/functions_core_tools_reference/13_func_azure_functionapp_publish.md#func-azure-functionapp-publish>) with the `--no-build` flag.
- [**AZ CLI**](https://learn.microsoft.com/en-us/cli/azure/functionapp): [`az functionapp deployment source config-zip`](https://learn.microsoft.com/en-us/cli/azure/functionapp/deployment/source#az-functionapp-deployment-source-config-zip) 
- [**Continuous delivery by using GitHub Actions**](<../../08_Deployment_and_Integration/functions_how_to_github_actions/_index.md>): set the `remote-build` parameter to `false` for the Flex Consumption plan or set `scm-do-build-during-deployment` and `enable-oryx-build` to `false` for Dedicated plans.
