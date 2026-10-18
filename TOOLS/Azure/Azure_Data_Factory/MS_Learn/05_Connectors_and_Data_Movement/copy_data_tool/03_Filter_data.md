---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/copy_data_tool/03_Filter_data"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/copy-data-tool"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy Data tool in Azure Data Factory and Synapse Analytics - Filter data

[← Schema capture and automatic mapping](<02_Schema_capture_and_automatic_mappi.md>) · [overview ↑](<_index.md>) · section 3/3 of [Copy Data tool in Azure Data Factory and Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn about the Copy Data tool in the Azure Data Factory and Synapse Analytics UI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/copy-data-tool](https://learn.microsoft.com/en-us/azure/data-factory/copy-data-tool); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can filter source data to select only the data that needs to be copied to the sink data store. Filtering reduces the volume of the data to be copied to the sink data store and therefore enhances the throughput of the copy operation. Copy Data tool provides a flexible way to filter data in a relational database by using the SQL query language, or files in an Azure blob folder. 

### Filter data in a database
The following screenshot shows a SQL query to filter the data.

![Filter data in a database](<../../_media/filter_data_in_database_5a484b.png>)

### Filter data in an Azure blob folder
You can use variables in the folder path to copy data from a folder. The supported variables are: **{year}**, **{month}**, **{day}**, **{hour}**, and **{minute}**. For example: inputfolder/{year}/{month}/{day}. 

Suppose that you have input folders in the following format: 

```
2016/03/01/01
2016/03/01/02
2016/03/01/03
...
```

Select the **Browse** button for **File or folder**, browse to one of these folders (for example, 2016->03->01->02), and select **Choose**. You should see 2016/03/01/02 in the text box. 

Then, replace **2016** with **{year}**, **03** with **{month}**, **01** with **{day}**, and **02** with **{hour}**, and press the **Tab** key. When you select **Incremental load: time-partitioned folder/file names** in the **File loading behavior** section and you select **Schedule** or **Tumbling window** on the **Properties** page, you should see drop-down lists to select the format for these four variables:

![Filter file or folder](<../../_media/filter_file_or_folder_47a41d.png>)

The Copy Data tool generates parameters with expressions, functions, and system variables that can be used to represent {year}, {month}, {day}, {hour}, and {minute} when creating pipeline.

## Scheduling options

You can run the copy operation once or on a schedule (hourly, daily, and so on). These options can be used for the connectors across different environments, including on-premises, cloud, and local desktop. 

A one-time copy operation enables data movement from a source to a destination only once. It applies to data of any size and any supported format. The scheduled copy allows you to copy data on a recurrence that you specify. You can use rich settings (like retry, time-out, and alerts) to configure the scheduled copy.

![Scheduling options](<../../_media/scheduling_options_18dd09.png>)

## Related content

Try these tutorials that use the Copy Data tool:

- [Quickstart: Create a data factory using the Copy Data tool](<../../02_Quickstarts/quickstart_hello_world_copy_data_tool.md>)
- [Tutorial: Copy data in Azure using the Copy Data tool](<../../03_Tutorials/tutorial_copy_data_tool/_index.md>) 
- [Tutorial: Copy on-premises data to Azure using the Copy Data tool](<../../03_Tutorials/tutorial_hybrid_copy_data_tool/_index.md>)
