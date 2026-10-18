---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_salesforce_marketing_cloud/01_Supported_capabilities"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-salesforce-marketing-cloud"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Salesforce Marketing Cloud using Azure Data Factory or Synapse Analytics - Supported capabilities

[← overview](<_index.md>) · [Create a linked service to Salesforce Marketing Cloud using UI →](<02_Create_a_linked_service_to_Salesfo.md>) · section 1/5 of [Copy data from Salesforce Marketing Cloud using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to copy data from Salesforce Marketing Cloud to supported sink data stores using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-salesforce-marketing-cloud](https://learn.microsoft.com/en-us/azure/data-factory/connector-salesforce-marketing-cloud); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This Salesforce Marketing Cloud connector is supported for the following capabilities:

| Supported capabilities|IR |
|---------| --------|
|[Copy activity](<../copy_activity_overview/_index.md>) (source/-)|&#9312; &#9313;|
|[Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>)|&#9312; &#9313;|

*&#9312; Azure integration runtime &#9313; Self-hosted integration runtime*

For a list of data stores that are supported as sources/sinks, see the [Supported data stores](<../connector_overview/01_Supported_data_stores.md#supported-data-stores>) table.

The Salesforce Marketing Cloud connector supports OAuth 2 authentication, and it supports both legacy and enhanced package types. The connector is built on top of the [Salesforce Marketing Cloud REST API](https://developer.salesforce.com/docs/atlas.en-us.mc-apis.meta/mc-apis/index-api.htm).

>**Note**
>This connector doesn't support retrieving views, custom objects or custom data extensions.

## Getting started

You can create a pipeline with copy activity using .NET SDK, Python SDK, Azure PowerShell, REST API, or Azure Resource Manager template. See [Copy activity tutorial](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_dot_net/_index.md>) for step-by-step instructions to create a pipeline with a copy activity.
