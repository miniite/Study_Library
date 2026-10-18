---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_create_vnet/05_Deploy_a_Service_Bus_trigger_and_H"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-vnet"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Integrate Azure Functions with an Azure virtual network by using private endpoints - Deploy a Service Bus trigger and HTTP trigger

[← Configure your function app settings](<04_Configure_your_function_app_settin.md>) · [overview ↑](<_index.md>) · section 5/5 of [Tutorial: Integrate Azure Functions with an Azure virtual network by using private endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - This tutorial shows you how to connect a function to an Azure virtual network and lock it down by using private endpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-vnet](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-vnet); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Important**
> Because public access is disabled, the SCM deployment site isn't reachable. You must temporarily re-enable public access so that Deployment Center can deploy your code. For production workloads, deploy from a [self-hosted](https://learn.microsoft.com/en-us/azure/devops/pipelines/agents/docker) agent deployed into a subnet on the virtual network, or connect your development machine by using a [point-to-site VPN](https://learn.microsoft.com/en-us/azure/azure-functions/../vpn-gateway/point-to-site-about). For more information, see [Secured virtual networks](<../../08_Deployment_and_Integration/functions_deployment_technologies/03_Key_concepts.md#secured-virtual-networks>).

1. In your function app, in the menu under **Settings**, select **Networking**. Set **Public network access** to **Enabled from select virtual networks and IP addresses**, and then select **Save**.

1. In GitHub, go to the following sample repository. It contains a function app and two functions, an HTTP trigger, and a Service Bus queue trigger.

    <https://github.com/Azure-Samples/functions-vnet-tutorial>

1. At the top of the page, select **Fork** to create a fork of this repository in your own GitHub account or organization.

1. In your function app, in the menu under **Deployment**, select **Deployment Center**. Then select **Settings**.

1. On the **Settings** tab, use the deployment settings shown in the following table.

    | Setting | Suggested value | Description |
    | ------------ | ---------------- | ---------------- |
    | **Source** | GitHub | You should have created a GitHub repository for the sample code in step 2. |
    | **Organization** | myOrganization | The organization your repo is checked into. It's usually your account. |
    | **Repository** | functions-vnet-tutorial | The repository forked [from here](https://github.com/Azure-Samples/functions-vnet-tutorial). |
    | **Branch** | main | The main branch of the repository you created. |
    | **Runtime stack** | .NET | The sample code is in C#. |
    | **Version** | .NET 8 Isolated | The runtime version. |

1. Select **Save**.

    ![Screenshot of how to deploy Azure Functions code through the portal.](<../../_media/12_deploy_portal_6d7f54.png>)

1. Your initial deployment might take a few minutes. When your app is successfully deployed, on the **Logs** tab, you see a **Success (Active)** status message. If necessary, refresh the page.

1. Now that deployment is complete, re-secure your app. In your function app, go to **Settings** > **Networking** and set **Public network access** back to **Disabled**. Select **Save**.

Congratulations! You successfully deployed your sample function app.

### Test your locked-down function app

Because the function app has public access disabled, you can't invoke the HTTP trigger endpoint from the public internet. Instead, you verify the Service Bus queue trigger by sending a message and monitoring the function execution in Application Insights.

1. In your function app, in the menu under **Monitoring**, select **Application Insights**. Choose **Apply**, and then select **View Application Insights data**.

    ![Screenshot of how to view application insights for a function app.](<../../_media/16_app_insights_dc842a.png>)

1. In the menu under **Investigate**, select **Live metrics**.

1. Open a new tab. In your Service Bus, in the menu under **Entities**, select **Queues**.

1. Select your queue.

1. In the menu, select **Service Bus Explorer**. Select **Send messages**, and for **Content Type** choose **Text/Plain**. Then enter a message.

1. Select **Send** to send the message.

    ![Screenshot of how to send Service Bus messages by using the portal.](<../../_media/17_send_service_bus_message_1ea804.png>)

1. On the **Live metrics** tab, you should see that your Service Bus queue trigger fired. If it hasn't, resend the message from **Service Bus Explorer**.

    ![Screenshot of how to view messages by using live metrics for function apps.](<../../_media/18_hello_world_1ea258.png>)

Congratulations! You successfully tested your function app setup with private endpoints.

## Understand private DNS zones

You used a private endpoint to connect to Azure resources. You're connecting to a private IP address instead of the public endpoint. Existing Azure services are configured to use an existing DNS to connect to the public endpoint. You must override the DNS configuration to connect to the private endpoint.

A private DNS zone is created for each Azure resource that was configured with a private endpoint. A DNS record is created for each private IP address associated with the private endpoint.

The following DNS zones were created in this tutorial:

- privatelink.file.core.windows.net
- privatelink.blob.core.windows.net
- privatelink.servicebus.windows.net
- privatelink.azurewebsites.net

## Clean up resources

In the preceding steps, you created Azure resources in a resource group. If you don't expect to need these resources in the future, you can delete them by deleting the resource group:

1. From the Azure portal menu or home page, select **Resource groups** > **myResourceGroup**.

1. On the **myResourceGroup** pane, make sure that the listed resources are the ones you want to delete.

1. Select **Delete resource group**. Type **myResourceGroup** in the text box to confirm, and then select **Delete**.

## Next steps

In this tutorial, you created a Premium function app, storage account, and Service Bus. You secured all of these resources behind private endpoints.

Use the following links to learn more Azure Functions networking options and private endpoints:

- [How to configure Azure Functions with a virtual network](<../../06_Hosting_Scale_and_Networking/configure_networking_how_to/_index.md>)
- [Networking options in Azure Functions](<../../06_Hosting_Scale_and_Networking/functions_networking_options/_index.md>)
- [Azure Functions Premium plan](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>)
- [Service Bus private endpoints](https://learn.microsoft.com/en-us/azure/azure-functions/../service-bus-messaging/private-link-service)
- [Azure Storage private endpoints](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/common/storage-private-endpoints)
