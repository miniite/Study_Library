---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_continuous_deployment/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-continuous-deployment"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Continuous deployment for Azure Functions - Requirements

[← overview](<_index.md>) · [Select a build provider →](<02_Select_a_build_provider.md>) · section 1/5 of [Continuous deployment for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to continuously deploy Azure Functions projects by using the CI/CD workflow supported by your hosting plan.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-continuous-deployment](https://learn.microsoft.com/en-us/azure/azure-functions/functions-continuous-deployment); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The unit of deployment for functions in Azure is the function app. For continuous deployment to succeed, the directory structure of your project must be compatible with the basic folder structure that Azure Functions expects. When you create your code project by using Azure Functions Core Tools, Visual Studio Code, or Visual Studio, the Azure Functions templates create code projects with the correct directory structure. You deploy all functions in a function app at the same time and in the same package.

After you enable continuous deployment, access to function code in the Azure portal is configured as *read-only* because the *source of truth* resides elsewhere.

>**Note**
>The Deployment Center doesn't support enabling continuous deployment for a function app with [inbound network restrictions](<../../06_Hosting_Scale_and_Networking/functions_networking_options/_index.md>). Instead, configure the build provider workflow directly in GitHub or Azure Pipelines. The runner or agent must be able to reach the app's deployment endpoint under the configured access restrictions. When the endpoint is private, the runner or agent also needs private DNS resolution. For Azure Pipelines, use a [self-hosted agent](https://learn.microsoft.com/en-us/azure/devops/pipelines/agents/agents#self-hosted-agents) on a connected network or a [managed DevOps agent pool with networking](https://learn.microsoft.com/en-us/azure/devops/managed-devops-pools/configure-networking). For GitHub Actions, use a [self-hosted runner](https://docs.github.com/actions/hosting-your-own-runners/managing-self-hosted-runners/about-self-hosted-runners) on a connected network or a [GitHub-hosted runner with Azure private networking](https://docs.github.com/organizations/managing-organization-settings/about-azure-private-networking-for-github-hosted-runners-in-your-organization).

When your function app has [inbound network restrictions](<../../06_Hosting_Scale_and_Networking/functions_networking_options/_index.md>), the workflow runner or agent must be able to reach the app's deployment endpoint under the configured access restrictions. When the endpoint is private, the runner or agent also needs private DNS resolution. For Azure Pipelines, use a [self-hosted agent](https://learn.microsoft.com/en-us/azure/devops/pipelines/agents/agents#self-hosted-agents) on a connected network or a [managed DevOps agent pool with networking](https://learn.microsoft.com/en-us/azure/devops/managed-devops-pools/configure-networking). For GitHub Actions, use a [self-hosted runner](https://docs.github.com/actions/hosting-your-own-runners/managing-self-hosted-runners/about-self-hosted-runners) on a connected network or a [GitHub-hosted runner with Azure private networking](https://docs.github.com/organizations/managing-organization-settings/about-azure-private-networking-for-github-hosted-runners-in-your-organization).

Your CI/CD workflow must build a valid Azure Functions container image, push the image to a registry that your container app can access, and update the function app to create a revision from that image. For more information, see [Create a function app on Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/functions-container-apps).
