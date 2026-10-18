---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/copy_activity_performance_troubleshooting/04_Troubleshoot_copy_activity_on_Self"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance-troubleshooting"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot copy activity performance - Troubleshoot copy activity on Self-hosted IR

[← Troubleshoot copy activity on Azure IR](<03_Troubleshoot_copy_activity_on_Azur.md>) · [Connector and IR performance →](<05_Connector_and_IR_performance.md>) · section 4/6 of [Troubleshoot copy activity performance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn about how to troubleshoot copy activity performance in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance-troubleshooting](https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance-troubleshooting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Follow the [Performance tuning steps](<../copy_activity_performance/02_Performance_tuning_steps.md#performance-tuning-steps>) to plan and conduct performance test for your scenario. 

When the copy performance doesn't meet your expectation, to troubleshoot single copy activity running on Azure Integration Runtime, if you see [performance tuning tips](#performance-tuning-tips) shown up in the copy monitoring view, apply the suggestion and try again. Otherwise, [understand copy activity execution details](#understand-copy-activity-execution-details), check which stage has the **longest** duration, and apply the guidance below to boost copy performance:

- **"Queue" experienced long duration:** it means the copy activity waits long in the queue until your Self-hosted IR has resource to execute. Check the IR capacity and usage, and [scale up or out](<../../08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime/07_High_availability_and_scalability.md#high-availability-and-scalability>) according to your workload.

- **"Transfer - Time to first byte" experienced long working duration**: it means your source query takes long to return any data. Check and optimize the query or server. If you need further help, contact your data store team.

- **"Transfer - Listing source" experienced long working duration**: it means enumerating source files or source database data partitions is slow.

  - Check if the Self-hosted IR machine has low latency connecting to source data store. If your source is in Azure, you can use [this tool](http://www.azurespeed.com/Azure/Latency) to check the latency from the Self-hosted IR machine to the Azure region, the less the better.

  - When copying data from file-based source, if you use **wildcard filter** on folder path or file name (`wildcardFolderPath` or `wildcardFileName`), or use **file last modified time filter** (`modifiedDatetimeStart` or`modifiedDatetimeEnd`), note such filter would result in copy activity listing all the files under the specified folder to client side then apply the filter. Such file enumeration could become the bottleneck especially when only small set of files met the filter rule.

    - Check whether you can [copy files based on datetime partitioned file path or name](<../../03_Tutorials/tutorial_incremental_copy_partitioned_file_na/_index.md>). Such way doesn't bring burden on listing source side.

    - Check if you can use data store's native filter instead, specifically "**prefix**" for Amazon S3/Azure Blob storage/Azure Files and "**listAfter/listBefore**" for ADLS Gen1. Those filters are data store server-side filter and would have better performance.

    - Consider to split single large data set into several smaller data sets, and let those copy jobs run concurrently each tackles portion of data. You can do this with Lookup/GetMetadata + ForEach + Copy. Refer to [Copy files from multiple containers](<../../13_Authoring_Deployment_and_Scenarios/solution_template_copy_files_multiple_contain.md>) or [Migrate data from Amazon S3 to ADLS Gen2](<../../13_Authoring_Deployment_and_Scenarios/solution_template_migration_s3_azure/_index.md>) solution templates as general example.

  - Check if the service reports any throttling error on source or if your data store is under high utilization state. If so, either reduce your workloads on the data store, or try contacting your data store administrator to increase the throttling limit or available resource.

- **"Transfer - reading from source" experienced long working duration**: 

  - Check if the Self-hosted IR machine has low latency connecting to source data store. If your source is in Azure, you can use [this tool](http://www.azurespeed.com/Azure/Latency) to check the latency from the Self-hosted IR machine to the Azure regions, the less the better.

  - Check if the Self-hosted IR machine has enough inbound bandwidth to read and transfer the data efficiently. If your source data store is in Azure, you can use [this tool](https://www.azurespeed.com/Azure/Download) to check the download speed.

  - Check the Self-hosted IR's CPU and memory usage trend in Azure portal -> your data factory or Synapse workspace -> overview page. Consider to [scale up/out IR](<../../08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime/07_High_availability_and_scalability.md#high-availability-and-scalability>) if the CPU usage is high or available memory is low.

  - Adopt connector-specific data loading best practice if it's applicable. For example:

    - When copying data from [Oracle](<../connector_oracle/06_Copy_activity_properties.md#oracle-as-source>), [Netezza](<../connector_netezza/06_Copy_Activity_properties.md#netezza-as-source>), [Teradata](<../connector_teradata/06_Copy_activity_properties.md#teradata-as-source>), [SAP HANA](<../connector_sap_hana/05_Copy_activity_properties.md#sap-hana-as-source>), [SAP Table](<../connector_sap_table/06_Copy_activity_properties.md#sap-table-as-source>), and [SAP Open Hub](<../connector_sap_business_warehouse_open_hub/08_Copy_activity_properties.md#sap-bw-open-hub-as-source>)), enable data partition options to copy data in parallel.

    - When copying data from [HDFS](<../connector_hdfs/_index.md>), configure to use DistCp.

    - When copying data from [Amazon Redshift](<../connector_amazon_redshift/_index.md>), configure to use Redshift UNLOAD.

  - Check if the service reports any throttling error on source or if your data store is under high utilization. If so, either reduce your workloads on the data store, or try contacting your data store administrator to increase the throttling limit or available resource.

  - Check your copy source and sink pattern: 

    - If you copy data from partition-option-enabled data stores, consider to gradually tune the [parallel copies](<../copy_activity_performance_features/_index.md>). Too many parallel copies could even hurt the performance.

    - Otherwise, consider to split single large data set into several smaller data sets, and let those copy jobs run concurrently each tackles portion of data. You can do this with Lookup/GetMetadata + ForEach + Copy. Refer to [Copy files from multiple containers](<../../13_Authoring_Deployment_and_Scenarios/solution_template_copy_files_multiple_contain.md>), [Migrate data from Amazon S3 to ADLS Gen2](<../../13_Authoring_Deployment_and_Scenarios/solution_template_migration_s3_azure/_index.md>), or [Bulk copy with a control table](<../../13_Authoring_Deployment_and_Scenarios/solution_template_bulk_copy_with_control_tabl.md>) solution templates as general example.

- **"Transfer -  writing to sink" experienced long working duration**:

  - Adopt connector-specific data loading best practice if applies. For example, when copying data into [Azure Synapse Analytics](<../connector_azure_sql_data_warehouse/_index.md>), use PolyBase or COPY statement. 

  - Check if the Self-hosted IR machine has low latency connecting to sink data store. If your sink is in Azure, you can use [this tool](http://www.azurespeed.com/Azure/Latency) to check the latency from the Self-hosted IR machine to the Azure region, the less the better.

  - Check if the Self-hosted IR machine has enough outbound bandwidth to transfer and write the data efficiently. If your sink data store is in Azure, you can use [this tool](https://www.azurespeed.com/Azure/UploadLargeFile) to check the upload speed.

  - Check if the Self-hosted IR's CPU and memory usage trend in Azure portal -> your data factory or Synapse workspace -> overview page. Consider to [scale up/out IR](<../../08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime/07_High_availability_and_scalability.md#high-availability-and-scalability>) if the CPU usage is high or available memory is low.

  - Check if the service reports any throttling error on sink or if your data store is under high utilization. If so, either reduce your workloads on the data store, or try contacting your data store administrator to increase the throttling limit or available resource.

  - Consider to gradually tune the [parallel copies](<../copy_activity_performance_features/_index.md>). Too many parallel copies could even hurt the performance.
