---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/data_migration_guidance_s3_azure_storage/03_Implementation_best_practices"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-migration-guidance-s3-azure-storage"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Azure Data Factory to migrate data from Amazon S3 to Azure Storage - Implementation best practices

[← Solution architecture](<02_Solution_architecture.md>) · [overview ↑](<_index.md>) · section 3/3 of [Use Azure Data Factory to migrate data from Amazon S3 to Azure Storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Use Azure Data Factory to migrate data from Amazon S3 to Azure Storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-migration-guidance-s3-azure-storage](https://learn.microsoft.com/en-us/azure/data-factory/data-migration-guidance-s3-azure-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you plan to migrate a workload from AWS to Azure, we suggest you have a methodical approach to that initiative. Component selection and Azure fundamentals are important parts of that larger process. To fine tune your migration plan using Microsoft's guidance, see [Migrate storage from Amazon Web Services to Azure](https://learn.microsoft.com/en-us/azure/migration/migrate-storage-from-aws).

### Authentication and credential management 

- To authenticate to Amazon S3 account, you must use [access key for IAM account](<../../05_Connectors_and_Data_Movement/connector_amazon_simple_storage_service/03_Linked_service_properties.md#linked-service-properties>). 
- Multiple authentication types are supported to connect to Azure Blob Storage.  Use of [managed identities for Azure resources](<../../05_Connectors_and_Data_Movement/connector_azure_blob_storage/_index.md>) is highly recommended: built on top of an automatically managed ADF identify in Microsoft Entra ID, it allows you to configure pipelines without supplying credentials in Linked Service definition.  Alternatively, you can authenticate to Azure Blob Storage using [Service Principal](<../../05_Connectors_and_Data_Movement/connector_azure_blob_storage/_index.md>), [shared access signature](<../../05_Connectors_and_Data_Movement/connector_azure_blob_storage/_index.md>), or [storage account key](<../../05_Connectors_and_Data_Movement/connector_azure_blob_storage/_index.md>). 
- Multiple authentication types are also supported to connect to Azure Data Lake Storage Gen2.  Use of [managed identities for Azure resources](<../../05_Connectors_and_Data_Movement/connector_azure_data_lake_storage/_index.md>) is highly recommended, although [service principal](<../../05_Connectors_and_Data_Movement/connector_azure_data_lake_storage/_index.md>) or [storage account key](<../../05_Connectors_and_Data_Movement/connector_azure_data_lake_storage/_index.md>) can also be used. 
- When you aren't using managed identities for Azure resources, [storing the credentials in Azure Key Vault](<../../12_Security/store_credentials_in_key_vault.md>) is highly recommended to make it easier to centrally manage and rotate keys without modifying ADF linked services.  This is also one of the [best practices for CI/CD](<../continuous_integration_delivery/02_Best_practices_for_CI_CD.md#best-practices-for-cicd>). 

### Initial snapshot data migration 

Data partition is recommended especially when migrating more than 100 TB of data.  To partition the data, use the ‘prefix’ setting to filter the folders and files in Amazon S3 by name, and then each ADF copy job can copy one partition at a time.  You can run multiple ADF copy jobs concurrently for better throughput. 

If any of the copy jobs fail due to network or data store transient issue, you can rerun the failed copy job to reload that specific partition again from AWS S3.  All other copy jobs loading other partitions won't be impacted. 

### Delta data migration 

The most performant way to identify new or changed files from AWS S3 is by using time-partitioned naming convention - when your data in AWS S3 has been time partitioned with time slice information in the file or folder name (for example, /yyyy/mm/dd/file.csv), then your pipeline can easily identify which files/folders to copy incrementally. 

Alternatively, If your data in AWS S3 isn't time partitioned, ADF can identify new or changed files by their LastModifiedDate.   The way it works is that ADF will scan all the files from AWS S3, and only copy the new and updated file whose last modified timestamp is greater than a certain value.  If you have a large number of files in S3, the initial file scanning could take a long time regardless of how many files match the filter condition.  In this case you're suggested to partition the data first, using the same ‘prefix’ setting for initial snapshot migration, so that the file scanning can happen in parallel.  

### For scenarios that require self-hosted Integration runtime on Azure VM 

Whether you're migrating data over private link or you want to allow specific IP range on Amazon S3 firewall, you need to install self-hosted Integration runtime on Azure Windows VM. 

- The recommend configuration to start with for each Azure VM is Standard_D32s_v3 with 32 vCPU and 128-GB memory.  You can keep monitoring CPU and memory utilization of the IR VM during the data migration to see if you need to further scale up the VM for better performance or scale down the VM to save cost. 
- You can also scale out by associating up to four VM nodes with a single self-hosted IR.  A single copy job running against a self-hosted IR will automatically partition the file set and use all VM nodes to copy the files in parallel.  For high availability, you're recommended to start with two VM nodes to avoid single point of failure during the data migration. 

### Rate limiting 

As a best practice, conduct a performance POC with a representative sample dataset, so that you can determine an appropriate partition size. 

Start with a single partition and a single copy activity with default DIU setting.  Gradually increase the DIU setting until you reach the bandwidth limit of your network or IOPS/bandwidth limit of the data stores, or you have reached the max 256 DIU allowed on a single copy activity. 

Next, gradually increase the number of concurrent copy activities until you reach limits of your environment. 

When you encounter throttling errors reported by ADF copy activity, either reduce the concurrency or DIU setting in ADF, or consider increasing the bandwidth/IOPS limits of the network and data stores.  

### Estimating Price 

> **Note**
> This is a hypothetical pricing example.  Your actual pricing depends on the actual throughput in your environment.

Consider the following pipeline constructed for migrating data from S3 to Azure Blob Storage: 

![Diagram shows a pipeline for migrating data, with manual trigger flowing to Lookup, flowing to ForEach, flowing to a sub-pipeline for each partition that contains Copy flowing to Stored Procedure. Outside the pipeline, Stored Procedure flows to Azure SQL D B, which flows to Lookup and A W S S3 flows to Copy, which flows to Blob storage.](<../../_media/pricing_pipeline_c4d536.png>)

Let us assume the following: 

- Total data volume is 2 PB 
- Migrating data over HTTPS using first solution architecture 
- 2 PB is divided into 1 KB partitions and each copy moves one partition 
- Each copy is configured with DIU=256 and achieves 1 GBps throughput 
- ForEach concurrency is set to 2 and aggregate throughput is 2 GBps 
- In total, it takes 292 hours to complete the migration 

Here's the estimated price based on the above assumptions: 

![Screenshot of a table shows an estimated price.](<../../_media/pricing_table_70645c.png>)

### Additional references 
- [Amazon Simple Storage Service connector](<../../05_Connectors_and_Data_Movement/connector_amazon_simple_storage_service/_index.md>)
- [Azure Blob Storage connector](<../../05_Connectors_and_Data_Movement/connector_azure_blob_storage/_index.md>)
- [Azure Data Lake Storage Gen2 connector](<../../05_Connectors_and_Data_Movement/connector_azure_data_lake_storage/_index.md>)
- [Copy activity performance tuning guide](<../../05_Connectors_and_Data_Movement/copy_activity_performance/_index.md>)
- [Creating and configuring self-hosted Integration Runtime](<../../08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime/_index.md>)
- [Self-hosted integration runtime HA and scalability](<../../08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime/07_High_availability_and_scalability.md#high-availability-and-scalability>)
- [Data movement security considerations](<../../12_Security/data_movement_security_considerations/_index.md>)
- [Store credentials in Azure Key Vault](<../../12_Security/store_credentials_in_key_vault.md>)
- [Copy file incrementally based on time partitioned file name](<../../03_Tutorials/tutorial_incremental_copy_partitioned_file_na/_index.md>)
- [Copy new and changed files based on LastModifiedDate](<../../03_Tutorials/tutorial_incremental_copy_lastmodified_copy_d/_index.md>)
- [ADF pricing page](https://azure.microsoft.com/pricing/details/data-factory/data-pipeline/)

## Template

Here's the [template](<../solution_template_migration_s3_azure/_index.md>) to start with to migrate petabytes of data consisting of hundreds of millions of files from Amazon S3 to Azure Data Lake Storage Gen2.

## Related content

- [Copy files from multiple containers with Azure Data Factory](<../solution_template_copy_files_multiple_contain.md>)
