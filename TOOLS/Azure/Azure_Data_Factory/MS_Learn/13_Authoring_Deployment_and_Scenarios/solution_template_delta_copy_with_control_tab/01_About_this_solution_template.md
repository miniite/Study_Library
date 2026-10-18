---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/solution_template_delta_copy_with_control_tab/01_About_this_solution_template"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/solution-template-delta-copy-with-control-table"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Delta copy from a database with a control table - About this solution template

[← overview](<_index.md>) · [How to use this solution template →](<02_How_to_use_this_solution_template.md>) · section 1/2 of [Delta copy from a database with a control table](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Learn how to use a solution template to incrementally copy new or updated rows only from a database with Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/solution-template-delta-copy-with-control-table](https://learn.microsoft.com/en-us/azure/data-factory/solution-template-delta-copy-with-control-table); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This template first retrieves the old watermark value and compares it with the current watermark value. After that, it copies only the changes from the source database, based on a comparison between the two watermark values. Finally, it stores the new high-watermark value to an external control table for delta data loading next time.

The template contains four activities:
- **Lookup** retrieves the old high-watermark value, which is stored in an external control table.
- Another **Lookup** activity retrieves the current high-watermark value from the source database.
- **Copy** copies only changes from the source database to the destination store. The query that identifies the changes in the source database is similar to 'SELECT * FROM Data_Source_Table WHERE TIMESTAMP_Column > “last high-watermark” and TIMESTAMP_Column <= “current high-watermark”'.
- **SqlServerStoredProcedure** writes the current high-watermark value to an external control table for delta copy next time.

The template defines following parameters:
- *Data_Source_Table_Name* is the table in the source database that you want to load data from.
- *Data_Source_WaterMarkColumn* is the name of the column in the source table that's used to identify new or updated rows. The type of this column is typically *datetime*, *INT*, or similar.
- *Data_Destination_Container* is the root path of the place where the data is copied to in your destination store.
- *Data_Destination_Directory* is the directory path under the root of the place where the data is copied to in your destination store.
- *Data_Destination_Table_Name* is the place where the data is copied to in your destination store (applicable when "Azure Synapse Analytics" is selected as Data Destination).
- *Data_Destination_Folder_Path* is the place where the data is copied to in your destination store (applicable when "File System" or "Azure Data Lake Storage Gen1" is selected as Data Destination).
- *Control_Table_Table_Name* is the external control table that stores the high-watermark value.
- *Control_Table_Column_Name* is the column in the external control table that stores the high-watermark value.
