---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/control_flow_azure_function_activity/03_Azure_Function_activity"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-azure-function-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Function activity in Azure Data Factory - Azure Function activity

[← Azure Function linked service](<02_Azure_Function_linked_service.md>) · [Routing and queries →](<04_Routing_and_queries.md>) · section 3/5 of [Azure Function activity in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to use the Azure Function activity to run an Azure Function in an Azure Data Factory or Azure Synapse Analytics pipeline
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-azure-function-activity](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-azure-function-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| **Property**   | **Description**                                              | **Allowed values**                                          | **Required**                  |
| -------------- | ------------------------------------------------------------ | ----------------------------------------------------------- | ----------------------------- |
| Name           | Name of the activity in the pipeline                         | String                                                      | Yes                           |
| Type           | Type of activity is "AzureFunctionActivity"                  | String                                                      | Yes                           |
| Linked service | The Azure Function linked service for the corresponding Azure Function App | Linked service reference                                    | Yes                           |
| Function name  | Name of the function in the Azure Function App that this activity calls | String                                                      | Yes                           |
| Method         | REST API method for the function call                        | String Supported Types: "GET", "POST", "PUT"                | Yes                           |
| Header         | Headers that are sent to the request. For example, to set the language and type on a request: "headers": { "Accept-Language": "en-us", "Content-Type": "application/json" } | String (or expression with resultType of string)            | No                            |
| Body           | Body that is sent along with the request to the function API method | String (or expression with resultType of string) or object. | Required for PUT/POST methods |

See the schema of the request payload in [Request payload schema](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_web_activity/04_Authentication.md#request-payload-schema>) section.
