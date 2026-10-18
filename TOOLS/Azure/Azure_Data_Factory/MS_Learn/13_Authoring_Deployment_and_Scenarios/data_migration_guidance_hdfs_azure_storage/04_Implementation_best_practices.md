---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/data_migration_guidance_hdfs_azure_storage/04_Implementation_best_practices"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-migration-guidance-hdfs-azure-storage"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Azure Data Factory to migrate data from an on-premises Hadoop cluster to Azure Storage - Implementation best practices

[← Solution architecture](<03_Solution_architecture.md>) · [overview ↑](<_index.md>) · section 4/4 of [Use Azure Data Factory to migrate data from an on-premises Hadoop cluster to Azure Storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to use Azure Data Factory to migrate data from on-premises Hadoop cluster to Azure Storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-migration-guidance-hdfs-azure-storage](https://learn.microsoft.com/en-us/azure/data-factory/data-migration-guidance-hdfs-azure-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

We recommend that you follow these best practices when you implement your data migration.

### Authentication and credential management 

- To authenticate to HDFS, you can use [either Windows (Kerberos) or Anonymous](<../../05_Connectors_and_Data_Movement/connector_hdfs/03_Linked_service_properties.md#linked-service-properties>). 
- Multiple authentication types are supported for connecting to Azure Blob storage.  We highly recommend using [managed identities for Azure resources](<../../05_Connectors_and_Data_Movement/connector_azure_blob_storage/_index.md>). Built on top of an automatically managed Data Factory identity in Microsoft Entra ID, managed identities allow you to configure pipelines without supplying credentials in the linked service definition. Alternatively, you can authenticate to Blob storage by using a [service principal](<../../05_Connectors_and_Data_Movement/connector_azure_blob_storage/_index.md>), a [shared access signature](<../../05_Connectors_and_Data_Movement/connector_azure_blob_storage/_index.md>), or a [storage account key](<../../05_Connectors_and_Data_Movement/connector_azure_blob_storage/_index.md>). 
- Multiple authentication types also are supported for connecting to Data Lake Storage Gen2.  We highly recommend using [managed identities for Azure resources](<../../05_Connectors_and_Data_Movement/connector_azure_data_lake_storage/_index.md>), but you also can use a [service principal](<../../05_Connectors_and_Data_Movement/connector_azure_data_lake_storage/_index.md>) or a [storage account key](<../../05_Connectors_and_Data_Movement/connector_azure_data_lake_storage/_index.md>). 
- When you're not using managed identities for Azure resources, we highly recommend [storing the credentials in Azure Key Vault](<../../12_Security/store_credentials_in_key_vault.md>) to make it easier to centrally manage and rotate keys without modifying Data Factory linked services. This is also a [best practice for CI/CD](<../continuous_integration_delivery/02_Best_practices_for_CI_CD.md#best-practices-for-cicd>). 

### Initial snapshot data migration 

In Data Factory DistCp mode, you can create one copy activity to submit the DistCp command and use different parameters to control initial data migration behavior. 

In Data Factory native integration runtime mode, we recommend data partition, especially when you migrate more than 10 TB of data. To partition the data, use the folder names on HDFS. Then, each Data Factory copy job can copy one folder partition at a time. You can run multiple Data Factory copy jobs concurrently for better throughput.

If any of the copy jobs fail due to network or data store transient issues, you can rerun the failed copy job to reload that specific partition from HDFS. Other copy jobs that are loading other partitions aren't affected.

### Delta data migration 

In Data Factory DistCp mode, you can use the DistCp command-line parameter `-update`, write data when source file and destination file differ in size, for delta data migration.

In Data Factory native integration mode, the most performant way to identify new or changed files from HDFS is by using a time-partitioned naming convention. When your data in HDFS has been time-partitioned with time slice information in the file or folder name (for example, */yyyy/mm/dd/file.csv*), your pipeline can easily identify which files and folders to copy incrementally.

Alternatively, if your data in HDFS isn't time-partitioned, Data Factory can identify new or changed files by using their **LastModifiedDate** value. Data Factory scans all the files from HDFS and copies only new and updated files that have a last modified timestamp that's greater than a set value. 

If you have a large number of files in HDFS, the initial file scanning might take a long time, regardless of how many files match the filter condition. In this scenario, we recommend that you first partition the data by using the same partition you used for the initial snapshot migration. Then, file scanning can occur in parallel.

### Estimate price 

Consider the following pipeline for migrating data from HDFS to Azure Blob storage: 

![Diagram that shows the pricing pipeline](<../../_media/pricing_pipeline_8898a9.png>)

Let's assume the following information: 

- Total data volume is 1 PB.
- You migrate data by using the Data Factory native integration runtime mode.
- 1 PB is divided into 1,000 partitions and each copy moves one partition.
- Each copy activity is configured with one self-hosted integration runtime that's associated with four machines and which achieves 500-MBps throughput.
- ForEach concurrency is set to **4** and aggregate throughput is 2 GBps.
- In total, it takes 146 hours to complete the migration.

Here's the estimated price based on our assumptions: 

![Table that shows pricing calculations](<../../_media/pricing_table_225c95.png>)

> **Note**
> This is a hypothetical pricing example. Your actual pricing depends on the actual throughput in your environment.
> The price for an Azure Windows VM (with self-hosted integration runtime installed) isn't included.

### Additional references

- [HDFS connector](<../../05_Connectors_and_Data_Movement/connector_hdfs/_index.md>)
- [Azure Blob storage connector](<../../05_Connectors_and_Data_Movement/connector_azure_blob_storage/_index.md>)
- [Azure Data Lake Storage Gen2 connector](<../../05_Connectors_and_Data_Movement/connector_azure_data_lake_storage/_index.md>)
- [Copy activity performance tuning guide](<../../05_Connectors_and_Data_Movement/copy_activity_performance/_index.md>)
- [Create and configure a self-hosted integration runtime](<../../08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime/_index.md>)
- [Self-hosted integration runtime high availability and scalability](<../../08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime/07_High_availability_and_scalability.md#high-availability-and-scalability>)
- [Data movement security considerations](<../../12_Security/data_movement_security_considerations/_index.md>)
- [Store credentials in Azure Key Vault](<../../12_Security/store_credentials_in_key_vault.md>)
- [Copy a file incrementally based on a time-partitioned file name](<../../03_Tutorials/tutorial_incremental_copy_partitioned_file_na/_index.md>)
- [Copy new and changed files based on LastModifiedDate](<../../03_Tutorials/tutorial_incremental_copy_lastmodified_copy_d/_index.md>)
- [Data Factory pricing page](https://azure.microsoft.com/pricing/details/data-factory/data-pipeline/)

## Related content

- [Copy files from multiple containers by using Azure Data Factory](<../solution_template_copy_files_multiple_contain.md>)
