---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_managed_virtual_network_on_premise_s/07_Create_a_Private_Endpoint_to_Priva"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-on-premise-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: How to access on-premises SQL Server from Data Factory Managed Virtual Network using Private Endpoint - Create a Private Endpoint to Private Link Service

[← Creating Forwarding Rule to Endpoint](<06_Creating_Forwarding_Rule_to_Endpoi.md>) · [Create a linked service and test the connection →](<08_Create_a_linked_service_and_test_t.md>) · section 7/8 of [Tutorial: How to access on-premises SQL Server from Data Factory Managed Virtual Network using Private Endpoint](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - This tutorial provides steps for using the Azure portal to set up Private Link Service and access on-premises SQL Server from Managed Virtual Network (VNet) using Private Endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-on-premise-sql-server](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-on-premise-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Select All services in the left-hand menu, select All resources, and then select your 
data factory from the resources list.
2. Select **Author & Monitor** to launch the Data Factory UI in a separate tab.
3. Go to the **Manage** tab and then go to the **Managed private endpoints** section.
4. Select + **New** under **Managed private endpoints**.
5. Select the **Private Link Service** tile from the list and select **Continue**.
6. Enter the name of private endpoint and select **myPrivateLinkService** in private link service list.
7. Add the `<FQDN>` of your target on-premises SQL Server.

    ![Screenshot that shows the private endpoint settings.](<../../_media/private_endpoint_6_07be74.png>)

   > **Note**
   > When deploying your SQL Server on a virtual machine within a virtual network, it's essential to enhance your FQDN by appending **privatelink**. Otherwise, it will be conflicted with other records in the DNS setting. For example, you can modify the SQL Server's FQDN from **sqlserver.westus.cloudapp.azure.net** to **sqlserver.privatelink.westus.cloudapp.azure.net**.

   > **Note**
   > Currently ApplicationIntent and MultiSubnetFailover aren't supported in SQL connection properties.

8. Create private endpoint.
