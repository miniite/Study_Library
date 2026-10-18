---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/03_app"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - app

[← alert](<02_alert.md>) · [app - app.config →](<04_app_app_config.md>) · section 3/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The app resource defines a [Databricks app](https://docs.databricks.com/api/workspace/apps/create). For information about Databricks Apps, see [Databricks Apps](<../../19_Apps/databricks_apps.md>).

Apps are supported in [Python for Declarative Automation Bundles](<../python_f37fab/_index.md>). See [databricks.bundles.apps](https://databricks.github.io/cli/python/databricks.bundles.apps.html).

To add an app, specify the settings to define the app, including the required `source_code_path`.

Tip

You can initialize a bundle with a Streamlit Databricks app using the following command:

```bash
databricks bundle init https://github.com/databricks/bundle-examples --template-dir contrib/templates/streamlit-app
```

*Added in Databricks CLI version 0.239.0*

```yaml
apps:
  <app-name>:
    <app-field-name>: <app-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `budget_policy_id` | String | The budget policy ID for the app. *Added in Databricks CLI version 0.243.0* |
| `compute_max_instances` | Integer | Maximum number of app instances the app is configured to run. Must be set together with `compute_min_instances`. *Added in Databricks CLI version 1.2.0* |
| `compute_min_instances` | Integer | Minimum number of app instances the app is configured to run. Must be set together with `compute_max_instances`. *Added in Databricks CLI version 1.2.0* |
| `compute_size` | String | The compute size for the app. Valid values are `MEDIUM`, `LARGE`, or `XLARGE` but depend on workspace configuration. *Added in Databricks CLI version 0.273.0* |
| `config` | Map | App configuration commands and environment variables. See [app.config](#app-config). *Added in Databricks CLI version 0.283.0* |
| `description` | String | The description of the app. *Added in Databricks CLI version 0.239.0* |
| `git_repository` | Map | The Git repository configuration for app deployments. When specified, deployments can reference code from this repository by providing only the git reference (branch, tag, or commit). See [app.git\_repository](#app-git_repository). *Added in Databricks CLI version 0.283.0* |
| `git_source` | Map | The Git source configuration for app deployments. Specifies which Git reference (branch, tag, or commit) to use when deploying the app. Used in conjunction with `git_repository` to deploy code directly from git. The `source_code_path` within `git_source` specifies the relative path to the app code within the repository. See [app.git\_source](#app-git_source). *Added in Databricks CLI version 0.290.0* |
| `lifecycle` | Map | The behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 0.268.0* |
| `name` | String | The name of the app. The name must contain only lowercase alphanumeric characters and hyphens. It must be unique within the workspace. *Added in Databricks CLI version 0.239.0* |
| `permissions` | Sequence | The app's permissions. See [permissions](<../reference_7081ff/05_permissions.md#permissions>). *Added in Databricks CLI version 0.239.0* |
| `resources` | Sequence | The app compute resources. See [app.resources](#app-resources). *Added in Databricks CLI version 0.239.0* |
| `source_code_path` | String | The `./app` local path of the Databricks app source code. *Added in Databricks CLI version 0.239.0* |
| `telemetry_export_destinations` | Sequence | The telemetry export destinations for the app. See [app.telemetry\_export\_destinations](#app-telemetry_export_destinations). *Added in Databricks CLI version 0.294.0* |
| `usage_policy_id` | String | The ID of the serverless usage policy to use for this app. *Added in Databricks CLI version 0.283.0* |
| `user_api_scopes` | Sequence | The user API scopes. *Added in Databricks CLI version 0.246.0* |
