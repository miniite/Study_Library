---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/tumbling_window_trigger_dependency/04_Monitor_dependencies"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tumbling-window-trigger-dependency"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a tumbling window trigger dependency - Monitor dependencies

[← Usage scenarios and examples](<03_Usage_scenarios_and_examples.md>) · [overview ↑](<_index.md>) · section 4/4 of [Create a tumbling window trigger dependency](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to create dependency on a tumbling window trigger in Azure Data Factory and Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tumbling-window-trigger-dependency](https://learn.microsoft.com/en-us/azure/data-factory/tumbling-window-trigger-dependency); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can monitor the dependency chain and the corresponding windows from the trigger run monitoring page. Go to **Monitoring** > **Trigger Runs**. If a tumbling window trigger has dependencies, the trigger name bears a hyperlink to a dependency monitoring view.

![Screenshot that shows Monitor trigger runs.](<../../_media/tumbling_window_dependency_07_78917e.png>)

Click through the trigger name to view trigger dependencies. The pane on the right shows trigger run information such as the run ID, window time, and status.

![Screenshot that shows the Monitor dependencies list view.](<../../_media/tumbling_window_dependency_08_4cb5a3.png>)

You can see the status of the dependencies and windows for each dependent trigger. If one of the dependencies triggers fails, you must successfully rerun it for the dependent trigger to run.

A tumbling window trigger waits on dependencies for _seven days_ before timing out. After seven days, the trigger run fails.

> **Note**
> A tumbling window trigger can't be canceled while it's in the **Waiting on dependency** state. The dependent activity must finish before the tumbling window trigger can be canceled. This restriction is by design to ensure that dependent activities can complete once they're started. It also helps to reduce the likelihood of unexpected results.

For a more visual way to view the trigger dependency schedule, select the Gantt view.

![Screenshot that shows a monitor dependencies Gantt chart.](<../../_media/tumbling_window_dependency_09_606b1b.png>)

Transparent boxes show the dependency windows for each downstream-dependent trigger. Solid-colored boxes shown in the preceding image show individual window runs. Here are some tips for interpreting the Gantt chart view:

* Transparent boxes render blue when dependent windows are in a **Pending** or **Running** state.
* After all windows succeed for a dependent trigger, the transparent box turns green.
* Transparent boxes render red when a dependent window fails. Look for a solid red box to identify the failure window run.

To rerun a window in the Gantt chart view, select the solid color box for the window. An action pane pops up with information and rerun options.

## Related content

- [Create a tumbling window trigger](<../how_to_create_tumbling_window_trigger/_index.md>)
