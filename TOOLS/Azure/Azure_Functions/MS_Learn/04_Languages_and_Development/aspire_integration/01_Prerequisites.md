---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/aspire_integration/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/aspire-integration"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions with Aspire - Prerequisites

[← overview](<_index.md>) · [Solution structure →](<02_Solution_structure.md>) · section 1/5 of [Azure Functions with Aspire](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to use Azure Functions with Aspire, which simplifies authoring of distributed applications in the cloud.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/aspire-integration](https://learn.microsoft.com/en-us/azure/azure-functions/aspire-integration); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Set up your development environment for using Azure Functions with Aspire:

- [Install the Aspire prerequisites](https://aspire.dev/get-started/prerequisites/), including the .NET SDK required by your AppHost.
- [Install the Aspire CLI](https://aspire.dev/get-started/install-cli/).
- Install the Aspire Azure Functions hosting integration from the AppHost directory.

  ```bash
  aspire add Aspire.Hosting.Azure.Functions
  ```

- Install the [Azure Functions Core Tools](<../functions_run_local/_index.md>).

If you use Visual Studio, install the latest Visual Studio and Azure Functions tooling updates:
  1. Go to **Tools** > **Options**.
  1. Under **Projects and Solutions**, select **Azure Functions**.
  1. Select **Check for updates** and install updates as prompted.

For more information about the integration package and supported AppHost APIs, see [Set up Azure Functions in the AppHost](https://aspire.dev/integrations/cloud/azure/azure-functions/azure-functions-host/).
