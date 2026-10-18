---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/data_factory_troubleshoot_guide/03_Azure_Functions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot Azure Data Factory and Synapse pipelines - Azure Functions

[← Azure Data Lake Analytics](<02_Azure_Data_Lake_Analytics.md>) · [Azure Machine Learning →](<04_Azure_Machine_Learning.md>) · section 3/48 of [Troubleshoot Azure Data Factory and Synapse pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/48)** - Learn how to troubleshoot external control activities in Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Error code: 3602

- **Message**: `Invalid HttpMethod: '%method;'.`

- **Cause**: Azure Function activity doesn't support the Httpmethod specified in the activity payload.

- **Recommendation**: The supported Httpmethods are: PUT, POST, GET, DELETE, OPTIONS, HEAD, and TRACE.

### Error code: 3603

- **Message**: `Response Content is not a valid JObject.`

- **Cause**: The Azure function that was called didn't return a JSON Payload in the response. Azure Data Factory and Synapse pipeline Azure function activity only support JSON response content.

- **Recommendation**: Update the Azure function to return a valid JSON Payload such as a C# function may return `(ActionResult)new OkObjectResult("{\"Id\":\"123\"}");`

### Error code: 3606

- **Message**: Azure function activity missing function key.

- **Cause**: The Azure function activity definition isn't complete.

- **Recommendation**: Check that the input Azure function activity JSON definition has a property named `functionKey`.

### Error code: 3607

- **Message**: `Azure function activity missing function name.`

- **Cause**: The Azure function activity definition isn't complete.

- **Recommendation**: Check that the input Azure function activity JSON definition has a property named `functionName`.

### Error code: 3608

- **Message**: `Call to provided Azure function '%FunctionName;' failed with status-'%statusCode;' and message - '%message;'.`

- **Cause**: The Azure function details in the activity definition may be incorrect.

- **Recommendation**: Fix the Azure function details and try again.

### Error code: 3609

- **Message**: `Azure function activity missing functionAppUrl.`

- **Cause**: The Azure function activity definition isn't complete.

- **Recommendation**: Check that the input Azure Function activity JSON definition has a property named `functionAppUrl`.

### Error code: 3610

- **Message**: `There was an error while calling endpoint.`

- **Cause**: The function URL may be incorrect.

- **Recommendation**: Verify that the value for `functionAppUrl` in the activity JSON is correct and try again.

### Error code: 3611

- **Message**: `Azure function activity missing Method in JSON.`

- **Cause**: The Azure function activity definition isn't complete.

- **Recommendation**: Check that the input Azure function activity JSON definition has a property named `method`.

### Error code: 3612

- **Message**: `Azure function activity missing LinkedService definition in JSON.`

- **Cause**: The Azure function activity definition isn't complete.

- **Recommendation**: Check that the input Azure function activity JSON definition has linked service details.
