---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_storage_table_output/03_Annotations"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-table-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Tables output bindings for Azure Functions - Annotations

[← Attributes](<02_Attributes.md>) · [Configuration →](<04_Configuration.md>) · section 3/7 of [Azure Tables output bindings for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Understand how to use Azure Tables output bindings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-table-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-table-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In the [Java functions runtime library](https://learn.microsoft.com/en-us/java/api/overview/azure/functions/runtime), use the [TableOutput](https://github.com/Azure/azure-functions-java-library/blob/master/src/main/java/com/microsoft/azure/functions/annotation/TableOutput.java/) annotation on parameters to write values into your tables. The attribute supports the following elements: 

| Element |Description|
|---------|---------|
|**name**| The variable name used in function code that represents the table or entity. | 
|**dataType**| Defines how Functions runtime should treat the parameter value. To learn more, see [dataType](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.tableoutput.datatype).
|**tableName** | The name of the table to which to write.| 
|**partitionKey** | The partition key of the table entity to write. | 
|**rowKey** | The row key of the table entity to write. | 
|**connection** | The name of an app setting or setting collection that specifies how to connect to the table service. See [Connections](#connections). |
