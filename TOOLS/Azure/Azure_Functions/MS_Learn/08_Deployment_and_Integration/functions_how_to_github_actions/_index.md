---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_how_to_github_actions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-github-actions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy to Azure Functions by using GitHub Actions

**Learn page, split into 9 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-github-actions)

<!-- explainer:start -->
> **From Microsoft Learn** - Set up continuous deployment for your Azure Functions app by using GitHub Actions with OpenID Connect (OIDC) authentication.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-github-actions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-github-actions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use a [GitHub Actions workflow](https://docs.github.com/actions/learn-github-actions/introduction-to-github-actions#the-components-of-github-actions) to automatically build and deploy your function code to Azure by using the [`Azure/functions-action`](https://github.com/Azure/functions-action).

To deploy by using GitHub Actions, complete these three key steps:

1. [Create a user-assigned managed identity](#create-a-managed-identity-for-github-actions-deployment) in Azure with a federated credential that trusts your GitHub repository, and assign it the Website Contributor role on your function app.
1. Add the identity's client ID, tenant ID, and subscription ID as [repository secrets](https://docs.github.com/actions/security-guides/using-secrets-in-github-actions) in GitHub.
1. Add a workflow YAML file to your repository that uses `azure/login` with OpenID Connect (OIDC) to authenticate, then calls [`Azure/functions-action`] to deploy.

When you [use the Azure portal](<_index.md>) to enable GitHub Actions, Functions automatically performs these tasks, both in your Azure subscription and in your GitHub repository.

## Sections (read in order)

1. [Create a workflow configuration for Azure Functions](<01_Create_a_workflow_configuration_fo.md>)
2. [Authentication overview](<02_Authentication_overview.md>)
3. [Prerequisites](<03_Prerequisites.md>)
4. [Create a managed identity for GitHub Actions deployment](<04_Create_a_managed_identity_for_GitH.md>)
5. [Add credentials to GitHub](<05_Add_credentials_to_GitHub.md>)
6. [Create the workflow from a template](<06_Create_the_workflow_from_a_templat.md>)
7. [Create the workflow configuration in the portal](<07_Create_the_workflow_configuration.md>)
8. [Create the workflow configuration file](<08_Create_the_workflow_configuration.md>)
9. [Azure Functions action](<09_Azure_Functions_action.md>)
