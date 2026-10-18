---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/data_factory_troubleshoot_guide/06_Common"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot Azure Data Factory and Synapse pipelines - Common

[← Azure Synapse Analytics](<05_Azure_Synapse_Analytics.md>) · [Custom →](<07_Custom.md>) · section 6/48 of [Troubleshoot Azure Data Factory and Synapse pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/48)** - Learn how to troubleshoot external control activities in Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Error code: 2103

- **Message**: `Please provide value for the required property '%propertyName;'.`

- **Cause**: The required value for the property has not been provided.

- **Recommendation**: Provide the value from the message and try again.

### Error code: 2104

- **Message**: `The type of the property '%propertyName;' is incorrect.`

- **Cause**: The provided property type isn't correct.

- **Recommendation**: Fix the type of the property and try again.

### Error code: 2105

- **Message**: `An invalid json is provided for property '%propertyName;'. Encountered an error while trying to parse: '%message;'.`

- **Cause**: The value for the property is invalid or isn't in the expected format.

- **Recommendation**: Refer to the documentation for the property and verify that the value provided includes the correct format and type.

### Error code: 2106

- **Message**: `The storage connection string is invalid. %errorMessage;`

- **Cause**: The connection string for the storage is invalid or has incorrect format.

- **Recommendation**: Go to the Azure portal and find your storage, then copy-and-paste the connection string into your linked service and try again.

### Error code: 2110

- **Message**: `The linked service type '%linkedServiceType;' is not supported for '%executorType;' activities.`

- **Cause**: The linked service specified in the activity is incorrect.

- **Recommendation**: Verify that the linked service type is one of the supported types for the activity. For example, the linked service type for HDI activities can be HDInsight or HDInsightOnDemand.

### Error code: 2111

- **Message**: `The type of the property '%propertyName;' is incorrect. The expected type is %expectedType;.`

- **Cause**: The type of the provided property isn't correct.

- **Recommendation**: Fix the property type and try again.

### Error code: 2112

- **Message**: `The cloud type is unsupported or could not be determined for storage from the EndpointSuffix '%endpointSuffix;'.`

- **Cause**: The cloud type is unsupported or couldn't be determined for storage from the EndpointSuffix.

- **Recommendation**: Use storage in another cloud and try again.
