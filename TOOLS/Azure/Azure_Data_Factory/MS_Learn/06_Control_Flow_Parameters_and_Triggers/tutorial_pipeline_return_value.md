---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/tutorial_pipeline_return_value"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-pipeline-return-value"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set Pipeline Return Value in Azure Data Factory and Azure Synapse Analytics

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-pipeline-return-value)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the Set Variable activity to send information from child pipeline to main pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-pipeline-return-value](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-pipeline-return-value); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

In the calling pipeline-child pipeline paradigm, you can use the [Set Variable activity](<control_flow_set_variable_activity.md>) to return values from the child pipeline to the calling pipeline. In the following scenario, we have a child pipeline through [Execute Pipeline Activity](<control_flow_execute_pipeline_activity.md>). And we want to __retrieve information from the child pipeline__, to then be used in the calling pipeline.

![Screenshot with ExecutePipeline Activity.](<../_media/pipeline_return_value_00_paradigm_09203a.png>)

Introduce pipeline return value, a dictionary of key value pairs, that allows communications between child pipelines and parent pipeline.

## Prerequisite - Calling a Child Pipeline

As a prerequisite, your design needs an [Execute Pipeline Activity](<control_flow_execute_pipeline_activity.md>) calling a child pipeline, with _Wait on Completion_ enabled on the activity.

![Screenshot setting ExecutePipeline Activity to wait for completion.](<../_media/pipeline_return_value_01_execute_pipelin_39aaab.png>)

## Configure Pipeline Return Value in Child Pipeline

We expanded the [Set Variable activity](<control_flow_set_variable_activity.md>) to include system variables _Pipeline Return Value_. You don't need to define them at pipeline level (as opposed to any other variables you use in the pipeline).

1. Search for _Set Variable_ in the pipeline Activities pane, and drag a Set Variable activity to the pipeline canvas.
1. Select the Set Variable activity on the canvas if it isn't already selected, and then its **Variables** tab, to edit its details.
1. Choose _Pipeline return value_ for variable type.
1. Select _New_ to add a new key value pair.
1. The number of key-value pairs that can be added is only limited by the size limit of the returned JSON (4 MB).

![Screenshot shows the ui for pipeline return value.](<../_media/pipeline_return_value_02_child_pipeline_f04825.png>)

There are a few options for value types, including

Type Name | Description
-------- | ----------- 
String | A constant string value. for example: 'ADF is awesome'
Expression | It allows you to reference output from previous activities. You can use string interpolation here to include in-line expression values such as ```"The value is @{guid()}"```.
Array | It expects an array of _string values_. Press "enter" key to separate values in the array
Boolean | True or False
Null | Signal place holder status; the value is constant _null_
Int | A numerical value of integer type. For example: 42
Float | A numerical value of float type. For example: 2.71828
Object | __Warning__ complicated use cases only. It allows you to embed a list of key value pairs type for the value

Value of object type is defined as follows:

``` json
[{"key": "myKey1", "value": {"type": "String", "content": "hello world"}}, 
 {"key": "myKey2", "value": {"type": "String", "content": "hi"}}
]
```

## Retrieving Value in Calling Pipeline

The pipeline return value of the child pipeline becomes the activity output of the Execute Pipeline Activity. You can retrieve the information with _@activity('Execute Pipeline1').output.pipelineReturnValue.keyName_. The use case is limitless. For instance, you can use

* An _int_ value from child pipeline to define the wait period for a [wait activity](<control_flow_wait_activity.md>).
* A _string_ value to define the URL for the [Web activity](<control_flow_web_activity/_index.md>).
* An _expression_ value payload for a [script activity](<../07_Mapping_Data_Flows_and_Transforms/transform_data_using_script/_index.md>) for logging purposes.

![Screenshot shows the calling pipeline.](<../_media/pipeline_return_value_03_calling_pipelin_ad71c2.png>)

There are two noticeable callouts in referencing the pipeline return values. 

1. With _Object_ type, you can further expand into the nested json object, such as _@activity('Execute Pipeline1').output.pipelineReturnValue.keyName.nextLevelKey_
1. With _Array_ type, you can specify the index in the list, with _@activity('Execute Pipeline1').output.pipelineReturnValue.keyName[0]_. The number is zero indexed, meaning that it starts with 0.

> **Note**
> Please make sure that the _keyName_ you are referencing exists in your child pipeline. The ADF expression builder can _not_ confirm the referential check for you.
> The Pipeline will fail if the key referenced is missing in the payload

## Special Considerations

* While you can include multiple Set Pipeline Return Value activities in a pipeline, it is important to ensure that only one of them is executed in the pipeline. 

  ![Screenshot with Pipeline Return Value and Branching.](<../_media/pipeline_return_value_04_multiple_bdb07f.png>)

  To avoid the previously described missing key problem when the calling pipeline, we encourage you to have the same list of keys for all branches in child pipeline. Consider using _null_ types for keys that don't have values, in a specific branch.

* The Azure Data Factory expression language does not directly support inline JSON objects. Instead, it's necessary to concatenate strings and expressions properly.

  For example, for the following JSON expression:
  
  ```json
  {
    "datetime": "@{utcnow()}",
    "date": "@{substring(utcnow(),0,10)}",
    "year": "@{substring(utcnow(),0,4)}",
    "month": "@{substring(utcnow(),5,2)}",
    "day": "@{substring(utcnow(),8,2)}"
  }
  ```

  An equivalent Azure Data Factory expression would be:

  ```json
  @{
    concat(
      '{',
      '"datetime": "', utcnow(), '", ',
      '"date": "', substring(utcnow(),0,10), '", ',
      '"year": "', substring(utcnow(),0,4), '", ',
      '"month": "', substring(utcnow(),5,2), '", ',
      '"day": "', substring(utcnow(),8,2), '"',
      '}'
    )
  }
  ```

## Related content

Learn about another related control flow activity:

* [Set Variable Activity](<control_flow_set_variable_activity.md>)
* [Append Variable Activity](<control_flow_append_variable_activity.md>)
