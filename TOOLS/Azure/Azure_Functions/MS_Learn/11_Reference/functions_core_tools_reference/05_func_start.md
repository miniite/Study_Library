---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_core_tools_reference/05_func_start"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions local runtime and tools reference - `func start`

[← `func run` (v1 only)](<04_func_run_v1_only.md>) · [`func run` →](<06_func_run.md>) · section 5/24 of [Azure Functions local runtime and tools reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/24)** - Reference documentation for the Azure Functions CLI and its predecessor, Azure Functions Core Tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Starts the local runtime host and loads the function project in the current folder. 

The specific command depends on the [runtime version](<../../06_Hosting_Scale_and_Networking/functions_versions/_index.md>).   

**v4**

```command
func start
```

The `func start` command supports these options:

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--cert`** | The path to a .pfx file that contains a private key. Only supported with `--useHttps`. |
| **`--cors`** | A comma-separated list of CORS origins, with no spaces. |
| **`--cors-credentials`** | Allows cross-origin authenticated requests that use cookies and the Authentication header. |
| **`--dotnet-isolated-debug`** | When set to `true`, pauses the .NET worker process until a debugger is attached from the .NET isolated project being debugged. |
| **`--enable-json-output`** | Emits console logs as JSON when possible. |
| **`--enableAuth`** | Enables the full authentication handling pipeline with authorization requirements. |
| **`--functions`** | A space-separated list of functions to load. |
| **`--json-output-file`** | If provided, a path to the file used to write the output when using `--enable-json-output`. |
| **`--language-worker`** | Arguments to configure the language worker. For example, you can enable debugging for language worker by providing [debug port and other required arguments](https://github.com/Azure/azure-functions-core-tools/wiki/Enable-Debugging-for-language-workers). |
| **`--no-build`** | Don't build the current project before running. For .NET class projects only. Default is `false`.  |
| **`--password`** | Either the password or a file that contains the password for a .pfx file. Only used with `--cert`. |
| **`--port`**, **`-p`** | The local port to listen on. Default value: 7071. |
| **`--runtime`** | Sets which version of the host to start. Allowed values are: `inproc6`, `inproc8`, and `default` (which runs the out-of-process host). |
| **`--timeout`**, **`-t`** | The timeout for the Functions host to start, in seconds. Default: 20 seconds. |
| **`--useHttps`** | Bind to `https://localhost:{port}` rather than to `http://localhost:{port}`. By default, this option creates a trusted certificate on your computer.|
| **`--user-log-level`** | Sets the minimum log level for user logs. Valid values are: `Trace`, `Debug`, `Information`, `Warning`, `Error`, `Critical`, and `None`. This setting doesn't affect system logs. For .NET isolated projects, also set the minimum level in `Program.cs` by using `builder.Logging.SetMinimumLevel(LogLevel.Debug)` for this option to take effect. |
| **`--address`** | Local IP address to bind to. Default: ... |

With the project running, [verify individual function endpoints](<../../04_Languages_and_Development/functions_run_local/06_Run_a_local_function.md#run-a-local-function>).

**v1**

```command
func host start
```

The `func host start` command supports these options:

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--cors`** | A comma-separated list of CORS origins, with no spaces. |
| **`--port`** | The local port to listen on. Default value: 7071. |
| **`--pause-on-error`** | Pauses for more input before exiting the process. Use this option only when launching Core Tools from an integrated development environment (IDE). |
| **`--script-root`** | Specifies the path to the root of the function app to run or deploy. Use this option for compiled projects that generate project files into a subfolder. For example, when you build a C# class library project, the `host.json`, `local.settings.json`, and `function.json` files are generated in a *root* subfolder with a path like `MyProject/bin/Debug/netstandard2.0`. In this case, set the prefix as `--script-root MyProject/bin/Debug/netstandard2.0`. This path is the root of the function app when running in Azure. |
| **`--timeout`** | The timeout for the Functions host to start, in seconds. Default: 20 seconds.|
| **`--useHttps`** | Bind to `https://localhost:{port}` rather than to `http://localhost:{port}`. By default, this option creates a trusted certificate on your computer.|

In version 1, also use the [`func run`](#func-run) command to run a specific function and pass test data to it. 

---
