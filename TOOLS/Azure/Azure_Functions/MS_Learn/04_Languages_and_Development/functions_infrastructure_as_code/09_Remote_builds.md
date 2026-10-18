---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_infrastructure_as_code/09_Remote_builds"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate resource deployment for your function app in Azure Functions - Remote builds

[← Zip deployment package](<08_Zip_deployment_package.md>) · [Linux containers →](<10_Linux_containers.md>) · section 9/17 of [Automate resource deployment for your function app in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/17)** - Learn how to build, validate, and use a Bicep file or an Azure Resource Manager template to deploy your function app and related Azure resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code](https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The deployment process assumes that the .zip file you use or a zip deployment contains a ready-to-run app. This assumption means that by default no customizations are run. 

Some scenarios require you to rebuild your app remotely. One example is when you need to include Linux-specific packages in Python or Node.js apps that you developed on a Windows computer. In this case, you can configure Functions to perform a remote build on your code after the zip deployment. 

The way that you request a remote build depends on the operating system to which you're deploying:

**Windows**

When you deploy an app to Windows, the deployment process runs language-specific commands, like `dotnet restore` for C# apps or `npm install` for Node.js apps.

To enable the same build processes that you get with continuous integration, add `SCM_DO_BUILD_DURING_DEPLOYMENT=true` to your application settings in your deployment code and remove the `WEBSITE_RUN_FROM_PACKAGE` setting entirely.

**Linux**

To enable the same build processes that you get with continuous integration, add both `SCM_DO_BUILD_DURING_DEPLOYMENT=true` and `ENABLE_ORYX_BUILD=true` to your application settings in your deployment code. Remove the `WEBSITE_RUN_FROM_PACKAGE` setting entirely when you request the remote build.

Function apps that are built remotely on Linux can run from a package.

---
