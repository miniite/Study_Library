---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_rest/07_Mapping_data_flow_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-rest"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data from and to a REST endpoint by using Azure Data Factory - Mapping data flow properties

[← Copy Activity properties](<06_Copy_Activity_properties.md>) · [Sample data flow script →](<08_Sample_data_flow_script.md>) · section 7/10 of [Copy and transform data from and to a REST endpoint by using Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/10)** - Learn how to use Copy Activity to copy data and use Data Flow to transform data from a cloud or on-premises REST source to supported sink data stores, or from supported source data store to a REST sink in Azure Data Factory or Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-rest](https://learn.microsoft.com/en-us/azure/data-factory/connector-rest); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

REST is supported in data flows for both integration datasets and inline datasets.

### Source transformation

| Property | Description | Required |
|:--- |:--- |:--- |
| requestMethod | The HTTP method. Allowed values are **GET** and **POST**. | Yes |
| relativeUrl | A relative URL to the resource that contains the data. When this property isn't specified, only the URL that's specified in the linked service definition is used. The HTTP connector copies data from the combined URL: `[URL specified in linked service]/[relative URL specified in dataset]`. | No |
| additionalHeaders | Other HTTP request headers. | No |
| httpRequestTimeout | The time-out (the **TimeSpan** value) for the HTTP request to get a response. This value is the time-out to get a response, not the time-out to read response data. The default value is **00:01:40**.  | No |
| requestInterval | The interval time between different requests in millisecond. Request interval value should be a number between [10, 60000]. |  No |
| QueryParameters.*request_query_parameter* OR QueryParameters['request_query_parameter'] | "request_query_parameter" is user-defined, which references one query parameter name in the next HTTP request URL. | No |

### Sink transformation

| Property | Description | Required |
|:--- |:--- |:--- |
| additionalHeaders | Other HTTP request headers. | No |
| httpRequestTimeout | The time-out (the **TimeSpan** value) for the HTTP request to get a response. This value is the time-out to get a response, not the time-out to write the data. The default value is **00:01:40**.  | No |
| requestInterval | The interval time between different requests in millisecond. Request interval value should be a number between [10, 60000]. |  No |
| httpCompressionType | HTTP compression type to use while sending data with Optimal Compression Level. Allowed values are **none** and **gzip**. | No |
| writeBatchSize | Number of records to write to the REST sink per batch. The default value is 10000. | No |

You can set the delete, insert, update, and upsert methods as well as the relative row data to send to the REST sink for CRUD operations.

![Screenshot of the data flow REST sink.](<../../_media/data_flow_sink_926183.png>)
