---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/tutorial_pipeline_failure_error_handling/01_Conditional_paths"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-pipeline-failure-error-handling"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Errors and Conditional execution - Conditional paths

[← overview](<_index.md>) · [Error Handling →](<02_Error_Handling.md>) · section 1/4 of [Errors and Conditional execution](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Understand how pipeline failure status and error message are determined
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-pipeline-failure-error-handling](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-pipeline-failure-error-handling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Data Factory and Synapse Pipeline orchestration allows conditional logic and enables the user to take a different path based upon outcomes of a previous activity. Using different paths allow users to build robust pipelines and incorporates error handling in ETL/ELT logic. In total, we allow four conditional paths,

|  Name | Explanation |
|  --- | --- |
| Upon Success | (Default Pass) Execute this path if the current activity succeeded | 
| Upon Failure | Execute this path if the current activity failed | 
| Upon Completion | Execute this path after the current activity completed, regardless if it succeeded or not | 
| Upon Skip | Execute this path if the activity itself didn't run |

![Screenshot showing the four branches out of an activity.](<../../_media/pipeline_error_1_four_branches_90e4a3.png>)

You can add multiple branches following an activity, with one exception: _Upon Completion_ path can't coexist with either _Upon Success_ or _Upon Failure_ path. For each pipeline run, at most one path is activated, based on the execution outcome of the activity.
