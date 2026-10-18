---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/copy_activity_performance_troubleshooting/05_Connector_and_IR_performance"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance-troubleshooting"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot copy activity performance - Connector and IR performance

[← Troubleshoot copy activity on Self-hosted IR](<04_Troubleshoot_copy_activity_on_Self.md>) · [Other references →](<06_Other_references.md>) · section 5/6 of [Troubleshoot copy activity performance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn about how to troubleshoot copy activity performance in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance-troubleshooting](https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance-troubleshooting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section explores some performance troubleshooting guides for particular connector type or integration runtime.

### Activity execution time varies using Azure IR vs Azure virtual network IR

Activity execution time varies when the dataset is based on different Integration Runtime.

- **Symptoms**: Simply toggling the Linked Service dropdown in the dataset performs the same pipeline activities, but has drastically different run-times. When the dataset is based on the Managed Virtual Network Integration Runtime, it takes more time on average than the run when based on the Default Integration Runtime.  

- **Cause**: Checking the details of pipeline runs, you can see that the slow pipeline is running on Managed virtual network (Virtual Network) IR while the normal one is running on Azure IR. By design, Managed virtual network IR takes longer queue time than Azure IR as we aren't reserving one compute node per service instance, so there's a warm-up for each copy activity to start, and it occurs primarily on virtual network join rather than Azure IR. 

    
### Low performance when loading data into Azure SQL Database

- **Symptoms**: Copying data in to Azure SQL Database turns to be slow.

- **Cause**: The root cause of the issue is mostly triggered by the bottleneck of Azure SQL Database side. Following are some possible causes:

    - Azure SQL Database tier isn't high enough.

    - Azure SQL Database DTU usage is close to 100%. You can [monitor the performance](https://learn.microsoft.com/en-us/azure/azure-sql/database/monitor-tune-overview) and consider to upgrade the Azure SQL Database tier.

    - Indexes aren't set properly. Remove all the indexes before data load and recreate them after load complete.

    - WriteBatchSize isn't large enough to fit schema row size. Try to enlarge the property for the issue.

    - Instead of bulk insert, stored procedure is being used, which is expected to have worse performance. 

### Time-out or slow performance when parsing large Excel file

- **Symptoms**:

    - When you create Excel dataset and import schema from connection/store, preview data, list, or refresh worksheets, you could encounter a time-out error if the excel file is large in size.

    - When you use copy activity to copy data from large Excel file (>= 100 MB) into other data store, you could experience slow performance or OOM issue.

- **Cause**: 

    - For operations like importing schema, previewing data, and listing worksheets on excel dataset. The time-out is 100 s and static. For large Excel file, these operations might not finish within the time-out value.

    - The copy activity reads the whole Excel file into memory then locate the specified worksheet and cells to read data. This behavior is due to the underlying SDK the service uses.

- **Resolution**: 

    - For importing schema, you can generate a smaller sample file, which is a subset of original file, and choose "import schema from sample file" instead of "import schema from connection/store".

    - For listing worksheet, in the worksheet dropdown, you can select "Edit" and input the sheet name/index instead.

    - To copy large excel file (>100 MB) into other store, you can use Data Flow Excel source which sport streaming read and perform better.
    

### The OOM Issue of reading large JSON/Excel/XML files

- **Symptoms**: When you read large JSON/Excel/XML files, you meet the out of memory (OOM) issue during the activity execution.

- **Cause**:

    - **For large XML files**:
    The OOM issue of reading large XML files is by design. The cause is that the whole XML file must be read into memory as it is a single object, then the schema is inferred, and the data is retrieved.
    - **For large Excel files**:
    The OOM issue of reading large Excel files is by design. The cause is that the SDK (POI/NPOI) used must read the whole excel file into memory, then infer the schema and get data.
    - **For large JSON files**:
    The OOM issue of reading large JSON files is by design when the JSON file is a single object.

- **Recommendation**: Apply one of the following options to solve your issue.

    - **Option-1**: Register an online self-hosted integration runtime with powerful machine (high CPU/memory) to read data from your large file through your copy activity.
    - **Option-2**: Use optimized memory and big size cluster (for example, 48 cores) to read data from your large file through the mapping data flow activity.
    - **Option-3**: Split the large file into small ones, then use copy or mapping data flow activity to read the folder.
    - **Option-4**: If you're stuck or meet the OOM issue during copy the XML/Excel/JSON folder, use the foreach activity + copy/mapping data flow activity in your pipeline to handle each file or subfolder.
    - **Option-5**: Others:
        - For XML, use Notebook activity with memory optimized cluster to read data from files if each file has the same schema. Currently, Spark has different implementations to handle XML.
        - For JSON, use different document forms (for example, **Single document**, **Document per line** and **Array of documents**) in [JSON settings](<../format_json/03_Mapping_data_flow_properties.md#source-format-options>) under mapping data flow source. If the JSON file content is **Document per line**, it consumes little memory.
