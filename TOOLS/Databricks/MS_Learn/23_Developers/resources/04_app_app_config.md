---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/04_app_app_config"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - app - app.config

[← app](<03_app.md>) · [app - app.git\_repository →](<05_app_app_git_repository.md>) · section 4/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

App configuration commands and environment variables. See [Configure Databricks app execution with `app.yaml`](<../../19_Apps/app_runtime.md>).

| Key | Type | Description |
| --- | --- | --- |
| `command` | Sequence | The commands to run the app, for example `["streamlit", "run", "app.py"]` |
| `env` | Sequence | A list of `name` and `value` pairs that specify app environment variables to set in the app runtime environment. This will override the environment variables specified in the app.yaml file. For information about default app environment variables, see [Databricks Apps environment](<../../19_Apps/system_env.md>). Environment variables are not set until the app is started. |
