---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/tutorial_pipeline_failure_error_handling/03_Conditional_execution"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-pipeline-failure-error-handling"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Errors and Conditional execution - Conditional execution

[← Error Handling](<02_Error_Handling.md>) · [Common patterns →](<04_Common_patterns.md>) · section 3/4 of [Errors and Conditional execution](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Understand how pipeline failure status and error message are determined
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-pipeline-failure-error-handling](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-pipeline-failure-error-handling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

As we develop more complicated and resilient pipelines, it's sometimes required to introduced conditional executions to our logic: execute a certain activity only if certain conditions are met. The use cases are plenty, for instance:

* run a follow-up activity, such as sending an email notification, if previous copy jobs succeeded
* run an error handling job, if any of the previous activities failed
* proceed to the next step if either the activity itself or its corresponding error handling activity succeeds
* etc.

Here we explain some common logics and how to implement them in ADF.

### Single activity
Here are some common patterns following a single activity. We can use these patterns as building blocks to construct complicated work flows.

#### Error handling
The pattern is the most common condition logic in ADF. An error handling activity is defined for the "Upon Failure" path, and will be invoked if the main activity fails. It should be incorporated as best practice for all mission critical steps that needs fall-back alternatives or logging.

![Screenshot showcasing error handling for mission critical steps.](<../../_media/conditional_simple_1_4d4b39.png>)

#### Best effort steps
Certain steps, such as informational logging, are less critical, and their failures shouldn't block the whole pipeline. In such cases, we should adopt the best effort strategies: adding next steps to the "Upon Completion" path, to unblock the work flow.

![Screenshot showcasing best effort attempt to log.](<../../_media/conditional_simple_2_c8b9f1.png>)

### And
First and most common scenarios are conditional "and": continue the pipeline if and only if the previous activities succeed. For instance, you could have multiple copy activities that need to succeed first before moving onto next stage of data processing. In ADF, the behavior can be achieved easily: declare multiple dependencies for the next step. Graphically, that means multiple lines pointing into the next activity. You can choose either "Upon Success" path to ensure the dependency have succeeded, or "Upon Completion" path to allow best effort execution.

Here, the follow-up wait activity will only execute when both web activities were successful.

![Screenshot showcasing pipeline proceeds only if both web activities succeed.](<../../_media/conditional_and_1_9d6d26.png>)

And here, the follow-up wait activity executes when _ActivitySucceeded_ passes and _ActivityFailed_ completed. Note, with "Upon Success" path  _ActivitySucceeded_ has to succeed, whereas _ActivityFailed_ on the "Upon Completion" path runs with best effort, that is, might fail.

![Screenshot showcasing pipeline proceeds when first web activity succeeds and second web activity completes.](<../../_media/conditional_and_2_d4164d.png>)

### Or
Second common scenarios are conditional "or": run an activity if any of the dependencies succeeds or fails. Here we need to use "Upon Completion" paths, [If Condition activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_if_condition_activity/_index.md>) and [expression language](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_expression_language_functions/_index.md>).

Before we dive deep into code, we need to understand one more thing. After an activity ran and completed, you can reference its status with _@activity('ActivityName').Status_. It's either "Succeeded"_ or _"Failed"_. We use this property to build conditional or logic.

#### Shared error handling logging step
In some cases, you might want to invoke a shared error handling or logging step, if any of the previous activities failed. You can build your pipeline like this:
* run multiple activities in parallel
* add an if condition to contain the error handling steps, in True branch
* connect activities to the condition activity using _"Upon Completion"_ path
* logical expression for condition activity reads 
```json
@or(equals(activity('ActivityFailed').Status, 'Failed'), equals(activity('ActivitySucceeded').Status, 'Failed'))
```
* Note: you need concatenated or if you have more than two dependency activities, for instance, 
```json
@or(or(equals(activity('ActivityFailed').Status, 'Failed'), equals(activity('ActivitySucceeded1').Status, 'Failed')),equals(activity('ActivitySucceeded1').Status, 'Failed'))
```

![Screenshot showcasing how to execute a shared error handling step if any of the previous activities failed.](<../../_media/conditional_or_1_43fd0e.png>)

#### Greenlight if any activity succeeded
When all your activities are best effort, you might want to proceed to next step if any of the previous activities succeeded. You can build your pipeline like this:
* run multiple activities in parallel
* add an if condition to contain next steps, in True branch
* connect activities to the condition activity using _"Upon Completion"_ path
* logical expression for condition activity reads 
```json
@or(equals(activity('ActivityFailed').Status, 'Succeeded'), equals(activity('ActivitySucceeded').Status, 'Succeeded'))
```
* Note: the graph looks exactly like the previous scenario. The only difference is the expression language used

![Screenshot showcasing pipeline proceeds to next step if any of the activities pass.](<../../_media/conditional_or_2_36da9a.png>)

### Complex scenarios
#### All activities need to succeed to proceed
The pattern is a combination of two: conditional and + error handling. The pipeline proceeds to next steps if all proceeding activities succeed, or else it runs a shared error logging step. You can build the pipeline like this:
* run multiple activities in parallel
* add an if condition. Add next steps in True branch, and add error handling code in False branch
* connect activities to the condition activity using _"Upon Completion"_ path
* logical expression for condition activity reads 
```json
@and(equals(activity('ActivityFailed').Status, 'Succeeded'), equals(activity('ActivitySucceeded').Status, 'Succeeded'))
```

![Screenshot showcasing pipeline proceeds to next step if any of the activities pass, or else runs error handling code.](<../../_media/conditional_complex_1_e7099d.png>)
