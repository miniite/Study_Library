---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/compute_linked_services/08_Azure_Function_linked_service"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/compute-linked-services"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute environments supported by Azure Data Factory and Synapse pipelines - Azure Function linked service

[← Azure Synapse Analytics (Artifacts) linked service](<07_Azure_Synapse_Analytics_Artifacts.md>) · [overview ↑](<_index.md>) · section 8/8 of [Compute environments supported by Azure Data Factory and Synapse pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Learn about compute environments that can be used with Azure Data Factory and Synapse Analytics pipelines (such as Azure HDInsight) to transform or process data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/compute-linked-services](https://learn.microsoft.com/en-us/azure/data-factory/compute-linked-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You create an Azure Function linked service and use it with the [Azure Function activity](<../control_flow_azure_function_activity/_index.md>) to run Azure Functions in a pipeline. The return type of the Azure function has to be a valid `JObject`. (Keep in mind that [JArray](https://www.newtonsoft.com/json/help/html/T_Newtonsoft_Json_Linq_JArray.htm) is *not* a `JObject`.) Any return type other than `JObject` fails and raises the user error *Response Content is not a valid JObject*.

| **Property** | **Description** | **Required** |
| --- | --- | --- |
| type   | The type property must be set to: **AzureFunction** | yes |
| function app url | URL for the Azure Function App. Format is `https://<accountname>.azurewebsites.net`. This URL is the value under **URL** section when viewing your Function App in the Azure portal  | yes |
| function key | Access key for the Azure Function. Click on the **Manage** section for the respective function, and copy either the **Function Key** or the **Host key**. Find out more here: [Work with access keys](https://learn.microsoft.com/en-us/azure/data-factory/../azure-functions/function-keys-how-to) | yes |
|   |   |   |

## Related content

For a list of the supported transformation activities, see [Transform data](<../transform_data/_index.md>).
