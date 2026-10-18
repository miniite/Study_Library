---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_rollback_deployments/01_Why_you_need_CI_CD_to_recover_a_de"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-rollback-deployments"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Recover from a bad Flex Consumption plan app deployment - Why you need CI/CD to recover a deployment

[← overview](<_index.md>) · [Prerequisites →](<02_Prerequisites.md>) · section 1/5 of [Recover from a bad Flex Consumption plan app deployment](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to recover from a bad deployment to an app running in the Flex Consumption plan by rolling back or rolling forward through your deployment process.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-rollback-deployments](https://learn.microsoft.com/en-us/azure/azure-functions/functions-rollback-deployments); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you deploy code to your Flex Consumption plan app: 

- Your code is deployed as a zip package to a blob storage container, which is mounted at startup. 
- Each deployment overwrites the current package. 
- The platform keeps no built-in revision history to retain previous versions.
- The [deployment slots](<../functions_deployment_slots/_index.md>) feature isn't currently supported.   
- App settings are applied separately through the Azure portal, CLI, or infrastructure-as-code (IaC), and the platform can't restore them to a previous state.

These deployment behaviors limit your options for recovering your Flex Consumption plan app from a bad deployment. 

Your Git history and CI/CD process provide the only way to track code deployments at a given point in time. Building a deployment that includes both code and configuration enables you to recover from a bad release by pointing the next run at a known good commit.

For more information about the Flex Consumption deployment model, see [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/07_Deployment.md#deployment>) and [Site updates in the Flex Consumption plan](<../flex_consumption_site_updates/_index.md>).
