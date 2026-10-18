---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/load_azure_sql_data_warehouse/02_Load_data_into_Azure_Synapse_Analy"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/load-azure-sql-data-warehouse"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Load data into Azure Synapse Analytics using Azure Data Factory or a Synapse pipeline - Load data into Azure Synapse Analytics

[← Prerequisites](<01_Prerequisites.md>) · [overview ↑](<_index.md>) · section 2/2 of [Load data into Azure Synapse Analytics using Azure Data Factory or a Synapse pipeline](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Use Azure Data Factory or an Azure Synapse pipeline to copy data into Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/load-azure-sql-data-warehouse](https://learn.microsoft.com/en-us/azure/data-factory/load-azure-sql-data-warehouse); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. In the home page of Azure Data Factory or Azure Synapse workspace, select the **Ingest** tile to launch the Copy Data tool.  Then choose the **Built-in copy task**.

2. In the **Properties** page,  choose **Built-in copy task** under **Task type**, then select **Next**.

    ![Properties page](<../../_media/copy_data_tool_properties_page_cec482.png>)

3. In the **Source data store** page, complete the following steps:
    >**Tip**
    >In this tutorial, you use *SQL authentication* as the authentication type for your source data store, but you can choose other supported authentication methods:*Service Principal* and *Managed Identity* if needed. Refer to corresponding sections in [this article](<../../05_Connectors_and_Data_Movement/connector_azure_sql_database/03_Linked_service_properties.md#linked-service-properties>) for details.
    >To store secrets for data stores securely, it's also recommended to use an Azure Key Vault. Refer to [this article](<../../12_Security/store_credentials_in_key_vault.md>) for detailed illustrations.

    1. Select **+ New connection**.

    1. Select **Azure SQL Database** from the gallery, and select **Continue**. You can type "SQL" in the search box to filter the connectors.

        ![Select Azure SQL DB](<../../_media/select_azure_sql_db_source_ad5c5e.png>)
    
    1. In the **New connection (Azure SQL Database)** page, select your server name and DB name from the dropdown list, and specify the username and password. Select **Test connection** to validate the settings, then select **Create**.

        ![Configure Azure SQL DB](<../../_media/configure_azure_sql_db_a8bca0.png>)
    
    1. In the **Source data store** page, select the newly created connection as source in the **Connection** section.

    1. In the **Source tables** section, enter **SalesLT** to filter the tables. Choose the **(Select all)** box to use all of the tables for the copy, and then select **Next**.

    ![Screenshot showing the configuration of 'Source data store' page.](<../../_media/source_data_store_page_3ec7f0.png>)

4. In the **Apply filter** page, specify your settings or select **Next**. You can preview data and view the schema of the input data by selecting **Preview data** button on this page. 

    ![ Screenshot showing the 'Apply filter' page.](<../../_media/apply_filter_c89824.png>)

5. In the **Destination data store** page, complete the following steps:
    >**Tip**
    >In this tutorial, you use *SQL authentication* as the authentication type for your destination data store, but you can choose other supported authentication methods:*Service Principal* and *Managed Identity* if needed. Refer to corresponding sections in [this article](<../../05_Connectors_and_Data_Movement/connector_azure_sql_data_warehouse/04_Linked_service_properties.md#linked-service-properties>) for details.
    >To store secrets for data stores securely, it's also recommended to use an Azure Key Vault. Refer to [this article](<../../12_Security/store_credentials_in_key_vault.md>) for detailed illustrations.

    1. Select **+ New connection** to add a connection.

    1. Select **Azure Synapse Analytics** from the gallery, and select **Continue**.

        ![Select Azure Synapse Analytics](<../../_media/select_azure_sql_dw_sink_c9efa7.png>)

    1. In the **New connection (Azure Synapse Analytics)** page, select your server name and DB name from the dropdown list, and specify the username and password. Select **Test connection** to validate the settings, then select **Create**.

        ![Configure Azure Synapse Analytics](<../../_media/configure_azure_sql_dw_d6f74b.png>)

    1. In the **Destination data store** page, select the newly created connection as sink in the **Connection** section.

6. In the **Table mapping** section, review the content and select **Next**. An intelligent table mapping displays. The source tables are mapped to the destination tables based on the table names. If a source table doesn't exist in the destination, the service creates a destination table with the same name by default. You can also map a source table to an existing destination table.

   ![Screenshot showing the configuration of 'Destination data store' page.](<../../_media/destination_data_store_page_ac3b77.png>)

1. In the **Column mapping** page, review the content, and select **Next**. The intelligent table mapping is based on the column name. If you let the service automatically create the tables, data type conversion can occur when there are incompatibilities between the source and destination stores. If there's an unsupported data type conversion between the source and destination column, you see an error message next to the corresponding table.

    ![Column mapping page](<../../_media/schema_mapping_4dbc19.png>)

1. In the **Settings** page, complete the following steps:

    1. Specify **CopyFromSQLToSQLDW** for the **Task name** field.
    1. In **Staging settings** section, select **+ New** to new a staging storage. The storage is used for staging the data before it loads into Azure Synapse Analytics by using PolyBase. After the copy is complete, the interim data in Azure Blob Storage is automatically cleaned up.

    1. In the **New linked service** page, select your storage account, and select **Create** to deploy the linked service.

    1. Deselect the **Use type default** option, and then select **Next**.

    ![Configure PolyBase](<../../_media/configure_polybase_4fc92d.png>)

8. In the **Summary** page, review the settings, and select **Next**.

9. On the **Deployment page**, select **Monitor** to monitor the pipeline (task). 

    ![ Screenshot showing the deployment page.](<../../_media/deployment_complete_page_b0688b.png>)
 
10. Notice that the **Monitor** tab on the left is automatically selected. When the pipeline run completes successfully, select the **CopyFromSQLToSQLDW** link under the **Pipeline name** column to view activity run details or to rerun the pipeline.

    # [Azure Data Factory](#tab/data-factory)
    ![Monitor pipeline runs](<../../_media/pipeline_monitoring_14771a.png>)    

    # [Azure Synapse](#tab/synapse-analytics)
    ![Monitor pipeline runs](<../../_media/pipeline_monitoring_synapse_5cf80c.png>)   

--- 

12. To switch back to the pipeline runs view, select the **All pipeline runs** link at the top. Select **Refresh** to refresh the list.

    ![Monitor activity runs](<../../_media/activity_monitoring_fa2b23.png>)

1. To monitor the execution details for each copy activity, select the **Details** link (eyeglasses icon) under **Activity name** in the activity runs view. You can monitor details like the volume of data copied from the source to the sink, data throughput, execution steps with corresponding duration, and used configurations.

    ![Monitor activity run details first](<../../_media/monitor_activity_run_details_1_0a82d2.png>)

    ![Monitor activity run details second](<../../_media/monitor_activity_run_details_2_2bee9d.png>)

## Related content

Advance to the following article to learn about Azure Synapse Analytics support:

> [!div class="nextstepaction"]
>[Azure Synapse Analytics connector](<../../05_Connectors_and_Data_Movement/connector_azure_sql_data_warehouse/_index.md>)
