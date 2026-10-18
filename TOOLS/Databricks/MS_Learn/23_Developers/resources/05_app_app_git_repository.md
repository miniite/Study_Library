---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/05_app_app_git_repository"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - app - app.git\_repository

[← app - app.config](<04_app_app_config.md>) · [app - app.git\_source →](<06_app_app_git_source.md>) · section 5/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The Git repository configuration specifying the location of the repository.

| Key | Type | Description |
| --- | --- | --- |
| `auto_deploy` | Boolean | When true, automatically deploys the app on push events to the branch configured in the app's `git_source`. *Added in Databricks CLI version 1.14.0* |
| `caller_credential_id` | Integer | ID of a personal access token Git credential owned by the caller, used to grant the app's service principal access to this repository. *Added in Databricks CLI version 1.14.0* |
| `provider` | String | Required. Git provider. Case insensitive. Supported values: `gitHub`, `gitHubEnterprise`, `bitbucketCloud`, `bitbucketServer`, `azureDevOpsServices`, `gitLab`, `gitLabEnterpriseEdition`, `awsCodeCommit`. *Added in Databricks CLI version 0.283.0* |
| `url` | String | Required. URL of the Git repository. *Added in Databricks CLI version 0.283.0* |
