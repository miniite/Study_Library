---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/aspire_integration/05_Considerations_and_best_practices"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/aspire-integration"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions with Aspire - Considerations and best practices

[← Hosting the application](<04_Hosting_the_application.md>) · [overview ↑](<_index.md>) · section 5/5 of [Azure Functions with Aspire](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to use Azure Functions with Aspire, which simplifies authoring of distributed applications in the cloud.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/aspire-integration](https://learn.microsoft.com/en-us/azure/azure-functions/aspire-integration); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Consider the following points when you're evaluating the integration of Azure Functions with Aspire:

- Trigger and binding configuration through Aspire is currently limited to specific integrations. For details, see [Connection configuration with Aspire](#connection-configuration-with-aspire) in this article.

- Your function project's `Program.cs` file should use the `IHostApplicationBuilder` version of [host instance startup](<../dotnet_isolated_process_guide/05_Start_up_and_configuration.md#start-up-and-configuration>). By using `IHostApplicationBuilder`, you can call `builder.AddServiceDefaults()` to add [Aspire Service Defaults](https://aspire.dev/get-started/csharp-service-defaults/) to your Functions project.

- Aspire uses OpenTelemetry for monitoring. You can configure Aspire to export data to Azure Monitor through the service defaults project.

  In many other Azure Functions contexts, you might include direct integration with Application Insights by registering the worker service. Don't register a second, direct Application Insights pipeline when you're using Aspire Service Defaults.

- For Functions projects enlisted into an Aspire orchestration, the AppHost should provide most application configuration. You can use `local.settings.json` to run the Functions project independently with `func start`. When Aspire runs the project, Aspire-injected environment variables override values with the same names in `local.settings.json`.

- Avoid starting a second Azure Storage emulator for connections that the AppHost manages. Competing emulator instances can cause port and storage conflicts.

For more information, see [Azure Functions runtime configuration](https://aspire.dev/integrations/cloud/azure/azure-functions/azure-functions-connect/) and [Aspire telemetry](https://aspire.dev/fundamentals/telemetry/).

[host-storage-identity]: ./manage-connections.md?pivots=functions-auth-identity&tabs=host#define-connections

[Microsoft.Azure.Functions.Worker]: https://www.nuget.org/packages/Microsoft.Azure.Functions.Worker/
[Microsoft.Azure.Functions.Worker.Sdk]: https://www.nuget.org/packages/Microsoft.Azure.Functions.Worker.Sdk/
[Microsoft.Azure.Functions.Worker.Extensions.Http.AspNetCore]: https://www.nuget.org/packages/Microsoft.Azure.Functions.Worker.Extensions.Http.AspNetCore/

[Aspire.Hosting.Azure.Functions]: https://www.nuget.org/packages/Aspire.Hosting.Azure.Functions
[Aspire.Hosting.Azure.AppService]: https://www.nuget.org/packages/Aspire.Hosting.Azure.AppService

[Storage Account Contributor]: ../role-based-access-control/built-in-roles.md#storage-account-contributor
[Storage Blob Data Owner]: ../role-based-access-control/built-in-roles.md#storage-blob-data-owner
[Storage Blob Data Contributor]: ../role-based-access-control/built-in-roles.md#storage-blob-data-contributor
[Storage Queue Data Contributor]: ../role-based-access-control/built-in-roles.md#storage-queue-data-contributor
[Storage Table Data Contributor]: ../role-based-access-control/built-in-roles.md#storage-table-data-contributor
[Azure Event Hubs Data Owner]: ../role-based-access-control/built-in-roles.md#azure-event-hubs-data-owner
[Azure Service Bus Data Owner]: ../role-based-access-control/built-in-roles.md#azure-service-bus-data-owner
