---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_core_tools_reference/11_func_azure_functionapp"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions local runtime and tools reference - `func azure functionapp`

[← `func workload update`](<10_func_workload_update.md>) · [`func azure functionapp logstream` →](<12_func_azure_functionapp_logstream.md>) · section 11/24 of [Azure Functions local runtime and tools reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/24)** - Reference documentation for the Azure Functions CLI and its predecessor, Azure Functions Core Tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `func azure functionapp` context contains the following commands:

+ [`func azure functionapp fetch-app-settings`](#func-azure-functionapp-fetch-app-settings)
+ [`func azure functionapp list-functions`](#func-azure-functionapp-list-functions)
+ [`func azure functionapp logstream`](#func-azure-functionapp-logstream)
+ [`func azure functionapp publish`](#func-azure-functionapp-publish)

All `func azure functionapp` commands support these options:

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--slot`** | Targets a specific named [deployment slot](<../../08_Deployment_and_Integration/functions_deployment_slots/_index.md>), if configured. |
| **`--access-token`** | Provides an access token, other than the default token, to use to perform authenticated actions in Azure.  |
| **`--access-token-stdin`** | Reads a specific access token from standard input. Use this option when reading the token directly from a previous command like [`az account get-access-token`](https://learn.microsoft.com/en-us/cli/azure/account#az-account-get-access-token). |
| **`--management-url`** | Sets the management URL for the Azure cloud, which defaults to `https://management.azure.com`. Use this option when your function app runs in a sovereign cloud.  |
| **`--subscription`** | Sets the default Azure subscription.  |

## `func azure functionapp fetch-app-settings`

Gets settings from a specific function app.

```command
func azure functionapp fetch-app-settings <APP_NAME> 
```

For more information, see [Download application settings](<../../04_Languages_and_Development/functions_run_local/10_Work_with_app_settings_locally.md#download-application-settings>).

The command downloads settings into the *local.settings.json* file for the project. On-screen values are masked for security. You can protect settings in the *local.settings.json* file by [enabling local encryption](<../../04_Languages_and_Development/functions_run_local/10_Work_with_app_settings_locally.md#encrypt-the-local-settings-file>).

## `func azure functionapp list-functions`

Lists the functions in the specified function app.

```command
func azure functionapp list-functions <APP_NAME>
```

The `func azure functionapp list-functions` command supports this option:

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--show-keys`** | Include function-level access key values in the returned function endpoint URLs. |
