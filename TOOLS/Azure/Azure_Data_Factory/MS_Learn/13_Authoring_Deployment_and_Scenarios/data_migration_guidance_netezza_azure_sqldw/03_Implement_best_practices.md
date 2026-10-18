---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/data_migration_guidance_netezza_azure_sqldw/03_Implement_best_practices"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-migration-guidance-netezza-azure-sqldw"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Azure Data Factory to migrate data from an on-premises Netezza server to Azure - Implement best practices

[← Solution architecture](<02_Solution_architecture.md>) · [Related content →](<04_Related_content.md>) · section 3/4 of [Use Azure Data Factory to migrate data from an on-premises Netezza server to Azure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Use Azure Data Factory to migrate data from an on-premises Netezza server to Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-migration-guidance-netezza-azure-sqldw](https://learn.microsoft.com/en-us/azure/data-factory/data-migration-guidance-netezza-azure-sqldw); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Manage authentication and credentials 

- To authenticate to Netezza, you can use [ODBC authentication via connection string](<../../05_Connectors_and_Data_Movement/connector_netezza/04_Linked_service_properties.md#linked-service-properties>). 

- To authenticate to Azure Blob storage: 

   - We highly recommend using [managed identities for Azure resources](<../../05_Connectors_and_Data_Movement/connector_azure_blob_storage/_index.md>). Built on top of an automatically managed Azure Data Factory identity in Microsoft Entra ID, managed identities allows you to configure pipelines without having to supply credentials in the Linked Service definition.  

   - Alternatively, you can authenticate to Azure Blob storage by using [service principal](<../../05_Connectors_and_Data_Movement/connector_azure_blob_storage/_index.md>), a [shared access signature](<../../05_Connectors_and_Data_Movement/connector_azure_blob_storage/_index.md>), or a [storage account key](<../../05_Connectors_and_Data_Movement/connector_azure_blob_storage/_index.md>). 

- To authenticate to Azure Data Lake Storage Gen2: 

   - We highly recommend using [managed identities for Azure resources](<../../05_Connectors_and_Data_Movement/connector_azure_data_lake_storage/_index.md>).
   
   - You can also use [service principal](<../../05_Connectors_and_Data_Movement/connector_azure_data_lake_storage/_index.md>) or a [storage account key](<../../05_Connectors_and_Data_Movement/connector_azure_data_lake_storage/_index.md>). 

- To authenticate to Azure Synapse Analytics:

   - We highly recommend using [managed identities for Azure resources](<../../05_Connectors_and_Data_Movement/connector_azure_sql_data_warehouse/_index.md>).
   
   - You can also use [service principal](<../../05_Connectors_and_Data_Movement/connector_azure_sql_data_warehouse/04_Linked_service_properties.md#service-principal-authentication>) or [SQL authentication](<../../05_Connectors_and_Data_Movement/connector_azure_sql_data_warehouse/04_Linked_service_properties.md#sql-authentication>).

- When you're not using managed identities for Azure resources, we highly recommend [storing the credentials in Azure Key Vault](<../../12_Security/store_credentials_in_key_vault.md>) to make it easier to centrally manage and rotate keys without having to modify Azure Data Factory linked services. This is also one of the [best practices for CI/CD](<../continuous_integration_delivery/02_Best_practices_for_CI_CD.md#best-practices-for-cicd>). 

### Migrate initial snapshot data 

For small tables (that is, tables with a volume of less than 100 GB or that can be migrated to Azure within two hours), you can make each copy job load data per table. For greater throughput, you can run multiple Azure Data Factory copy jobs to load separate tables concurrently. 

Within each copy job, to run parallel queries and copy data by partitions, you can also reach some level of parallelism by using the [`parallelCopies` property setting](<../../05_Connectors_and_Data_Movement/copy_activity_performance/03_Copy_performance_optimization_feat.md#parallel-copy>) with either of the following data partition options:

- For help achieve greater efficiency, we encourage you to start from a data slice.  Make sure that the value in the `parallelCopies` setting is less than the total number of data-slice partitions in your table on the Netezza server.  

- If the volume of each data-slice partition is still large (for example, 10 GB or greater), we encourage you to switch to a dynamic range partition. This option gives you greater flexibility to define the number of partitions and the volume of each partition by partition column, upper bound and lower bound.

For larger tables (that is, tables with a volume of 100 GB or greater or that *can't* be migrated to Azure within two hours), we recommend that you partition the data by custom query and then make each copy-job copy one partition at a time. For better throughput, you can run multiple Azure Data Factory copy jobs concurrently. For each copy-job target of loading one partition by custom query, you can increase throughput by enabling parallelism via either data slice or dynamic range. 

If any copy job fails because of a network or data store transient issue, you can rerun the failed copy job to reload that specific partition from the table. Other copy jobs that load other partitions aren't affected.

When you load data into an Azure Synapse Analytics database, we suggest that you enable PolyBase within the copy job with Azure Blob storage as staging.

### Migrate delta data 

To identify the new or updated rows from your table, use a timestamp column or an incrementing key within the schema. You can then store the latest value as a high watermark in an external table and then use it to filter the delta data the next time you load data. 

Each table can use a different watermark column to identify its new or updated rows. We suggest that you create an external control table. In the table, each row represents one table on the Netezza server with its specific watermark column name and high watermark value. 

### Configure a self-hosted integration runtime

If you're migrating data from the Netezza server to Azure, whether the server is on-premises behind your corporation firewall or within a virtual network environment, you need to install a self-hosted IR on a Windows machine or VM, which is the engine that's used to move data. As you're installing the self-hosted IR, we recommend the following approach:

- For each Windows machine or VM, start with a configuration of 32 vCPU and 128-GB memory. You can keep monitoring the CPU and memory usage of the IR machine during the data migration to see whether you need to further scale up the machine for better performance or scale down the machine to save cost.

- You can also scale out by associating up to four nodes with a single self-hosted IR. A single copy job that's running against a self-hosted IR automatically applies all VM nodes to copy the data in parallel. For high availability, start with four VM nodes to avoid a single point of failure during the data migration.

### Limit your partitions

As a best practice, conduct a performance proof of concept (POC) with a representative sample dataset, so that you can determine an appropriate partition size for each copy activity. We suggest that you load each partition to Azure within two hours.  

To copy a table, start with a single copy activity with a single, self-hosted IR machine. Gradually increase the `parallelCopies` setting based on the number of data-slice partitions in your table. See whether the entire table can be loaded to Azure within two hours, according to the throughput that results from the copy job. 

If it can't be loaded to Azure within two hours, and the capacity of the self-hosted IR node and the data store are not fully used, gradually increase the number of concurrent copy activities until you reach the limit of your network or the bandwidth limit of the data stores. 

Keep monitoring the CPU and memory usage on the self-hosted IR machine, and be ready to scale up the machine or scale out to multiple machines when you see that the CPU and memory are fully used. 

When you encounter throttling errors, as reported by Azure Data Factory copy activity, either reduce the concurrency or `parallelCopies` setting in Azure Data Factory, or consider increasing the bandwidth or I/O operations per second (IOPS) limits of the network and data stores. 

### Estimate your pricing 

Consider the following pipeline, which is constructed to migrate data from the on-premises Netezza server to an Azure Synapse Analytics database:

![The pricing pipeline](<../../_media/pricing_pipeline_270e2e.png>)

Let's assume that the following statements are true: 

- The total data volume is 50 terabytes (TB). 

- We're migrating data by using first-solution architecture (the Netezza server is on-premises, behind the firewall).

- The 50-TB volume is divided into 500 partitions, and each copy activity moves one partition.

- Each copy activity is configured with one self-hosted IR against four machines and achieves a throughput of 20 megabytes per second (MBps). (Within copy activity, `parallelCopies` is set to 4, and each thread to load data from the table achieves a 5-MBps throughput.)

- The ForEach concurrency is set to 3, and the aggregate throughput is 60 MBps.

- In total, it takes 243 hours to complete the migration.

Based on the preceding assumptions, here's the estimated price: 

![The pricing table](<../../_media/pricing_table_225005.png>)

> **Note**
> The pricing shown in the preceding table is hypothetical. Your actual pricing depends on the actual throughput in your environment. The price for the  Windows machine (with the self-hosted IR installed) is not included. 

### Additional references

For more information, see the following articles and guides:

- [Netezza connector](<../../05_Connectors_and_Data_Movement/connector_netezza/_index.md>)
- [ODBC connector](<../../05_Connectors_and_Data_Movement/connector_odbc/_index.md>)
- [Azure Blob storage connector](<../../05_Connectors_and_Data_Movement/connector_azure_blob_storage/_index.md>)
- [Azure Data Lake Storage Gen2 connector](<../../05_Connectors_and_Data_Movement/connector_azure_data_lake_storage/_index.md>)
- [Azure Synapse Analytics connector](<../../05_Connectors_and_Data_Movement/connector_azure_sql_data_warehouse/_index.md>)
- [Copy activity performance tuning guide](<../../05_Connectors_and_Data_Movement/copy_activity_performance/_index.md>)
- [Create and configure a self-hosted integration runtime](<../../08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime/_index.md>)
- [Self-hosted integration runtime HA and scalability](<../../08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime/07_High_availability_and_scalability.md#high-availability-and-scalability>)
- [Data movement security considerations](<../../12_Security/data_movement_security_considerations/_index.md>)
- [Store credentials in Azure Key Vault](<../../12_Security/store_credentials_in_key_vault.md>)
- [Copy data incrementally from one table](<../../03_Tutorials/tutorial_incremental_copy_portal/_index.md>)
- [Copy data incrementally from multiple tables](<../../03_Tutorials/tutorial_incremental_copy_multiple_tables_por/_index.md>)
- [Azure Data Factory pricing page](https://azure.microsoft.com/pricing/details/data-factory/data-pipeline/)
