---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/copy_activity_monitoring/01_Monitor_visually"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-monitoring"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor copy activity - Monitor visually

[← overview](<_index.md>) · [Monitor programmatically →](<02_Monitor_programmatically.md>) · section 1/2 of [Monitor copy activity](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Learn about how to monitor the copy activity execution in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-monitoring](https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-monitoring); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Once you've created and published a pipeline, you can associate it with a trigger or manually kick off an ad hoc run. You can monitor all of your pipeline runs natively in the user experience. Learn about monitoring in general from [Visually monitor Azure Data Factory and Synapse pipelines](<../../11_Monitoring_Troubleshooting_and_Cost/monitor_visually/_index.md>).

To monitor the Copy activity run, go to the **Data Factory Studio** or **Azure Synapse Studio** UI for your service instance. On the **Monitor** tab, you see a list of pipeline runs, click the **pipeline name** link to access the list of activity runs in the pipeline run.

**Azure Data Factory**

![Monitor pipeline run](<../../_media/monitor_pipeline_run_c5593b.png>)

**Azure Synapse**

![Monitor pipeline run](<../../_media/monitor_pipeline_run_synapse_be252a.png>)

---

At this level, you can see links to copy activity input, output, and errors (if the Copy activity run fails), as well as statistics like duration/status. Clicking the **Details** button (eyeglasses) next to the copy activity name will give you deep details on your copy activity execution. 

![Monitor copy activity run](<../../_media/monitor_copy_activity_run_29133e.png>)

In this graphical monitoring view, the service presents you the copy activity execution information, including data read/written volume, number of files/rows of data copied from source to sink, throughput, the configurations applied for your copy scenario, steps the copy activity goes through with corresponding durations and details, and more. Refer to [this table](#monitor-programmatically) on each possible metric and its detailed description. 

In some scenarios, when you run a Copy activity, you'll see **"Performance tuning tips"**  at the top of the copy activity monitoring view as shown in the example. The tips tell you the bottleneck identified by the service for the specific copy run, along with suggestion on what to change to boost copy throughput. Learn more about [auto performance tuning tips](<../copy_activity_performance_troubleshooting/01_Performance_tuning_tips.md#performance-tuning-tips>).

The bottom **execution details and durations** describes the key steps your copy activity goes through, which is especially useful for troubleshooting the copy performance. The bottleneck of your copy run is the one with the longest duration. Refer to [Troubleshoot copy activity performance](<../copy_activity_performance_troubleshooting/_index.md>) on for what each stage represents and the detailed troubleshooting guidance.

**Example: Copy from Amazon S3 to Azure Data Lake Storage Gen2**

![Monitor copy activity run details](<../../_media/monitor_copy_activity_run_details_2a6d71.png>)
