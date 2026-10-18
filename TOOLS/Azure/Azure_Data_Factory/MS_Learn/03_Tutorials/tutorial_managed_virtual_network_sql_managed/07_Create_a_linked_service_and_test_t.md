---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_managed_virtual_network_sql_managed/07_Create_a_linked_service_and_test_t"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-sql-managed-instance"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: How to access SQL Managed Instance from Data Factory Managed VNET using Private Endpoint - Create a linked service and test the connection

[← Creating Forwarding Rule to Endpoint](<06_Creating_Forwarding_Rule_to_Endpoi.md>) · [overview ↑](<_index.md>) · section 7/7 of [Tutorial: How to access SQL Managed Instance from Data Factory Managed VNET using Private Endpoint](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - This tutorial provides steps for using the Azure portal to setup Private Link Service and access SQL Managed Instance from Managed VNET using Private Endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-sql-managed-instance](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-sql-managed-instance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Go to the **Manage** tab and then go to the **Managed private endpoints** section.
2. Select + **New** under **Linked Service**.
3. Select the **Azure SQL Database Managed Instance** tile from the list and select **Continue**.    

    ![Screenshot that shows the linked service creation page.](<../../_media/linked_service_mi_1_ad2946.png>)        

4. Enable **Interactive Authoring**.

    ![Screenshot that shows how to enable Interactive Authoring.](<../../_media/linked_service_mi_2_e9ce03.png>)
  
5. Input the **Host** of your SQL Managed Instance, **user name** and **password**.

    >[!Note]
    >Please input SQL Managed Instance host manually. Otherwise it’s not full qualified domain name in the selection list.

6. Then click **Test connection**.

    ![Screenshot that shows the SQL MI linked service creation page.](<../../_media/linked_service_mi_3_8e3b76.png>)

## Related content

Advance to the following tutorial to learn about accessing on premises SQL Server from Data Factory 
Managed VNET using Private Endpoint：

> [!div class="nextstepaction"]
> [Access on premises SQL Server from Data Factory Managed VNET](<../tutorial_managed_virtual_network_on_premise_s/_index.md>)
