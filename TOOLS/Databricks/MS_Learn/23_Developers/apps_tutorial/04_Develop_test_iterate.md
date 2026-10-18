---
id: "TOOLS/Databricks/MS_Learn/23_Developers/apps_tutorial/04_Develop_test_iterate"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/apps-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage Databricks apps using Declarative Automation Bundles - Develop, test, iterate

[← Deploy the app to the workspace](<03_Deploy_the_app_to_the_workspace.md>) · [Deploy to production →](<05_Deploy_to_production.md>) · section 4/5 of [Manage Databricks apps using Declarative Automation Bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Complete a tutorial that demonstrates how to develop and deploy Databricks apps using Declarative Automation Bundles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/apps-tutorial](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/apps-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Continue to make changes to your app locally, then redeploy the bundle to update the app in the workspace. During testing, you might want to configure usage permissions for the app for other users in your Azure Databricks workspace, which you can do by [specifying permissions](<../permissions.md#define-permissions-for-a-specific-resource>):

```yaml
resources:
  apps:
    hello_world_app:
      name: 'hello-world-app'
      source_code_path: . # This assumes the app source code is at the root of the project.
      description: 'A Databricks app'
      permissions:
        - level: CAN_USE
          group_name: users
```

To start the app in the workspace, run the app in the bundle by specifying the resource key for the app in the command:

```bash
databricks bundle run hello_world_app
```
