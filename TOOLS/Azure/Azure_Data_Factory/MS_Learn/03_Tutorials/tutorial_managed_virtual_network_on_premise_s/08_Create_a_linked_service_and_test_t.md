---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_managed_virtual_network_on_premise_s/08_Create_a_linked_service_and_test_t"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-on-premise-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: How to access on-premises SQL Server from Data Factory Managed Virtual Network using Private Endpoint - Create a linked service and test the connection

[← Create a Private Endpoint to Private Link Service](<07_Create_a_Private_Endpoint_to_Priva.md>) · [overview ↑](<_index.md>) · section 8/8 of [Tutorial: How to access on-premises SQL Server from Data Factory Managed Virtual Network using Private Endpoint](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - This tutorial provides steps for using the Azure portal to set up Private Link Service and access on-premises SQL Server from Managed Virtual Network (VNet) using Private Endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-on-premise-sql-server](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-on-premise-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Go to the **Manage** tab and then go to the **Linked services** section.
2. Select + **New** under **Linked Service**.
3. Select the **SQL Server** tile from the list and select **Continue**.    

    ![Screenshot that shows the linked service creation page.](<../../_media/linked_service_1_d6e963.png>)   

4. Enable **Interactive Authoring**.

    ![Screenshot that shows how to enable Interactive Authoring.](<../../_media/linked_service_2_7a91ac.png>)

5. Input the **FQDN** of your on-premises SQL Server, **user name, and **password**.
6. Then select **Test connection**.

    ![Screenshot that shows the SQL server linked service creation page.](<../../_media/linked_service_3_355774.png>)

    > **Note**
    > If you have more than one SQL Server and need to define multiple load balancer rules and IP table records with different ports, make sure you explicitly add the port name after the FQDN when you edit Linked Service. The NAT VM will handle the port translation. If it's not explicitly specified, the connection will always time out.

## Troubleshooting

Go to the backend server VM, confirm telnet the SQL Server works: **telnet **<**FQDN**>** 1433**.

## Related content

Advance to the following tutorial to learn about accessing Microsoft Azure SQL Managed Instance from Data Factory Managed VNet using Private Endpoint：

> [!div class="nextstepaction"]
> [Access SQL Managed Instance from Data Factory Managed VNet](<../tutorial_managed_virtual_network_sql_managed/_index.md>)
