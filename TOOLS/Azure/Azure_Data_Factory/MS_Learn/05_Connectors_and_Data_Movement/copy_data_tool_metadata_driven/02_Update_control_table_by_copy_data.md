---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/copy_data_tool_metadata_driven/02_Update_control_table_by_copy_data"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/copy-data-tool-metadata-driven"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build large-scale data copy pipelines with metadata-driven approach in copy data tool - Update control table by copy data tool

[← Create metadata-driven copy jobs from copy data tool](<01_Create_metadata_driven_copy_jobs_f.md>) · [Control tables →](<03_Control_tables.md>) · section 2/4 of [Build large-scale data copy pipelines with metadata-driven approach in copy data tool](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Provides information about the metadata-driven approach in ADF copy data tool
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/copy-data-tool-metadata-driven](https://learn.microsoft.com/en-us/azure/data-factory/copy-data-tool-metadata-driven); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can always directly update the control table by adding or removing the object to be copied or changing the copy behavior for each table. We also create UI experience in copy data tool to ease the journey of editing the control table.

1. Right-click the top-level pipeline: **MetadataDrivenCopyTask_xxx_TopLevel**, and then select **Edit control table**.

   ![Edit control table1](<../../_media/edit_control_table_d7ab7a.png>)

2. Select rows from the control table to edit.

   ![Edit control table2](<../../_media/edit_control_table_select_tables_256d1f.png>)

3. Go throughput the copy data tool, and it will come up with a new SQL script for you. Rerun the SQL script to update your control table.

   ![Edit control table3](<../../_media/edit_control_table_create_script_8797d7.png>)

   > **Note**
   > The pipeline will NOT be redeployed. The new created SQL script help you to update the control table only.
