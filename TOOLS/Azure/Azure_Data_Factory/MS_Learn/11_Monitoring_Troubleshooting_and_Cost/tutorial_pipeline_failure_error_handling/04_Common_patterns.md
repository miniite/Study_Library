---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/tutorial_pipeline_failure_error_handling/04_Common_patterns"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-pipeline-failure-error-handling"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Errors and Conditional execution - Common patterns

[← Conditional execution](<03_Conditional_execution.md>) · [overview ↑](<_index.md>) · section 4/4 of [Errors and Conditional execution](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Understand how pipeline failure status and error message are determined
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-pipeline-failure-error-handling](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-pipeline-failure-error-handling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Try-Catch-Proceed 
The pattern is equivalent to try catch block in coding. An activity might fail in a pipeline. When it fails, customer needs to run an error handling job to deal with it. However, the single activity failure shouldn't block next activities in the pipeline. For instance, I attempt to run a copy job, moving files into storage. However it might fail half way through. And in that case, I want to delete the partially copied, unreliable files from the storage account (my error handling step). But I'm OK to proceed with other activities afterwards.

To set up the pattern:

* Add first activity
* Add error handling to the UponFailure path
* Add second activity, but don't connect to the first activity
* Connect both UponFailure and UponSkip paths from the error handling activity to the second activity

> **Note**
> Each path (UponSuccess, UponFailure, and UponSkip) can point to any activity. Multiple paths can point to the same activity. For example, UponSuccess and UponSkip can both point to one activity while UponFailure points to a different one.

![Screenshot showcasing pipeline with try catch block.](<../../_media/error_handling_1_try_catch_2832d6.png>)

Error Handling job runs only when First Activity fails. Next Activity will run regardless if First Activity succeeds or not.

### Generic error handling
Commonly, we have multiple activities running sequentially in the pipeline. If any fails, I need to run an error handling job to clear the state, and/or log the error. For instance, I have sequential copy activities in the pipeline. If any of these fails, I need to run a script job to log the pipeline failure.

To set up the pattern:

* Build sequential data processing pipeline
* Add generic error handling step to the end of the pipeline
* Connect both UponFailure and UponSkip paths from the last activity to the error handling activity

![Screenshot showcasing pipeline with generic error handling in a pipeline with no branching.](<../../_media/error_handling_3_generic_no_branching_2ad716.png>)

The last step, Generic Error Handling, will only run if any of the previous activities fails. It will not run if they all succeed.

You can add multiple activities for error handling.

![Screenshot showcasing pipeline with generic error handling in a pipeline with no branching and multiple activities.](<../../_media/error_handling_4_generic_no_branching_mu_4d6e3d.png>)

## Related content

[Data Factory metrics and alerts](https://learn.microsoft.com/en-us/azure/data-factory/monitor-metrics-alerts)

[Monitor Visually](<../monitor_visually/05_Alerts.md#alerts>)
