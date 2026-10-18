---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_go/06_Deployment"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-go"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Go developer reference - Deployment

[← Run local](<05_Run_local.md>) · [overview ↑](<_index.md>) · section 6/6 of [Azure Functions Go developer reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Understand how to develop Go function apps for Azure Functions using the Go worker SDK.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-go](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-go); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Compilation and packaging

Azure Functions Core Tools version `4.12` or later handles Go builds for the common local and Azure deployment flows:

- `func start` builds your project as *bin/app* for your local operating system before starting the local Functions host.
- `func azure functionapp publish` builds, packages, and deploys your project to an existing function app in Azure.
- `func pack` builds your project as *bin/app* for Linux x64 and creates a deployable .zip package.

When packaging for Azure, the generated .zip file contains the files needed by the Linux Functions host. The compiled binary is stored as *bin/app* in your local project, but Core Tools places it at the root of the deployment package as *app*.

If you use `func pack --no-build`, you must build the Linux x64 binary before packaging:

```console
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o bin/app .
```

### Deploy with Core Tools

Use `func azure functionapp publish` to deploy your Go project to an existing function app in Azure:

```console
func azure functionapp publish <APP_NAME>
```

Replace `<APP_NAME>` with the name of your function app.

### Deploy a zip package

Use `func pack` when you need to create a deployment package separately from publishing:

1. Create a deployable zip artifact:

    ```console
    func pack
    ```

1. Deploy the package by using the Azure CLI:

    ```azurecli
    az functionapp deployment source config-zip --resource-group <RESOURCE_GROUP> --name <APP_NAME> --src <ZIP_FILE_PATH>
    ```

The package produced by `func pack` is ready to run in Azure, so don't request a remote build when you deploy it.

## Docker support

You can run Go code projects in containers. Initialize a project with Docker support:

```console
func init --worker-runtime go --docker
```

The command generates a `Dockerfile` along with the standard project files.

## Telemetry and observability

The Azure Functions Go worker supports structured logging and OpenTelemetry-based observability. Use context-aware methods from the standard `log/slog` package, such as `slog.InfoContext`, to correlate logs with the current function invocation. To enable OpenTelemetry, configure the Functions host and register the Go worker OpenTelemetry middleware in your app. For setup instructions, see [Use OpenTelemetry with Azure Functions](<../../07_Security_Monitoring_and_Troubleshooting/opentelemetry_howto/_index.md>).

## Known limitations (preview)

During the public preview, the following limitations apply:

- `func new` isn't supported. Add functions by editing `main.go` directly.
- Durable Functions isn't supported for Go during the public preview.
- Go function apps run on Linux only in Azure.
- Only the triggers listed in [Triggers](#triggers) are supported during the preview.
- Go packaging in Core Tools currently targets Linux x64 apps.

## Next steps

- [Create your first Go function](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>)
- [Azure Functions triggers and bindings](<../../05_Triggers_and_Bindings/functions_triggers_bindings/_index.md>)
- [Use OpenTelemetry with Azure Functions](<../../07_Security_Monitoring_and_Troubleshooting/opentelemetry_howto/_index.md>)
- [Azure Functions Go worker samples](https://github.com/Azure/azure-functions-golang-worker/tree/main/samples)
- [Azure Functions developer guide](<../functions_reference/_index.md>)
