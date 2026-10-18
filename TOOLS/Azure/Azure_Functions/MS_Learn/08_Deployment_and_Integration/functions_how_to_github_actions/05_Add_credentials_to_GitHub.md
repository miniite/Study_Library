---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_how_to_github_actions/05_Add_credentials_to_GitHub"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-github-actions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy to Azure Functions by using GitHub Actions - Add credentials to GitHub

[← Create a managed identity for GitHub Actions deployment](<04_Create_a_managed_identity_for_GitH.md>) · [Create the workflow from a template →](<06_Create_the_workflow_from_a_templat.md>) · section 5/9 of [Deploy to Azure Functions by using GitHub Actions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - Set up continuous deployment for your Azure Functions app by using GitHub Actions with OpenID Connect (OIDC) authentication.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-github-actions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-github-actions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the values you copied when you [created the managed identity](#create-a-managed-identity-for-github-actions-deployment).

1. In [GitHub](https://github.com/), go to your repository.

1. Go to **Settings** > **Secrets and variables** > **Actions**.

1. On the **Secrets** tab, select **New repository secret**.

1. Create each of the following secrets:

    | Name | Value |
    | ---- | ----- |
    | `AZURE_CLIENT_ID` | The `clientId` of the managed identity |
    | `AZURE_TENANT_ID` | The `tenantId` of the managed identity |
    | `AZURE_SUBSCRIPTION_ID` | The subscription ID that contains your function app |

For container deployments from a private registry, you also need registry-specific secrets. For more information, see [Docker Login Action](https://github.com/marketplace/actions/docker-login#usage).
