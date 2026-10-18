---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_rollback_deployments/02_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-rollback-deployments"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Recover from a bad Flex Consumption plan app deployment - Prerequisites

[← Why you need CI/CD to recover a deployment](<01_Why_you_need_CI_CD_to_recover_a_de.md>) · [Prepare your deployment to manage app settings →](<03_Prepare_your_deployment_to_manage.md>) · section 2/5 of [Recover from a bad Flex Consumption plan app deployment](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to recover from a bad deployment to an app running in the Flex Consumption plan by rolling back or rolling forward through your deployment process.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-rollback-deployments](https://learn.microsoft.com/en-us/azure/azure-functions/functions-rollback-deployments); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- An existing function app deployed to a [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>) in Azure.

- Source code in a Git repository. Use Git tags or record commit SHAs for each release so you can quickly identify what to roll back to. 

- A deployment configured for your function app:

    #### [GitHub Actions](#tab/github-actions)
       
    A workflow configured with OIDC authentication as described in [Continuous delivery by using GitHub Actions](<../functions_how_to_github_actions/_index.md>). The workflow must use `azure/login`. Publish-profile auth doesn't support the `az cli` commands used in this guide.
    
    #### [Azure Pipelines](#tab/azure-pipelines)
    
    A pipeline configured with a service connection as described in [Continuous delivery by using Azure Pipelines](<../functions_how_to_azure_devops.md>).

    ---
