---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/tutorial_operationalize_pipelines"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-operationalize-pipelines"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deliver service level agreement for data pipelines

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-operationalize-pipelines)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about how to deliver service level agreements for data pipelines
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-operationalize-pipelines](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-operationalize-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/no_3f0268.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

Azure Data Factory is loved and trusted by corporations around the world. As Azure's native cloud ETL service for scale-out server-less data integration and data transformation, it's widely used to implement Data Pipelines to prepare, process, and load data into enterprise data warehouse or data lake.

Once data pipelines are published, either through [continuous integration and delivery (CI/CD)](<../13_Authoring_Deployment_and_Scenarios/continuous_integration_delivery/_index.md>) in Git mode or directly in live mode, they typically run on autopilot. They may run on a pre-defined timetable, with a [Schedule Trigger](<../06_Control_Flow_Parameters_and_Triggers/how_to_create_schedule_trigger/_index.md>) or a [Tumbling Window Trigger](<../06_Control_Flow_Parameters_and_Triggers/how_to_create_tumbling_window_trigger/_index.md>), or they may run in an event driven architecture, with a [Storage Event Trigger](<../06_Control_Flow_Parameters_and_Triggers/how_to_create_event_trigger/_index.md>) or a [Custom Event Trigger](<../06_Control_Flow_Parameters_and_Triggers/how_to_create_custom_event_trigger/_index.md>). They're entrusted with mission critical workloads, preparing data for business reports or data analytics and machine learning projects.

## Preemptive warnings for long-running jobs

There are two major challenges delivering service level agreements (SLAs) for these data pipelines:

* Compute environment for activities, for instance SQL for a Stored Procedure activity, may throttle, slowing down the whole data pipeline and jeopardizing pipeline SLA.
* Pipeline developers aren't always actively monitoring the factory, and proactively seeking out long running pipelines that will miss SLAs.

To address these issues, when configured properly, pipeline runs emit _Elapsed Time Pipeline Run_ metrics in cases of missing SLA. Combined with [Data Factory Alerts](https://learn.microsoft.com/en-us/azure/data-factory/monitor-metrics-alerts#data-factory-alerts), we empower data pipelines developers to better deliver SLAs to their customers: you tell us how long a pipeline should run, and we'll notify you, proactively, when the pipeline runs longer than expected.

For each pipeline you want to create alerts on, during authoring phase, go to pipeline settings, by clicking on the blank space in the pipeline canvas.

![Screenshot showing how to specify expected run duration for a pipeline.](<../_media/elapsed_time_1_set_up_7d4633.png>)

Under __Settings__ tab, check Elapsed time metric, and specify expected pipeline run duration, with format `D.HH:MM:SS`. We strongly recommend you to set it to your business SLA, the amount of time that the pipeline can take to meet your business needs. Once a pipeline duration exceeds this setting, Data Factory will log an _Elapsed Time Pipeline Run_ metric (metric ID: `PipelineElapsedTimeRuns`) in Azure Monitor. In other words, you'll get notified about long running pipelines _preemptively_, before the pipeline eventually finishes.

We understand some pipelines will naturally take more time to finish than others, since they have more steps, or move more data. There isn't any one-size-fit-all definition for long running pipelines. We kindly ask you to define the threshold for every pipeline that you need a SLA on. And when logging the metric for a particular pipeline, we'll compare to its user-defined setting for expected run duration.

> **Note**
> This is a per pipeline opt in feature. No metric will ever be logged for a pipeline, if no expected run duration is specified for the aforementioned pipeline.

Follow the steps to set up [Data Factory Alerts](https://learn.microsoft.com/en-us/azure/data-factory/monitor-metrics-alerts#data-factory-alerts) on the metric. Your engineers will get notified to intervene and take steps to meet the SLAs, through emails or SMSs.

## Related content

[Data Factory metrics and alerts](https://learn.microsoft.com/en-us/azure/data-factory/monitor-metrics-alerts)

[Monitor Visually](<monitor_visually/05_Alerts.md#alerts>)
