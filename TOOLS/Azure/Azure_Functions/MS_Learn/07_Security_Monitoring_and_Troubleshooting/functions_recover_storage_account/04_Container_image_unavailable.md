---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/functions_recover_storage_account/04_Container_image_unavailable"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-recover-storage-account"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot error: "Azure Functions Runtime is unreachable" - Container image unavailable

[← App is behind a firewall](<03_App_is_behind_a_firewall.md>) · [overview ↑](<_index.md>) · section 4/4 of [Troubleshoot error: "Azure Functions Runtime is unreachable"](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to troubleshoot an invalid storage account. It describes various causes for a specific runtime error.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-recover-storage-account](https://learn.microsoft.com/en-us/azure/azure-functions/functions-recover-storage-account); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Errors can occur when the container image being referenced is unavailable or fails to start correctly. Check for any logged errors that indicate that the container is unable to start successfully.

You need to correct any errors that prevent the container from starting for the function app run correctly.

When the container image can't be found, you see a `manifest unknown` error in the Docker logs. In this case, you can use the Azure CLI commands documented at [How to target Azure Functions runtime versions](<../../06_Hosting_Scale_and_Networking/set_runtime_version/_index.md>) to change the container image being referenced. If you've deployed a [custom container image](<../../08_Deployment_and_Integration/functions_how_to_custom_container/_index.md>), you need to fix the image and redeploy the updated version to the referenced registry.

## App container has conflicting ports

Your function app might be in an unresponsive state due to conflicting port assignment upon startup. This situation can happen in the following cases:

- Your container has separate services running where one or more services are tying to bind to the same port as the function app.
- You added an Azure Hybrid Connection that shares the same port value as the function app.

By default, the container in which your function app runs uses port `:80`. When other services in the same container are also trying to using port `:80`, the function app can fail to start. If your logs show port conflicts, change the default ports.

## Host ID collision

Starting with version 3.x of the Functions runtime, [host ID collision](<../storage_considerations/06_Host_ID_considerations.md#host-id-considerations>) are detected and logged as a warning. In version 4.x, an error is logged and the host is stopped. If the runtime can't start for your function app, [review the logs](<../analyze_telemetry_data/_index.md>). If there's a warning or an error about host ID collisions, follow the mitigation steps in [Host ID considerations](<../storage_considerations/06_Host_ID_considerations.md#host-id-considerations>).

## Read-only app settings

Changing any *read-only* [App Service application settings](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/reference-app-settings#app-environment) can put your function app into an unreachable state.

## ASP.NET authentication overrides

*Applies only to C# apps running [in-process with the Functions host](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>).*

Configuring ASP.NET authentication in a Functions startup class can override services that are required for the Azure portal to communicate with the host. This includes, but isn't limited to, any calls to `AddAuthentication()`. If the host's authentication services are overridden and the portal can't communicate with the host, it considers the app unreachable. This issue might result in errors such as: `No authentication handler is registered for the scheme 'ArmToken'.`

## Next steps

Learn about monitoring your function apps:
> [!div class="nextstepaction"]
> [Monitor Azure Functions](<../functions_monitoring/_index.md>)
