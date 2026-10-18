---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/06_app_app_git_source"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - app - app.git\_source

[← app - app.git\_repository](<05_app_app_git_repository.md>) · [app - app.resources →](<07_app_app_resources.md>) · section 6/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The Git source configuration for app deployments.

| Key | Type | Description |
| --- | --- | --- |
| `branch` | String | The Git branch to be checked out. |
| `commit` | String | The Git commit SHA to be checked out. |
| `source_code_path` | String | Relative path to the app source code within the Git repository. If not specified, the root of the repository is used. |
| `tag` | String | The Git tag to be checked out. |
