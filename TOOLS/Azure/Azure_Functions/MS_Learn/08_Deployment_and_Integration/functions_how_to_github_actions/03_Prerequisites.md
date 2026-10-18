---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_how_to_github_actions/03_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-github-actions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy to Azure Functions by using GitHub Actions - Prerequisites

[← Authentication overview](<02_Authentication_overview.md>) · [Create a managed identity for GitHub Actions deployment →](<04_Create_a_managed_identity_for_GitH.md>) · section 3/9 of [Deploy to Azure Functions by using GitHub Actions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Set up continuous deployment for your Azure Functions app by using GitHub Actions with OpenID Connect (OIDC) authentication.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-github-actions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-github-actions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

+ An Azure account with an active subscription. [Create an account for free](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).

+ A GitHub account. If you don't have one, sign up for [free](https://github.com/join).  

+ Project source code in a GitHub repository.

+ A basic understanding of GitHub Actions workflows. If you're new to GitHub Actions, see [Understanding GitHub Actions](https://docs.github.com/actions/about-github-actions/understanding-github-actions).

+ A working function app hosted on Azure (code-only or container-based).

+ (Container deployments only) An existing container registry, such as [Azure Container Registry](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-get-started-azure-cli).   
+ [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli), when developing locally. You can also use the Azure CLI in Azure Cloud Shell.
