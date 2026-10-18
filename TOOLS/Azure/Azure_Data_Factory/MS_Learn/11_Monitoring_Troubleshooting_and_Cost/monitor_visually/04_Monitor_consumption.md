---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/monitor_visually/04_Monitor_consumption"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/monitor-visually"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Visually monitor Azure Data Factory - Monitor consumption

[← Rerun pipelines and activities](<03_Rerun_pipelines_and_activities.md>) · [Alerts →](<05_Alerts.md>) · section 4/5 of [Visually monitor Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to visually monitor Azure data factories
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/monitor-visually](https://learn.microsoft.com/en-us/azure/data-factory/monitor-visually); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can see the resources consumed by a pipeline run by clicking the consumption icon next to the run. 

![Screenshot that shows where you can see the resources consumed by a pipeline.](<../../_media/monitor_consumption_1_98af22.png>)

Clicking the icon opens a consumption report of resources used by that pipeline run. 

![Screenshot of monitor consumption.](<../../_media/monitor_consumption_2_f1c6bd.png>)

You can plug these values into the [Azure pricing calculator](https://azure.microsoft.com/pricing/details/data-factory/) to estimate the cost of the pipeline run. For more information on Azure Data Factory pricing, see [Understanding pricing](https://learn.microsoft.com/en-us/azure/data-factory/pricing-concepts).

> **Note**
> These values returned by the pricing calculator is an estimate. It doesn't reflect the exact amount you will be billed by Azure Data Factory

## Gantt views

A Gantt chart is a view that allows you to see the run history over a time range. By switching to a Gantt view, you will see all pipeline runs grouped by name displayed as bars relative to how long the run took. You can also group by annotations/tags that you've create on your pipeline. The Gantt view is also available at the activity run level.

![Screenshot of an example of a Gantt chart.](<../../_media/select_gantt_06f226.png>)

The length of the bar informs the duration of the pipeline. You can also select the bar to see more details.

![Screenshot of a Gantt chart duration.](<../../_media/view_gantt_run_499598.png>)
