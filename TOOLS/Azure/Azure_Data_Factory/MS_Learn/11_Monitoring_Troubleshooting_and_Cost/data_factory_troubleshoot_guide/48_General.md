---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/data_factory_troubleshoot_guide/48_General"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot Azure Data Factory and Synapse pipelines - General

[← Web activity](<47_Web_activity.md>) · [overview ↑](<_index.md>) · section 48/48 of [Troubleshoot Azure Data Factory and Synapse pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 48/48)** - Learn how to troubleshoot external control activities in Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### REST continuation token NULL error

**Error message:** {\"token\":null,\"range\":{\"min\":\..}

**Cause:** When querying across multiple partitions/pages, backend service  returns continuation token in JObject format with 3 properties: **token, min and max key ranges**,  for instance, {\"token\":null,\"range\":{\"min\":\"05C1E9AB0DAD76\",\"max":\"05C1E9CD673398"}}). Depending on source data, querying can result 0 indicating missing token though there is more data to fetch.

**Recommendation:** When the continuationToken is non-null, as the string {\"token\":null,\"range\":{\"min\":\"05C1E9AB0DAD76\",\"max":\"05C1E9CD673398"}}, it is required  to call queryActivityRuns API again with the continuation token from the previous response. You need to pass the full string for the query API again. The activities will be returned in the subsequent pages for the query result. You should ignore that there is empty array in this page, as long as the full continuationToken value != null, you need continue querying. For more details, please refer to [REST api for pipeline run query.](https://learn.microsoft.com/en-us/rest/api/datafactory/activity-runs/query-by-pipeline-run) 

### Activity stuck issue

When you observe that the activity is running much longer than your normal runs with barely no progress, it may happen to be stuck. You can try canceling it and retry to see if it helps. If it's a copy activity, you can learn about the performance monitoring and troubleshooting from [Troubleshoot copy activity performance](<../../05_Connectors_and_Data_Movement/copy_activity_performance_troubleshooting/_index.md>); if it's a data flow, learn from [Mapping data flows performance](<../../07_Mapping_Data_Flows_and_Transforms/concepts_data_flow_performance.md>) and tuning guide.

### Payload is too large

**Error message:** `The payload including configurations on activity/dataSet/linked service is too large. Please check if you have settings with very large value and try to reduce its size.`

**Cause:** The payload for each activity run includes the activity configuration, the associated dataset(s), and linked service(s) configurations if any, and a small portion of system properties generated per activity type. The limit of such payload size is 896 KB as mentioned in the Azure limits documentation for [Data Factory](https://learn.microsoft.com/en-us/azure/data-factory/../azure-resource-manager/management/azure-subscription-service-limits#azure-data-factory-limits) and [Azure Synapse Analytics](https://learn.microsoft.com/en-us/azure/data-factory/../azure-resource-manager/management/azure-subscription-service-limits#azure-synapse-analytics-limits).

**Recommendation:** You hit this limit likely because you pass in one or more large parameter values from either upstream activity output or external, especially if you pass actual data across activities in control flow. Check if you can reduce the size of large parameter values, or tune your pipeline logic to avoid passing such values across activities and handle it inside the activity instead.

### Unsupported compression causes files to be corrupted

**Symptoms**: You try to unzip a file that is stored in a blob container. A single copy activity in a pipeline has a source with the compression type set to "deflate64" (or any unsupported type). This activity runs successfully and produces the text file contained in the zip file. However, there is a problem with the text in the file, and this file appears corrupted. When this file is unzipped locally, it is fine.

**Cause**: Your zip file is compressed by the algorithm of "deflate64", while the internal zip library of Azure Data Factory only supports "deflate". If the zip file is compressed by the Windows system and the overall file size exceeds a certain number, Windows will use "deflate64" by default, which is not supported in Azure Data Factory. On the other hand, if the file size is smaller or you use some third party zip tools that support specifying the compress algorithm, Windows will use "deflate" by default.

> **Tip**
> Actually, both [Binary format in Azure Data Factory and Synapse Analytics](<../../05_Connectors_and_Data_Movement/format_binary/_index.md>) and [Delimited text format in Azure Data Factory and Azure Synapse Analytics](<../../05_Connectors_and_Data_Movement/format_delimited_text/_index.md>) clearly state that the "deflate64" format is not supported in Azure Data Factory.

### Execute Pipeline passes array parameter as string to the child pipeline

**Error message:** `Operation on target ForEach1 failed: The execution of template action 'MainForEach1' failed: the result of the evaluation of 'foreach' expression '@pipeline().parameters.<parameterName>' is of type 'String'. The result must be a valid array.`

**Cause:** Even if in the Execute Pipeline you create the parameter of type array, as shown in the below image, the pipeline will fail.

![Screenshot showing the parameters of the Execute Pipeline activity.](<../../_media/parameter_type_array_2551cf.png>)

This is due to the fact that the payload is passed from the parent pipeline to the child as string. We can see it when we check the input passed to the child pipeline.

![Screenshot showing the input type string.](<../../_media/input_type_string_88709f.png>)

**Recommendation:** To solve the issue we can leverage the create array function as shown in the below image.

![Screenshot showing how to use the create array function.](<../../_media/create_array_function_d8d3be.png>)

Then our pipeline will succeed. And we can see in the input box that the parameter passed is an array.

![Screenshot showing input type array.](<../../_media/input_type_array_f87ea8.png>)

## Related content

For more troubleshooting help, try these resources:

* [Data Factory blog](https://techcommunity.microsoft.com/t5/azure-data-factory-blog/bg-p/AzureDataFactoryBlog)
* [Data Factory feature requests](https://learn.microsoft.com/en-us/answers/topics/azure-data-factory.html)
* [Stack Overflow forum for Data Factory](https://stackoverflow.com/questions/tagged/azure-data-factory)
* [X information about Data Factory](https://x.com/hashtag/DataFactory)
* [Microsoft Q&A question page](https://learn.microsoft.com/en-us/answers/topics/azure-data-factory.html)
