---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/load_azure_data_lake_storage_gen2_from_gen1/03_Best_practices"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/load-azure-data-lake-storage-gen2-from-gen1"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Azure Data Lake Storage Gen1 to Gen2 with Azure Data Factory - Best practices

[← Load data into Azure Data Lake Storage Gen2](<02_Load_data_into_Azure_Data_Lake_Sto.md>) · [overview ↑](<_index.md>) · section 3/3 of [Copy data from Azure Data Lake Storage Gen1 to Gen2 with Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Use Azure Data Factory to copy data from Azure Data Lake Storage Gen1 to Gen2
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/load-azure-data-lake-storage-gen2-from-gen1](https://learn.microsoft.com/en-us/azure/data-factory/load-azure-data-lake-storage-gen2-from-gen1); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To assess upgrading from Azure Data Lake Storage Gen1 to Azure Data Lake Storage Gen2 in general, see [Upgrade your big data analytics solutions from Azure Data Lake Storage Gen1 to Azure Data Lake Storage Gen2](https://learn.microsoft.com/en-us/azure/data-factory/../storage/blobs/data-lake-storage-migrate-gen1-to-gen2). The following sections introduce best practices for using Data Factory for a data upgrade from Data Lake Storage Gen1 to Data Lake Storage Gen2.

### Initial snapshot data migration

#### Performance

ADF offers a serverless architecture that allows parallelism at different levels, which allows developers to build pipelines to fully utilize your network bandwidth as well as storage IOPS and bandwidth to maximize data movement throughput for your environment. 

Customers have successfully migrated petabytes of data consisting of hundreds of millions of files from Data Lake Storage Gen1 to Gen2, with a sustained throughput of 2 GBps and higher.

You can achieve greater data movement speeds by applying different levels of parallelism:

- A single copy activity can take advantage of scalable compute resources: when using Azure Integration Runtime, you can specify up to 256 [data integration units (DIUs)](<../../05_Connectors_and_Data_Movement/copy_activity_performance_features/_index.md>) for each copy activity in a serverless manner; when using self-hosted Integration Runtime, you can manually scale up the machine or scale out to multiple machines (up to 4 nodes), and a single copy activity will partition its file set across all nodes.
- A single copy activity reads from and writes to the data store using multiple threads.
- ADF control flow can start multiple copy activities in parallel, for example using For Each loop.

#### Data partitions

If your total data size in Data Lake Storage Gen1 is less than 10 TB and the number of files is less than 1 million, you can copy all data in a single copy activity run. If you have a larger amount of data to copy, or you want the flexibility to manage data migration in batches and make each of them complete within a specific time frame, partition the data. Partitioning also reduces the risk of any unexpected issue. 

The way to partition the files is to use **name range- listAfter/listBefore** in [copy activity property](<../../05_Connectors_and_Data_Movement/connector_azure_data_lake_store/05_Copy_activity_properties.md#copy-activity-properties>). Each copy activity can be configured to copy one partition at a time, so that multiple copy activities can copy data from single Data Lake Storage Gen1 account concurrently.

#### Rate limiting 

As a best practice, conduct a performance POC with a representative sample dataset, so that you can determine an appropriate partition size.

1. Start with a single partition and a single copy activity with default DIU setting. The [Parallel copy](<../../05_Connectors_and_Data_Movement/copy_activity_performance_features/03_Parallel_copy.md#parallel-copy>) is always suggested to be set as **empty (default)**. If the copy throughput is not good for you, identify and resolve the performance bottlenecks by following the [performance tuning steps](<../../05_Connectors_and_Data_Movement/copy_activity_performance/02_Performance_tuning_steps.md#performance-tuning-steps>). 

2. Gradually increase the DIU setting until you reach the bandwidth limit of your network or IOPS/bandwidth limit of the data stores, or you have reached the max 256 DIU allowed on a single copy activity. 

3. If you have maximized the performance of a single copy activity, but have not yet achieved the throughput upper limits of your environment, you can run multiple copy activities in parallel.  

When you see significant number of throttling errors from [copy activity monitoring](<../../05_Connectors_and_Data_Movement/copy_activity_monitoring/01_Monitor_visually.md#monitor-visually>), it indicates you have reached the capacity limit of your storage account. ADF will retry automatically to overcome each throttling error to make sure there will not be any data lost, but too many retries can degrade your copy throughput as well. In such case, you are encouraged to reduce the number of copy activities running concurrently to avoid significant amounts of throttling errors. If you have been using single copy activity to copy data, then you are encouraged to reduce the DIU.

### Delta data migration

You can use several approaches to load only the new or updated files from Data Lake Storage Gen1:

- Load new or updated files by time partitioned folder or file name. An example is /2019/05/13/*.
- Load new or updated files by LastModifiedDate. If you are copying large amounts of files, do partitions first in order to avoid low copy throughput result from single copy activity scanning your entire Data Lake Storage Gen1 account to identify new files. 
- Identify new or updated files by any third-party tool or solution. Then pass the file or folder name to the Data Factory pipeline via parameter or a table or file. 

The proper frequency to do incremental load depends on the total number of files in Azure Data Lake Storage Gen1 and the volume of new or updated files to be loaded every time. 

### Network security

By default, ADF transfers data from Azure Data Lake Storage Gen1 to Gen2 using encrypted connection over HTTPS protocol. HTTPS provides data encryption in transit and prevents eavesdropping and man-in-the-middle attacks.

Alternatively, if you do not want data to be transferred over public Internet, you can achieve higher security by transferring data over a private network.

### Preserve ACLs

If you want to replicate the ACLs along with data files when you upgrade from Data Lake Storage Gen1 to Data Lake Storage Gen2, see [Preserve ACLs from Data Lake Storage Gen1](<../../05_Connectors_and_Data_Movement/connector_azure_data_lake_storage/_index.md>). 

### Resilience

Within a single copy activity run, ADF has built-in retry mechanism so it can handle a certain level of transient failures in the data stores or in the underlying network. If you migrate more than 10 TB data, you are encouraged to partition the data to reduce the risk of any unexpected issues.

You can also enable [fault tolerance](<../../05_Connectors_and_Data_Movement/copy_activity_fault_tolerance/_index.md>) in copy activity to skip the predefined errors. The [data consistency verification](<../../05_Connectors_and_Data_Movement/copy_activity_data_consistency/_index.md>) in copy activity can also be enabled to do additional verification to ensure the data is not only successfully copied from source to destination store, but also verified to be consistent between source and destination store.

### Permissions 

In Data Factory, the [Data Lake Storage Gen1 connector](<../../05_Connectors_and_Data_Movement/connector_azure_data_lake_store/_index.md>) supports service principal and managed identity for Azure resource authentications. The [Data Lake Storage Gen2 connector](<../../05_Connectors_and_Data_Movement/connector_azure_data_lake_storage/_index.md>) supports account key, service principal, and managed identity for Azure resource authentications. To make Data Factory able to navigate and copy all the files or access control lists (ACLs) you will need to grant high enough permissions to the account to access, read, or write all files and set ACLs if you choose to. You should grant the account a super-user or owner role during the migration period and remove the elevated permissions once the migration is completed.

## Related content

> [!div class="nextstepaction"]
> [Copy activity overview](<../../05_Connectors_and_Data_Movement/copy_activity_overview/_index.md>)
> [Azure Data Lake Storage Gen1 connector](<../../05_Connectors_and_Data_Movement/connector_azure_data_lake_store/_index.md>)
> [Azure Data Lake Storage Gen2 connector](<../../05_Connectors_and_Data_Movement/connector_azure_data_lake_storage/_index.md>)
