---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/transform_data_using_script/03_Configure_the_Script_activity_usin"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-script"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data by using the Script activity in Azure Data Factory or Synapse Analytics - Configure the Script activity using UI

[← Activity output](<02_Activity_output.md>) · [overview ↑](<_index.md>) · section 3/3 of [Transform data by using the Script activity in Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Explains how to use the Script Activity to transform data in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-script](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-script); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Inline script

![Screenshot showing the UI to configure an inline script.](<../../_media/inline_script_d70a5a.png>)

Inline scripts integrate well with Pipeline CI/CD since the script is stored as part of the pipeline metadata.

> **Tip**
> When you define parameters in a Script activity, you must explicitly reference each parameter in the query text to pass it at runtime.  
> 
> For example:
> 
> ```json
> {
>   "type": "Script",
>   "typeProperties": {
>     "scripts": [
>       {
>         "type": "Query",
>         "text": "EXEC dbo.my_procedure @param1 = @param1",
>         "parameters": [
>           {
>             "name": "param1",
>             "type": "String",
>             "value": {
>               "value": "@pipeline().parameters.myValue",
>               "type": "Expression"
>             },
>             "direction": "Input"
>           }
>         ]
>       }
>     ]
>   }
> }
> ```

### Logging

![Screenshot showing the UI for the logging settings for a script.](<../../_media/logging_settings_da7884.png>)

Logging options:

- _Disable_ - No execution output is logged.
- _Activity output_ - The script execution output is appended to the activity output. Downstream activities can then consume it. The output size is limited to 4 MB.  
- _External storage_ - Persists output to storage.  Use this option if the output size is greater than 2 MB or you would like to explicitly persist the output on your storage account.
 
> **Note**
> **Billing** - The Script activity will be [billed](https://azure.microsoft.com/pricing/details/data-factory/data-pipeline/) as **Pipeline activities**.

## Related content

See the following articles that explain how to transform data in other ways:

* [Hive activity](<../transform_data_using_hadoop_hive.md>)
* [Pig activity](<../transform_data_using_hadoop_pig.md>)
* [MapReduce activity](<../transform_data_using_hadoop_map_reduce.md>)
* [Hadoop Streaming activity](<../transform_data_using_hadoop_streaming.md>)
* [Spark activity](<../transform_data_using_spark.md>)
* [.NET custom activity](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-dotnet-custom-activity)
* [Stored procedure activity](<../transform_data_using_stored_procedure.md>)
