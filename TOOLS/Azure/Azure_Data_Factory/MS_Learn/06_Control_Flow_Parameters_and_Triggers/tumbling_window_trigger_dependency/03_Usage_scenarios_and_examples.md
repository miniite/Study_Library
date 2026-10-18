---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/tumbling_window_trigger_dependency/03_Usage_scenarios_and_examples"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tumbling-window-trigger-dependency"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a tumbling window trigger dependency - Usage scenarios and examples

[← Tumbling window self-dependency properties](<02_Tumbling_window_self_dependency_pr.md>) · [Monitor dependencies →](<04_Monitor_dependencies.md>) · section 3/4 of [Create a tumbling window trigger dependency](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to create dependency on a tumbling window trigger in Azure Data Factory and Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tumbling-window-trigger-dependency](https://learn.microsoft.com/en-us/azure/data-factory/tumbling-window-trigger-dependency); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following scenarios show the use of tumbling window dependency properties. In these examples, the yellow windows need to complete successfully before the next trigger can fire, and the dashed lines connect them to the window that will fire once they complete.

### Dependency offset

![Diagram that shows an offset example.](<../../_media/tumbling_window_dependency_02_e08866.png>)

In these examples, the 10-11 run for trigger A depends on a run from trigger B (highlighted in yellow.) When trigger B successfully completes, trigger A will start.

This dependancy can be concurrent (they can be at the same time), or they can be offset (trigger B that runs at a different time than trigger A.) 

In the first example, the 10-11 timeframe trigger A has a concurrent dependancy on the 10-11 trigger B, so there's an offset of 0.

In the second example, the 10-11 timeframe trigger A has an offset dependancy on the 9-10 trigger B, so there's an offset of -1 hour.

### Dependency size

![Diagram that shows a size example.](<../../_media/tumbling_window_dependency_03_800717.png>)

In these examples, the 10-11 run for trigger A depends on a run from trigger B (highlighted in yellow.) When trigger B successfully completes, trigger A will start.

The size of the dependancy window can be different than the size of the dependant window.

In the first example, the 10-11 timeframe trigger A has an offset dependancy on the 9-10 trigger B. The offset is -1 hour, and the size is _unspecified_ because the size of the dependancy window is the same size as the trigger window.

In the second example, the 10-11 timeframe trigger A has an offset dependancy on the 9-11 trigger B, so there's an offset of -1 hour and a size of 2 hours.

### Self-dependency

![Diagram that shows a self-dependency example.](<../../_media/tumbling_window_dependency_04_cefd90.png>)

In these examples, the 10-11 run for trigger A depends on the previous runs for trigger A. When the specified windows from trigger A successfully complete, the next A trigger will begin.

In the first example, the 10-11 timeframe trigger A has an offset dependancy on the 9-10 trigger A, so there's an offset of -1 hour and a size of _unspecified_ because the size of the dependancy window is the same size as the trigger window.

In the second example, the 10-11 timeframe trigger A has an offset dependancy on the 8-10 trigger A, so there's an offset of -1 hour and a size of 2 hours.

![Diagram that shows a self-dependency example with no gaps in the output streams.](<../../_media/tumbling_window_dependency_06_1e345b.png>)

This third example shows a daily job (rather than an hourly job) with no gaps in the output streams of the job.

The 10/2-10/3 timeframe trigger has a dependancy on the 10/1-10/2 window, and will trigger only when 10/1-10/2 completes successfully. The offset is -1 day and the size is _unspecified_, since the size of the dependancy window is the same size as the trigger window.

### Dependency on another tumbling window trigger

The following example shows a daily telemetry processing job that depends on another daily job aggregating the last seven days of output and generates seven-day rolling window streams.

![Diagram that shows a dependency example.](<../../_media/tumbling_window_dependency_05_baae6a.png>)

When trigger B's 10/1-10/8 windows successfully complete, trigger A's 10/7-10/8 trigger will start. Trigger A's dependancy has an offset of -6 days, and a size of 7 days.
