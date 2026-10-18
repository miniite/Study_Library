---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_rollback_deployments"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-rollback-deployments"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Recover from a bad Flex Consumption plan app deployment

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-rollback-deployments)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to recover from a bad deployment to an app running in the Flex Consumption plan by rolling back or rolling forward through your deployment process.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-rollback-deployments](https://learn.microsoft.com/en-us/azure/azure-functions/functions-rollback-deployments); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a deployment introduces a bug, you need a way to recover quickly. This article shows you how to recover from a bad deployment to a [Flex Consumption](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>) function app by using a continuous integration and continuous deployment (CI/CD) process. This process includes these recovery methods:

| Recovery method | Speed | When to use | Description |
| --- | --- | --- | --- |
| Re-run previous successful run ([roll back](#roll-back-a-deployment)) | Fastest | Known good version exists, or no data or state changes between versions | Select a previous run and re-run it, then wait for build and deploy. |
| `git revert` and then `git push` ([roll forward](#roll-forward-a-deployment)) | Moderate | Fix is simple, or external state can't be rolled back | Identify the breaking commit, revert it, and push. Then wait for the same build and deploy time. |
| `git commit` a hotfix and then `git push` ([roll forward](#roll-forward-a-deployment)) | Slowest | Root cause is known and needs a targeted fix | Identify the root cause; create, review, test, and merge a fix; and then wait for build and deploy to complete. |

These strategies recover both your function app code and the app settings, so your configuration changes are recoverable with code changes.

## Sections (read in order)

1. [Why you need CI/CD to recover a deployment](<01_Why_you_need_CI_CD_to_recover_a_de.md>)
2. [Prerequisites](<02_Prerequisites.md>)
3. [Prepare your deployment to manage app settings](<03_Prepare_your_deployment_to_manage.md>)
4. [Roll back a deployment](<04_Roll_back_a_deployment.md>)
5. [Validate before merging](<05_Validate_before_merging.md>)
