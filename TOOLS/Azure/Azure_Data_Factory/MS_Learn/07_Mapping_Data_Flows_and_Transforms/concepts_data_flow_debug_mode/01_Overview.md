---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/concepts_data_flow_debug_mode/01_Overview"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/concepts-data-flow-debug-mode"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Mapping data flow Debug Mode - Overview

[← overview](<_index.md>) · [Debug settings →](<02_Debug_settings.md>) · section 1/3 of [Mapping data flow Debug Mode](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Start an interactive debug session when building data flows with Azure Data Factory or Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/concepts-data-flow-debug-mode](https://learn.microsoft.com/en-us/azure/data-factory/concepts-data-flow-debug-mode); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Data Factory and Synapse Analytics mapping data flow's debug mode allows you to interactively watch the data shape transform while you build and debug your data flows. The debug session can be used both in Data Flow design sessions and during pipeline debug execution of data flows. To turn on debug mode, use the **Data Flow Debug** button in the top bar of data flow canvas or pipeline canvas when you have data flow activities.

![Screenshot that shows where is the Debug slider 1](<../../_media/debug_button_0e2314.png>)

![Screenshot that shows where is the Debug slider 2](<../../_media/debug_button_4_724ff9.png>)

Once you turn on the slider, you'll be prompted to select which integration runtime configuration you wish to use. If AutoResolveIntegrationRuntime is chosen, a cluster with eight cores of general compute with a default 60-minute time to live will be spun up. If you'd like to allow for more idle team before your session times out, you can choose a higher TTL setting. For more information on data flow integration runtimes, see [Integration Runtime performance](<../concepts_integration_runtime_performance.md>).

![Debug IR selection](<../../_media/debug_new_1_34a22b.png>)

When Debug mode is on, you'll interactively build your data flow with an active Spark cluster. The session closes once you turn debug off. You should be aware of the hourly charges incurred by Data Factory during the time that you have the debug session turned on.

In most cases, it's a good practice to build your Data Flows in debug mode so that you can validate your business logic and view your data transformations before publishing your work. Use the "Debug" button on the pipeline panel to test your data flow in a pipeline.

**Azure Data Factory**
![View data flow debug sessions](<../../_media/view_dataflow_debug_sessions_5ba733.png>)

**Synapse Analytics**
![View data flow debug sessions](<../../_media/view_dataflow_debug_sessions_synapse_705e04.png>)

---

> **Note**
> Every debug session that a user starts from their browser UI is a new session with its own Spark cluster. You can use the monitoring view for debug sessions shown in the previous images to view and manage debug sessions. You're charged for every hour that each debug session is executing including the TTL time.

This video clip talks about tips, tricks, and good practices for data flow debug mode.
> [!VIDEO https://learn-video.azurefd.net/vod/player?id=8e101169-59fb-4371-aa88-039304f61b53]

## Cluster status

The cluster status indicator at the top of the design surface turns green when the cluster is ready for debug. If your cluster is already warm, then the green indicator appears almost instantly. If your cluster wasn't already running when you entered debug mode, then the Spark cluster performs a cold boot. The indicator spins until the environment is ready for interactive debugging.

When you're finished with your debugging, turn the Debug switch off so that your Spark cluster can terminate and you'll no longer be billed for debug activity.
