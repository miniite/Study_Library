---
id: "TOOLS/Databricks/MS_Learn/23_Developers/apps_tutorial"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/apps-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage Databricks apps using Declarative Automation Bundles

**Learn page, split into 5 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/apps-tutorial)

<!-- explainer:start -->
> **From Microsoft Learn** - Complete a tutorial that demonstrates how to develop and deploy Databricks apps using Declarative Automation Bundles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/apps-tutorial](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/apps-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks Apps lets you create secure data and AI applications on the Databricks platform that you can easily share with users. You can manage deployments of your apps using Declarative Automation Bundles. For more information about apps and bundles, see [Databricks Apps](<../../19_Apps/databricks_apps.md>) and [What are Declarative Automation Bundles?](<../bundles_ac2b9f.md>).

This page walks you through developing a Databricks app locally, then configuring a bundle to manage deployments of the app to the Databricks workspace using Declarative Automation Bundles.

Tip

To initialize an example bundle with a Streamlit app, use the streamlit-app bundle template with the `bundle init` command:

```bash
databricks bundle init https://github.com/databricks/bundle-examples --template-dir contrib/templates/streamlit-app
```

## Sections (read in order)

1. [Requirements + Create an app locally](<01_Requirements_Create_an_app_locally.md>)
2. [Develop and debug the app locally](<02_Develop_and_debug_the_app_locally.md>)
3. [Deploy the app to the workspace](<03_Deploy_the_app_to_the_workspace.md>)
4. [Develop, test, iterate](<04_Develop_test_iterate.md>)
5. [Deploy to production](<05_Deploy_to_production.md>)
