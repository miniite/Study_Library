---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/copy_activity_log/02_Configuration_with_Synapse_Studio"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-log"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Session log in a Copy activity - Configuration with Synapse Studio

[← Configuration with the Azure Data Factory Studio](<01_Configuration_with_the_Azure_Data.md>) · [Configuration with JSON →](<03_Configuration_with_JSON.md>) · section 2/4 of [Session log in a Copy activity](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to enable session log in a Copy activity in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-log](https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-log); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To configure Copy activity logging, first add a Copy activity to your pipeline, and then use its Settings tab to configure logging and various logging options.
![Shows how to configure logging for a Copy activity in the settings tab.](<../../_media/configure_logging_260710.png>)

To monitor the log, you can check the output of a pipeline run on the Monitoring tab of ADF Studio, under pipeline runs.  Select the run you want to monitor and then hover over the area beside the Activity name.  Icons will appear with links showing the pipeline input, output (once it’s complete), and other details.  

![Shows how to find the output of a Copy activity in Synapse Studio.](<../../_media/monitoring_with_synapse_studio_aef1f3.png>)

Select the output icon ![](<../../_media/output_icon_82a977.png>) to see details of the logging for the job, and note the logging location in the selected storage account, where you can see details of all logged activities.

![Shows the output of a Copy activity with logging enabled.](<../../_media/logging_output_01795d.png>)

See below for details of the log output format.

---
