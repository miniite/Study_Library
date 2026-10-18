---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/transform_data_using_script/01_Syntax_details"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-script"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data by using the Script activity in Azure Data Factory or Synapse Analytics - Syntax details

[← overview](<_index.md>) · [Activity output →](<02_Activity_output.md>) · section 1/3 of [Transform data by using the Script activity in Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Explains how to use the Script Activity to transform data in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-script](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-script); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Here's the JSON format for defining a Script activity: 

```json
{ 
   "name": "<activity name>", 
   "type": "Script", 
   "linkedServiceName": { 
      "referenceName": "<name>", 
      "type": "LinkedServiceReference" 
    }, 
   "typeProperties": { 
      "scripts" : [ 
         { 
            "text": "<Script Block>", 
            "type": "<Query> or <NonQuery>", 
            "parameters":[ 
               { 
                  "name": "<name>", 
                  "value": "<value>", 
                  "type": "<type>", 
                  "direction": "<Input> or <Output> or <InputOutput>", 
                  "size": 256 
               }, 
               ... 
            ] 
         }, 
         ... 
      ],     
         ... 
         ] 
      }, 
      "scriptBlockExecutionTimeout": "<time>",  
      "logSettings": { 
         "logDestination": "<ActivityOutput> or <ExternalStore>", 
         "logLocationSettings":{ 
            "linkedServiceName":{ 
               "referenceName": "<name>", 
               "type": "<LinkedServiceReference>" 
            }, 
            "path": "<folder path>" 
         } 
      } 
    } 
} 
```

The following table describes these JSON properties:

|Property name  |Description  |Required  |
|---------|---------|---------|
|name     |The name of the activity.          |Yes         |
|type     |The type of the activity, set to "Script".          |Yes         |
|typeProperties     |Specify properties to configure the Script Activity.          |Yes         |
|linkedServiceName     |The target database the script runs on. It should be a reference to a linked service.          |Yes         |
|scripts     |An array of objects to represent the script.          |No         |
|scripts.text     |The plain text of a block of queries.        |No         |
|scripts.type     |The type of the block of queries. It can be Query or NonQuery. Default: Query.         |No         |
|scripts.parameter     |The array of parameters of the script.          |No         |
|scripts.parameter.name     |The name of the parameter.          |No         |
|scripts.parameter.value     |The value of the parameter.          |No         |
|scripts.parameter.type     |The data type of the parameter. The type is logical type and follows type mapping of each connector.         |No         |
|scripts.parameter.direction     |The direction of the parameter. It can be Input, Output, InputOutput. The value is ignored if the direction is Output. ReturnValue type isn't supported. Set the return value of SP to an output parameter to retrieve it.          |No         |
|scripts.parameter.size     |The max size of the parameter. Only applies to Output/InputOutput direction parameter of type string/byte[].          |No         |
|scriptBlockExecutionTimeout    |The wait time for the script block execution operation to complete before it times out.        |No         |
|logSettings     |The settings to store the output logs. If not specified, script log is disabled.          |No         |
|logSettings.logDestination     |The destination of log output. It can be ActivityOutput or ExternalStore. Default: ActivityOutput.          |No         |
|logSettings.logLocationSettings     |The settings of the target location if logDestination is ExternalStore.          |No         |
|logSettings.logLocationSettings.linkedServiceName     |The linked service of the target location. Only blob storage is supported.          |No         |
|logSettings.logLocationSettings.path     |The folder path under which to store logs.          |No         |
