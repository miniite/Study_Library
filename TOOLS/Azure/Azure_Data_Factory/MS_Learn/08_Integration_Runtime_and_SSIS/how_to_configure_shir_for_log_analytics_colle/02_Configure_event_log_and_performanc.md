---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/how_to_configure_shir_for_log_analytics_colle/02_Configure_event_log_and_performanc"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-configure-shir-for-log-analytics-collection"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure the self-hosted integration runtime (SHIR) for log analytics collection - Configure event log and performance counter capture

[← Prerequisites + Objectives and scenarios](<01_Prerequisites_Objectives_and_scena.md>) · [View Events and Performance counter data in Log Analytics →](<03_View_Events_and_Performance_counte.md>) · section 2/3 of [Configure the self-hosted integration runtime (SHIR) for log analytics collection](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - This article describes how to instrument the self-hosted integration runtime for log analytics collection.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-configure-shir-for-log-analytics-collection](https://learn.microsoft.com/en-us/azure/data-factory/how-to-configure-shir-for-log-analytics-collection); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This step will highlight how to configure both Event viewer logs and performance counters to be sent to Log Analytics. The steps described below are common regardless of how the agent was deployed.

### Select event viewer journals

First you must collect event viewer journals relevant to the SHIR as described in the article [Collect Windows event log data sources with Log Analytics agent in Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/data-sources-windows-events).

It's important to note that when choosing the event logs using the interface, it's normal that you won't see all journals that can possibly exist on a machine. So, the two journals that we need for SHIR monitoring won't show up in this list. If you type the journal name exactly as it appears on the local virtual machine, it will be captured and sent to your Log analytics workspace.

The event journal name we must configure are:

- Connectors - Integration Runtime
- Integration Runtime

![Screenshot of the selection of the SHIR relevant logs with errors and warnings checked.](<../../_media/configure_journals_for_collection_e59fb2.png>)

> **Important**
> Leaving the **Information** level checked will increase the volume of data significantly if you have many SHIR hosts deployed and a larger number of scans. We strongly suggest you keep only Error and Warning.

### Select Performance counters

In the same configuration pane, you can click on **Windows Performance Counters** to select individual performance counters to send up to log analytics. 

> **Important**
> Keep in mind that performance counters are, by their nature, a continuous data stream. Therefore, it’s crucial that you consider the impact of data collection on the total cost of your Azure Monitor/Log Analytics deployment. Unless an allowed data ingestion budget has been granted and a constant ingestion of data has been allowed and budgeted for, gathering performance counters should only be configured for a defined period to establish a performance baseline. 

In the interface, when first configuring it, a suggested counter set will be recommended. Select those that apply to the type of performance analysis you want to perform. **%CPU** and **Available memory** are commonly monitored counters but others like **Network bandwidth consumption** can be useful in scenarios where the data volume is large, and bandwidth or execution time are constrained.

![Screenshot of the counter selection interface in the Azure portal.](<../../_media/select_counters_5c908f.png>)
