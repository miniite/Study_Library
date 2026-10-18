---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_go/02_Project_structure"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-go"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Go developer reference - Project structure

[← Getting started + Programming model](<01_Getting_started_Programming_model.md>) · [Triggers →](<03_Triggers.md>) · section 2/6 of [Azure Functions Go developer reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Understand how to develop Go function apps for Azure Functions using the Go worker SDK.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-go](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-go); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A Go code project for Azure Functions is a standard Go module. When you run `func init --worker-runtime go`, the following files are generated:

```
my-function-app/
├── host.json              # Host configuration
├── local.settings.json    # Local settings (connection strings, app settings)
├── go.mod                 # Go module file
├── go.sum                 # Go module checksums
└── main.go                # Entry point with function registrations
```

### host.json

The `host.json` file contains host-level configuration options. For more information, see the [host.json reference](<../../11_Reference/functions_host_json/_index.md>).

### local.settings.json

The `local.settings.json` file stores app settings and connection strings used during local development. This file isn't published to Azure. For more information, see [Local settings file](<../functions_develop_local/03_Local_project_files.md#local-settings-file>).
