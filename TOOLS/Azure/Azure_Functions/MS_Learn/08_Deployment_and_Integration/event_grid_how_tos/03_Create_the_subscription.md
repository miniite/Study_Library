---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/event_grid_how_tos/03_Create_the_subscription"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/event-grid-how-tos"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to work with Event Grid triggers and bindings in Azure Functions - Create the subscription

[← Obtain the system key](<02_Obtain_the_system_key.md>) · [Local testing with viewer web app →](<04_Local_testing_with_viewer_web_app.md>) · section 3/6 of [How to work with Event Grid triggers and bindings in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Contains various procedures for integrating Azure Event Grid and Azure Functions using triggers and bindings.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/event-grid-how-tos](https://learn.microsoft.com/en-us/azure/azure-functions/event-grid-how-tos); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can create an event subscription either from the [Azure portal](https://portal.azure.com) or by using the Azure CLI. 

**Portal**

For functions that you develop in the Azure portal with the Event Grid trigger, select **Integration** then choose the **Event Grid Trigger** and select **Create Event Grid subscription**.

![Screenshot of connecting to a new event subscription to trigger in the portal.](<../../_media/portal_sub_create_f5242c.png>)

When you select this link, the portal opens the **Create Event Subscription** page with the current trigger endpoint already defined.

![Screenshot of creating an event subscription with the function endpoint already defined.](<../../_media/endpoint_url_10ca09.png>)

For more information about how to create subscriptions by using the Azure portal, see [Create custom event - Azure portal](https://learn.microsoft.com/en-us/azure/azure-functions/../event-grid/custom-event-quickstart-portal) in the Event Grid documentation.

**Azure CLI**

To create a subscription by using [the Azure CLI](https://learn.microsoft.com/en-us/cli/azure/get-started-with-azure-cli), use the [`az eventgrid event-subscription create`](https://learn.microsoft.com/en-us/cli/azure/eventgrid/event-subscription#az-eventgrid-event-subscription-create) command. The examples are written to run in [Azure Cloud Shell](https://learn.microsoft.com/en-us/azure/azure-functions/../cloud-shell/overview). You need to modify the examples to run from a Windows command prompt.

This example creates a subscription to a blob storage account, with a placeholder for the [system key](#obtain-the-system-key):

```azurecli-interactive
az eventgrid resource event-subscription create -g myResourceGroup \
    --provider-namespace Microsoft.Storage --resource-type storageAccounts \
    --resource-name myblobstorage12345 --name myFuncSub \
    --included-event-types Microsoft.Storage.BlobCreated \
    --subject-begins-with /blobServices/default/containers/images/blobs/ \
    --endpoint https://mystoragetriggeredfunction.azurewebsites.net/runtime/webhooks/eventgrid?functionName=imageresizefunc&code=<key>
```

---

For more information about how to create a subscription, see [the blob storage quickstart](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/blobs/storage-blob-event-quickstart#subscribe-to-your-storage-account) or the other Event Grid quickstarts.
