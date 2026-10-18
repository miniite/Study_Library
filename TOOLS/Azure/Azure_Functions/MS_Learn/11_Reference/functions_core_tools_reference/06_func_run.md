---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_core_tools_reference/06_func_run"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions local runtime and tools reference - `func run`

[← `func start`](<05_func_start.md>) · [`func quickstart` →](<07_func_quickstart.md>) · section 6/24 of [Azure Functions local runtime and tools reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/24)** - Reference documentation for the Azure Functions CLI and its predecessor, Azure Functions Core Tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Starts the Functions host runtime and loads the project in the current folder.  

```command
func run [<PATH>] [options]
```

`func start` is preserved as a backward-compatible alias and accepts the same arguments and options.

The `func run` command supports these options:

| Option | Description |
| ----- | ----- |
| **`--port`**, **`-p`** | The local port to listen on. Default: `7071`. |
| **`--cors`** | A comma-separated list of CORS origins, with no spaces. |
| **`--cors-credentials`** | Allow cross-origin authenticated requests that use cookies and the `Authentication` header. |
| **`--functions`** | A space-separated list of functions to load. |
| **`--no-build`** | Don't build the project before running. |
| **`--enable-auth`** | Enable the full authentication-handling pipeline, including authorization requirements. |
| **`--host-version`**, **`-v`** | The host runtime version to use (for example, `4.1049.0`). |
| **`--profile`** | The Azure Functions profile to apply while resolving host, worker, and bundle versions. See [`func profile`](#func-profile). |
| **`--offline`** | Use only locally installed workloads and skip network installs. |
| **`--output`** | Output mode: `compact` (interactive TUI), `plain` (CI / non-TTY), or `json` (NDJSON for programmatic consumers and AI agents). Defaults to autodetect based on the terminal. |
| **`--no-tui`** | Alias for `--output=plain`. Disables the interactive TUI. |
| **`--log-file`** | Mirror all host events to the specified log file. |
| **`--no-azurite`** | Disable managed Azurite. The host starts without probing or starting a local emulator. |

When the project is running, call the function endpoints directly to verify behavior.

### Managed Azurite

When your project uses local storage (for example, `AzureWebJobsStorage=UseDevelopmentStorage=true`), `func run` automatically checks for a running Azurite emulator and starts one if it doesn't find one. The emulator stops when `func run` exits. Pass `--no-azurite` to opt out and manage Azurite yourself.

### Output modes

`func run` autoselects an output mode based on the terminal:

| Condition | Mode |
| ----- | ----- |
| Interactive terminal (TTY) | `compact` |
| Non-interactive stdout, redirected output, or `CI` environment variable set | `plain` |
| Explicit `--output=json` | `json` |

The CLI never autoselects `json`. If `compact` is requested but stdout isn't a TTY, the CLI downgrades to `plain` and writes a one-line notice to stderr. The `json` mode emits newline-delimited JSON (NDJSON), one object per line, with a `schema_version` of `1`.
