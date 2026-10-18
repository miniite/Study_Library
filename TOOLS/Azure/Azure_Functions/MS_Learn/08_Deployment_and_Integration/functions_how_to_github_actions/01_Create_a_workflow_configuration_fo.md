---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_how_to_github_actions/01_Create_a_workflow_configuration_fo"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-github-actions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy to Azure Functions by using GitHub Actions - Create a workflow configuration for Azure Functions

[← overview](<_index.md>) · [Authentication overview →](<02_Authentication_overview.md>) · section 1/9 of [Deploy to Azure Functions by using GitHub Actions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Set up continuous deployment for your Azure Functions app by using GitHub Actions with OpenID Connect (OIDC) authentication.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-github-actions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-github-actions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You maintain a YAML file (.yml) that defines the workflow configuration in the `/.github/workflows/` path in your repository. This definition contains the actions and parameters that make up the workflow, which is specific to the development language of your functions.

Choose a method for creating your workflow file using the selector at the top of the article:

| Method | Best for | OIDC support |
| ---- | ---- | ---- |
| **Workflow template** | Full control: copy an OIDC-ready template and customize it | Requires configuration |
| **Azure portal** | Easiest setup: portal can create the identity, credentials, and workflow file for you | Configured for you |
| **GitHub marketplace** | GitHub-first: start from GitHub's built-in marketplace templates | Requires configuration and template modification |
