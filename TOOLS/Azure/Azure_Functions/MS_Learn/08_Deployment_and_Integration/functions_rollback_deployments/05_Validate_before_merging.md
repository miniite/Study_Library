---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_rollback_deployments/05_Validate_before_merging"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-rollback-deployments"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Recover from a bad Flex Consumption plan app deployment - Validate before merging

[← Roll back a deployment](<04_Roll_back_a_deployment.md>) · [overview ↑](<_index.md>) · section 5/5 of [Recover from a bad Flex Consumption plan app deployment](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to recover from a bad deployment to an app running in the Flex Consumption plan by rolling back or rolling forward through your deployment process.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-rollback-deployments](https://learn.microsoft.com/en-us/azure/azure-functions/functions-rollback-deployments); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Regardless of your recovery strategy, validate and fix commits before merging them to your production branch to avoid compounding the problem. 

These recommendations apply whether you're rolling forward proactively or fixing the branch after a rollback:

- **Use a staging environment**: Because the Flex Consumption plan doesn't currently support deployment slots, instead consider deploying to a separate Flex Consumption plan app to validate your fix before merging to the production branch.

- **Automate health checks**: Add a postdeploy step that calls a health check endpoint in your app and verifies a positive response. On failure, consider triggering a rerun of the previous successful run to roll back automatically.

- **Monitor after deployment**: Set up Application Insights alerts for regression detection. Early detection reduces the impact of a bad deployment.

## Related content

- [Continuous delivery by using GitHub Actions](<../functions_how_to_github_actions/_index.md>)
- [Continuous delivery by using Azure Pipelines](<../functions_how_to_azure_devops.md>)
- [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>)
- [Azure Functions infrastructure as code](<../../04_Languages_and_Development/functions_infrastructure_as_code/_index.md>)
- [Manage your function app](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/_index.md>)
