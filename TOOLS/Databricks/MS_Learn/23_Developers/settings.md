---
id: "TOOLS/Databricks/MS_Learn/23_Developers/settings"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/settings"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Settings for the Databricks IDE extension

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/settings)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about extension Settings for the Databricks extension for Visual Studio Code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/settings](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article lists extension settings for the Databricks IDE extension. See [Databricks IDE extension](<vscode_ext.md>)

## Settings reference

The Databricks IDE extension adds the following settings to Visual Studio Code. Open the [Settings editor](https://code.visualstudio.com/docs/getstarted/settings#_settings-editor) using the Visual Studio Code Command Palette command **Preferences: Open Settings**. The [settings.json](https://code.visualstudio.com/docs/getstarted/settings#_settingsjson) file can also be modified directly.

| Settings editor (Extensions > Databricks) | `settings.json` | Description |
| --- | --- | --- |
| **Bundles: Remove State Refresh Interval** | `databricks.bundle.remoteStateRefreshInterval` | The interval in minutes at which the remote state of the bundle is refreshed. |
| **Clusters: Only Show Accessible Clusters** | `databricks.clusters.onlyShowAccessibleClusters` | Checked or set to `true` to enable filtering for only those clusters that you can run code on. The default is unchecked or `false` (do not enable filtering for those clusters). |
| **Experiments: Opt Into** | `databricks.experiments.optInto` | Enables or disables experimental features for the extension. Available features include:   - `views.cluster`: Shows or hides the **Clusters** view. See [Select compute for running code and jobs](<configure/_index.md>). |
| **Ipython Dir** | `databricks.ipythonDir` | The absolute path to a directory for storing IPython files. The default is the IPYTHONDIR environment variable if it is set, or `~/.ipython`. |
| **Logs: Enabled** | `databricks.logs.enabled` | Whether to enable logging. The default is `true`. Reload your window for changes to take effect. |
| **Logs: Max Array Length** | `databricks.logs.maxArrayLength` | The maximum number of items to show for array fields. The default is `2`. |
| **Logs: Max Field Length** | `databricks.logs.maxFieldLength` | The maximum length of each field displayed in the logs output panel. The default is `40`. |
| **Logs: Truncation Depth** | `databricks.logs.truncationDepth` | The maximum depth of logs to show without truncation. The default is `2`. |
| **Override Databricks Config File** | `databricks.overrideDatabricksConfigFile` | An alternate location for the `.databrickscfg` file that the extension uses for authentication. |
| **Wsfs: Rearrange Cells** | `databricks.wsfs.rearrangeCells` | Enable or disable rearranging cells in wrapper files created when using `workspace` as the sync destination. Databricks recommends keeping this setting enabled. If it is disabled, you will need to manually handle the `sys.path` for local imports in your notebooks. |

## Environment variable definitions files

Visual Studio Code supports environment variable definitions files for Python projects. Create a file with the extension `.env`, and Visual Studio Code applies the environment variables within this `.env` file at run time. For more information, see [Environment variable definitions file](https://code.visualstudio.com/docs/python/environments#_environment-variable-definitions-file) in the Visual Studio Code documentation.

The Databricks IDE extension uses the `python.envFile` setting for the location of an environment variable definitions file. The default value for this Visual Studio Code setting is `{workspaceFolder}/.env`, but you can modify it using the [Settings editor](https://code.visualstudio.com/docs/getstarted/settings#_settings-editor) or in [settings.json](https://code.visualstudio.com/docs/getstarted/settings#_settingsjson). These environment variables are only applied when code is run locally.
