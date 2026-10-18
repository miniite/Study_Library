---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/transform_data_using_script/02_Activity_output"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-script"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data by using the Script activity in Azure Data Factory or Synapse Analytics - Activity output

[← Syntax details](<01_Syntax_details.md>) · [Configure the Script activity using UI →](<03_Configure_the_Script_activity_usin.md>) · section 2/3 of [Transform data by using the Script activity in Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Explains how to use the Script Activity to transform data in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-script](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-script); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Sample output:
```json
{ 
    "resultSetCount": 2, 
    "resultSets": [ 
        { 
            "rowCount": 10, 
            "rows":[ 
                { 
                    "<columnName1>": "<value1>", 
                    "<columnName2>": "<value2>", 
                    ... 
                } 
            ] 
        }, 
        ... 
    ], 
    "recordsAffected": 123, 
    "outputParameters":{ 
        "<parameterName1>": "<value1>", 
        "<parameterName2>": "<value2>" 
    }, 
    "outputLogs": "<logs>", 
    "outputLogsLocation": "<folder path>", 
    "outputTruncated": true, 
    ... 
} 
```

|Property name  |Description  |Condition  |
|---------|---------|---------|
|resultSetCount     |The count of result sets returned by the script.           |Always         |
|resultSets     |The array that contains all the result sets.           |Always          |
|resultSets.rowCount      |Total rows in the result set.         |Always          |
|resultSets.rows      |The array of rows in the result set.           |Always         |
|recordsAffected      |The row count of affected rows by the script.         |If scriptType is NonQuery         |
|outputParameters     |The output parameters of the script.         |If parameter type is Output or InputOutput.          |
|outputLogs     |The logs written by the script, for example, print statement.         |If connector supports log statement and enableScriptLogs is true and logLocationSettings isn't provided.          |
|outputLogsPath     |The full path of the log file.         |If enableScriptLogs is true and logLocationSettings is provided.          |
|outputTruncated     |Indicator of whether the output exceeds the limits and get truncated.          |If output exceeds the limits.         |

> **Note**
> - The output is collected every time a script block is executed. The final output is the merged result of all script block outputs. The output parameter with same name in different script block will get overwritten. 
> - Since the output has size / rows limitation, the output will be truncated in the following order: logs -> parameters -> rows. This applies to a single script block, which means the output rows of next script block won’t evict previous logs. 
> - Any error caused by log won’t fail the activity. 
> - For consuming activity output resultSets in down stream activity, refer to the [Lookup activity result documentation](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/04_Use_the_Lookup_activity_result.md#use-the-lookup-activity-result>).
> - Use outputLogs when you're using 'PRINT' statements for logging purpose. If query returns resultSets, it will be available in the activity output and will be limited to 5000 rows/ 4MB size limit.
