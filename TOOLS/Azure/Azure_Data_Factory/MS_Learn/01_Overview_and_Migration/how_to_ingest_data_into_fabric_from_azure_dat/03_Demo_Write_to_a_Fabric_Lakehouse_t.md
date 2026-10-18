---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/01_Overview_and_Migration/how_to_ingest_data_into_fabric_from_azure_dat/03_Demo_Write_to_a_Fabric_Lakehouse_t"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/01_Overview_and_Migration"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-ingest-data-into-fabric-from-azure-data-factory"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to ingest data into Fabric using the Azure Data Factory Copy activity - Demo: Write to a Fabric Lakehouse table with an ADF pipeline

[← Demo: Set up authentication](<02_Demo_Set_up_authentication.md>) · [Demo: Read from a Fabric Lakehouse table with an ADF pipeline →](<04_Demo_Read_from_a_Fabric_Lakehouse.md>) · section 3/4 of [How to ingest data into Fabric using the Azure Data Factory Copy activity](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to easily ingest data into Fabric using the Azure Data Factory Copy activity.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-ingest-data-into-fabric-from-azure-data-factory](https://learn.microsoft.com/en-us/azure/data-factory/how-to-ingest-data-into-fabric-from-azure-data-factory); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Source

Create a new pipeline and add a Copy activity to the pipeline canvas. From the **Source** tab of the Copy activity, select a source dataset that you want to move into a Lakehouse table. In this example, we're referencing a .csv file from an Azure Data Lake Storage (ADLS) Gen2 account.

![Screenshot showing the configuration of a Copy activity's Source settings tab with a .csv selected for the source dataset.](<../../_media/copy_activity_source_4e482b.png>)

### Sink

Navigate to the Copy activity's **Sink** tab and select the Fabric Lakehouse dataset that was created previously.

![Screenshot showing the selection of the Fabric Lakehouse dataset created previously.](<../../_media/copy_activity_sink_326de2.png>)

### Run the pipeline

Run the pipeline to move the .csv data into the Fabric Lakehouse table.

![Screenshot showing the result of running the pipeline.](<../../_media/run_pipeline_94cb85.png>)
