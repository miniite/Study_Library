---
id: "TOOLS/Databricks/MS_Learn/19_Apps/app_runtime"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/app-runtime"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure Databricks app execution with app.yaml

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/app-runtime)

<!-- explainer:start -->
> **From Microsoft Learn** - This article describes how to configure the build and deployment for a Databricks app using an app.yaml file.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/app-runtime](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/app-runtime); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `app.yaml` file in a Databricks app defines how your app runs. If your app requires a different entry point or environment-specific configuration, you can include this optional file in your project to override the default behavior.

You can use the `.yaml` or `.yml` file extension. This file must be located in the root of your project directory.

## Supported settings

The `app.yaml` file supports the following settings.

| Setting | Type | Description |
| --- | --- | --- |
| `command` | `sequence` | Use this setting when you require a custom command to run your app. By default, Azure Databricks runs Python apps using the command `python <my-app.py>`, where `<my-app.py>` is the first `.py` file in your app's file structure. If your app includes Node.js, the default command is `npm run start`. See [Deployment logic](<deploy/01_Deployment_logic.md#deployment-logic>). Because Azure Databricks doesn't run the command in a shell, environment variables defined outside the app configuration aren't available to your app. The one exception is `DATABRICKS_APP_PORT`, which is substituted with the actual port number in the command at runtime. If your app requires additional parameters to run, use the `env` structure. This setting is optional. |
| `env` | `list` | Azure Databricks automatically sets several [default environment variables](<system_env.md>) in the app runtime environment. This top-level key defines an optional list of additional environment variables to pass to your app. Each variable can use a hardcoded value or reference an external source, such as a secret or database entry. The valid items in the list are:   - `name`: The name of the environment variable. - One of:   - `value`: The value for the environment variable.   - `valueFrom`: The name of an external source that contains the value, such as a secret or a database table. See [Use environment variables to access resources](<environment_variables.md#access-resources>).   This setting is optional. |

## Example `app.yaml` for a Streamlit app

The following `app.yaml` file shows how to configure a Streamlit app. It uses a custom command to start the app with `streamlit run`, and it sets environment variables for the SQL warehouse ID and a usage tracking flag.

```yaml
command: ['streamlit', 'run', 'app.py']
env:
  - name: 'DATABRICKS_WAREHOUSE_ID'
    value: 'quoz2bvjy8bl7skl'
  - name: 'STREAMLIT_GATHER_USAGE_STATS'
    value: 'false'
```

Use a setup like this if your app depends on a specific compute resource, such as a SQL warehouse, or requires certain environment variables to control runtime behavior.

## Example `app.yaml` for a Flask app

This example shows how to configure a Flask app using the Gunicorn server. The `command` setting specifies the Gunicorn startup parameters, and the `env` section sets the path to a Unity Catalog volume as an environment variable.

```yaml
command:
  - gunicorn
  - app:app
  - -w
  - 4
env:
  - name: 'VOLUME_URI'
    value: '/Volumes/catalog-name/schema-name/dir-name'
```

Use this approach when your app needs a production-ready WSGI server like Gunicorn and when it depends on data stored in a Unity Catalog volume or another environment-specific path.

## Additional resources

- [Define environment variables in a Databricks app](<environment_variables.md>)
- [Deploy a Databricks app](<deploy/_index.md>)
- [Databricks Apps environment](<system_env.md>)
