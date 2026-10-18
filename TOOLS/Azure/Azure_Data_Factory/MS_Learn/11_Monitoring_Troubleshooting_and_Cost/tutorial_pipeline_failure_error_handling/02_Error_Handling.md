---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/tutorial_pipeline_failure_error_handling/02_Error_Handling"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-pipeline-failure-error-handling"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Errors and Conditional execution - Error Handling

[← Conditional paths](<01_Conditional_paths.md>) · [Conditional execution →](<03_Conditional_execution.md>) · section 2/4 of [Errors and Conditional execution](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Understand how pipeline failure status and error message are determined
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-pipeline-failure-error-handling](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-pipeline-failure-error-handling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Common error handling mechanism

#### Try Catch block

In this approach, customer defines the business logic, and only defines the _Upon Failure_ path to catch any error from previous activity. This approach renders pipeline succeeds, if _Upon Failure_ path succeeds.

![Screenshot showing definition and outcome of a try catch block.](<../../_media/pipeline_error_2_try_catch_definition_cb6b88.png>)

#### Do If Else block

In this approach, customer defines the business logic, and defines both the _Upon Failure_ and _Upon Success_ paths. This approach renders pipeline fails, even if _Upon Failure_ path succeeds.

![Screenshot showing definition and outcome of do if else block.](<../../_media/pipeline_error_3_do_if_else_definition_b1762c.png>)

#### Do If Skip Else block

In this approach, customer defines the business logic, and defines both the _Upon Failure_ path, and _Upon Success_ path, with a dummy _Upon Skipped_ activity attached. This approach renders pipeline succeeds, if _Upon Failure_ path succeeds.

![Screenshot showing definition and outcome of do if skip else block.](<../../_media/pipeline_error_4_do_if_skip_else_definit_64564b.png>)

### Summary table

Approach | Defines | When activity succeeds, overall pipeline shows | When activity fails, overall pipeline shows
---------------------------- | ------------------- | ------------------- | -------------------
[Try-Catch](#try-catch-block) | Only _Upon Failure_ path | Success |  Success
[Do-If-Else](#do-if-else-block) | _Upon Failure_ path + _Upon Success_ paths | Success |  Failure
[Do-If-Skip-Else](#do-if-skip-else-block) |  _Upon Failure_ path + _Upon Success_ path (with a _Dummy Upon Skip_ at the end) | Success |  Success

### How pipeline failures are determined

Different error handling mechanisms lead to different status for the pipeline: while some pipelines fail, others succeed. We determine pipeline success and failures as follows:

* Evaluate outcome for all leaves activities. If a leaf activity was skipped, we evaluate its parent activity instead
* Pipeline result is success if and only if all nodes evaluated succeed

Assuming _Upon Failure_ activity and _Dummy Upon Failure_ activity succeed,

* In [Try-Catch](#try-catch-block) approach,

  * When previous activity succeeds: node _Upon Failure_ is skipped and its parent node succeeds; overall pipeline succeeds
  * When previous activity fails: node _Upon Failure_ is enacted; overall pipeline succeeds

* In [Do-If-Else](#do-if-else-block) approach,

  * When previous activity succeeds: node _Upon Success_ succeeds and node _Upon Failure_ is skipped (and its parent node succeeds); overall pipeline succeeds
  * When previous activity fails: node _Upon Success_ is skipped and its parent node failed; overall pipeline fails

* In [Do-If-Skip-Else](#do-if-skip-else-block) approach,

  * When previous activity succeeds: node _Dummy Upon Skip_ is skipped and its parent node _Upon Success_ succeeds; the other node activity, _Upon Failure_, is skipped and its parent node succeeds; overall pipeline succeeds
  * When previous activity fails: node _Upon Failure_ succeeds and _Dummy Upon Skip_ succeeds; overall pipeline succeeds
