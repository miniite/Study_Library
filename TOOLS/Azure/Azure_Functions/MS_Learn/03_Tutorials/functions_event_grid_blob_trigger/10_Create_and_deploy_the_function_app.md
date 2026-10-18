---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_event_grid_blob_trigger/10_Create_and_deploy_the_function_app"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Trigger Azure Functions on blob containers by using an event subscription - Create and deploy the function app

[← Update application settings](<09_Update_application_settings.md>) · [Build the endpoint URL →](<11_Build_the_endpoint_URL.md>) · section 10/14 of [Tutorial: Trigger Azure Functions on blob containers by using an event subscription](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/14)** - This tutorial shows how to create a low-latency, event-driven trigger on an Azure Blob Storage container using an Event Grid event subscription.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the Azure CLI to create the Go function app in the Flex Consumption plan. The Azure Functions extension for Visual Studio Code doesn't currently create Go function apps in Azure.

1. If you haven't done so already, sign in to Azure:

    ```azurecli
    az login
    ```

1. Create the function app by using the resource group and storage account you created earlier:

    ```azurecli
    az functionapp create --resource-group <RESOURCE_GROUP> --name <APP_NAME> --storage-account <STORAGE_NAME> --flexconsumption-location <REGION> --runtime go --runtime-version 1.0 --functions-version 4
    ```

    Replace `<RESOURCE_GROUP>` with the name of your resource group, `<APP_NAME>` with a globally unique function app name, `<STORAGE_NAME>` with the name of your storage account, and `<REGION>` with its region.

1. Disable HTTP/2 on the function app, which is required during the Go public preview:

    ```azurecli
    az resource update --resource-group <RESOURCE_GROUP> --resource-type Microsoft.Web/sites --name <APP_NAME> --set properties.siteConfig.http20Enabled=false
    ```

1. From the root folder of your local project, deploy the function code:

    ```console
    func azure functionapp publish <APP_NAME>
    ```
