---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/copy_activity_performance_troubleshooting/03_Troubleshoot_copy_activity_on_Azur"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance-troubleshooting"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot copy activity performance - Troubleshoot copy activity on Azure IR

[← Understand copy activity execution details](<02_Understand_copy_activity_execution.md>) · [Troubleshoot copy activity on Self-hosted IR →](<04_Troubleshoot_copy_activity_on_Self.md>) · section 3/6 of [Troubleshoot copy activity performance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn about how to troubleshoot copy activity performance in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance-troubleshooting](https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance-troubleshooting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Follow the [Performance tuning steps](<../copy_activity_performance/02_Performance_tuning_steps.md#performance-tuning-steps>) to plan and conduct performance test for your scenario. 

When the copy activity performance doesn't meet your expectation, to troubleshoot single copy activity running on Azure Integration Runtime, if you see [performance tuning tips](#performance-tuning-tips) shown up in the copy monitoring view, apply the suggestion and try again. Otherwise, [understand copy activity execution details](#understand-copy-activity-execution-details), check which stage has the **longest** duration, and apply the guidance below to boost copy performance:

- **"Pre-copy script" experienced long duration:** it means the precopy script running on sink database takes long to finish. Tune the specified precopy script logic to enhance the performance. If you need further help on improving the script, contact your database team.

- **"Transfer - Time to first byte" experienced long working duration**: your source query takes a long time to return any data. This could mean the query takes a long time to process on your source because the source is busy with other tasks, or the query is not optimal, or the data is stored in such a way that it takes a long time to retrieve. Consider if other queries are running on that source at the same time, or if there are any updates you could make to your query so it can retrieve data more quickly. If there is a team that manages your data source, contact them to modify your query or check source performance.

- **"Transfer - Listing source" experienced long working duration**: it means enumerating source files or source database data partitions is slow.
  - When copying data from file-based source, if you use **wildcard filter** on folder path or file name (`wildcardFolderPath` or `wildcardFileName`), or use **file last modified time filter** (`modifiedDatetimeStart` or`modifiedDatetimeEnd`), note such filter would result in copy activity listing all the files under the specified folder to client side then apply the filter. Such file enumeration could become the bottleneck especially when only small set of files met the filter rule.

    - Check whether you can [copy files based on datetime partitioned file path or name](<../../03_Tutorials/tutorial_incremental_copy_partitioned_file_na/_index.md>). Such way doesn't bring burden on listing source side.

    - Check if you can use data store's native filter instead, specifically "**prefix**" for Amazon S3/Azure Blob storage/Azure Files and "**listAfter/listBefore**" for ADLS Gen1. Those filters are data store server-side filter and would have better performance.

    - Consider to split single large data set into several smaller data sets, and let those copy jobs run concurrently each tackles portion of data. You can do this with Lookup/GetMetadata + ForEach + Copy. Refer to [Copy files from multiple containers](<../../13_Authoring_Deployment_and_Scenarios/solution_template_copy_files_multiple_contain.md>) or [Migrate data from Amazon S3 to ADLS Gen2](<../../13_Authoring_Deployment_and_Scenarios/solution_template_migration_s3_azure/_index.md>) solution templates as general example.

  - Check if the service reports any throttling error on source or if your data store is under high utilization state. If so, either reduce your workloads on the data store, or try contacting your data store administrator to increase the throttling limit or available resource.

  - Use Azure IR in the same or close to your source data store region.

- **"Transfer - reading from source" experienced long working duration**: 

  - Adopt connector-specific data loading best practice if applies. For example, when copying data from [Amazon Redshift](<../connector_amazon_redshift/_index.md>), configure to use Redshift UNLOAD.

  - Check if the service reports any throttling error on source or if your data store is under high utilization. If so, either reduce your workloads on the data store, or try contacting your data store administrator to increase the throttling limit or available resource.

  - Check your copy source and sink pattern: 

    - If your copy pattern supports larger than four Data Integration Units (DIUs) - refer to [this section](<../copy_activity_performance_features/_index.md>) on details, generally you can try increasing DIUs to get better performance. 

    - Otherwise, consider to split single large data set into several smaller data sets, and let those copy jobs run concurrently each tackles portion of data. You can do this with Lookup/GetMetadata + ForEach + Copy. Refer to [Copy files from multiple containers](<../../13_Authoring_Deployment_and_Scenarios/solution_template_copy_files_multiple_contain.md>), [Migrate data from Amazon S3 to ADLS Gen2](<../../13_Authoring_Deployment_and_Scenarios/solution_template_migration_s3_azure/_index.md>), or [Bulk copy with a control table](<../../13_Authoring_Deployment_and_Scenarios/solution_template_bulk_copy_with_control_tabl.md>) solution templates as general example.

  - Use Azure IR in the same or close to your source data store region.

- **"Transfer -  writing to sink" experienced long working duration**:

  - Adopt connector-specific data loading best practice if applies. For example, when copying data into [Azure Synapse Analytics](<../connector_azure_sql_data_warehouse/_index.md>), use PolyBase or COPY statement. 

  - Check if the service reports any throttling error on sink or if your data store is under high utilization. If so, either reduce your workloads on the data store, or try contacting your data store administrator to increase the throttling limit or available resource.

  - Check your copy source and sink pattern: 

    - If your copy pattern supports larger than four Data Integration Units (DIUs) - refer to [this section](<../copy_activity_performance_features/_index.md>) on details, generally you can try increasing DIUs to get better performance. 

    - Otherwise, gradually tune the [parallel copies](<../copy_activity_performance_features/_index.md>). Too many parallel copies could even hurt the performance.

  - Use Azure IR in the same or close to your sink data store region.
