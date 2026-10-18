---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_go/05_Run_local"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-go"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Go developer reference - Run local

[← HTTP triggers](<04_HTTP_triggers.md>) · [Deployment →](<06_Deployment.md>) · section 5/6 of [Azure Functions Go developer reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Understand how to develop Go function apps for Azure Functions using the Go worker SDK.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-go](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-go); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use Azure Functions Core Tools to run your project locally:

```console
func start
```

Core Tools automatically:
1. Detects `FUNCTIONS_WORKER_RUNTIME = "native"` from `local.settings.json`.
2. Resolves the native worker runtime to Go when a `go.mod` file is present.
3. Runs `go build -o bin/app .` to compile your project for your local operating system.
4. Starts the Azure Functions host, which communicates with the compiled binary over gRPC.
5. Displays your function endpoints (for example, `http://localhost:7071/api/hello`).

Use `local.settings.json` to configure environment variables for local development:

```json
{
    "IsEncrypted": false,
    "Values": {
        "AzureWebJobsStorage": "",
        "FUNCTIONS_WORKER_RUNTIME": "native"
    }
}
```

The generated `AzureWebJobsStorage` value is empty for Go projects. Set it to a storage account connection string or `UseDevelopmentStorage=true` when you use triggers that require host storage during local development.
