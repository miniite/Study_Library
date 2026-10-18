---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/flex_consumption_how_to/18_View_currently_supported_regions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage function apps in the Flex Consumption plan - View currently supported regions

[← Configure site-scoped certificates](<17_Configure_site_scoped_certificates.md>) · [Monitor your app in Azure →](<19_Monitor_your_app_in_Azure.md>) · section 18/19 of [Create and manage function apps in the Flex Consumption plan](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 18/19)** - Learn how to create function apps hosted in the Flex Consumption plan in Azure Functions and how to modify specific settings for an existing function app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To view the list of regions that currently support Flex Consumption plans, see:

1. If you haven't done so already, sign in to Azure:

    ```azurecli
    az login
    ```

    The [`az login`](https://learn.microsoft.com/en-us/cli/azure/reference-index#az-login) command signs you into your Azure account.

2. Use the `az functionapp list-flexconsumption-locations` command to review the list of regions that currently support Flex Consumption in alphabetical order. 

    ```azurecli-interactive
    az functionapp list-flexconsumption-locations --query "sort_by(@, &name)[].{Region:name}" -o table
    ```

When you create an app in the [Azure portal](<02_Create_a_Flex_Consumption_app.md#create-a-flex-consumption-app>) or by using [Visual Studio Code](<02_Create_a_Flex_Consumption_app.md#create-a-flex-consumption-app>), the region list excludes currently unsupported regions.
