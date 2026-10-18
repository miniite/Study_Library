---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_google_bigquery/07_Google_BigQuery_connector_lifecycl"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-google-bigquery"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Google BigQuery V2 using Azure Data Factory or Synapse Analytics - Google BigQuery connector lifecycle and upgrade

[← Data type mapping for Google BigQuery V2](<06_Data_type_mapping_for_Google_BigQu.md>) · [overview ↑](<_index.md>) · section 7/7 of [Copy data from Google BigQuery V2 using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn how to copy data from Google BigQuery V2 to supported sink data stores by using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-google-bigquery](https://learn.microsoft.com/en-us/azure/data-factory/connector-google-bigquery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table shows the release stage and change logs for different versions of the Google BigQuery connector:

| Version | Release stage | Change log | 
| :----------- | :------- | :------- |
| Google BigQuery V1 | Removed |  Not applicable. |
| Google BigQuery V2 (version 1.0) | GA version available | • Service authentication is supported by the Azure integration runtime and the self-hosted integration runtime. <br>The properties `trustedCertPath`, `useSystemTrustStore`, `email` and `keyFilePath` are not supported as they are available on the self-hosted integration runtime only. <br><br> • `requestGoogleDriveScope` is not supported. You need additionally apply the permission in Google BigQuery service by referring to [Choose Google Drive API scopes](https://developers.google.com/drive/api/guides/api-specific-auth) and [Query Drive data](https://cloud.google.com/bigquery/docs/query-drive-data). <br><br> • `additionalProjects` is not supported. As an alternative, [query a public dataset with the Google Cloud console](https://cloud.google.com/bigquery/docs/quickstarts/query-public-dataset-console).<br><br> • NUMBER is read as Decimal data type. <br><br> • Timestamp and Datetime are read as DateTimeOffset data type.|
| Google BigQuery V2 (version 1.1) | GA version available | • Fixed a bug: when executing multiple statements, the `query` now returns the results of the first statement after excluding the evaluation statements, rather than always returning the result of the first statement.  |

### <a name="upgrade-the-google-bigquery-linked-service"></a> Upgrade the Google BigQuery connector

To upgrade your Google BigQuery connector:

- **From V1 to V2:**  
  Create a new Google BigQuery linked service and configure it by referring to [Linked service properties](#linked-service-properties).

- **From V2 version 1.0 to version 1.1:**  
  In the **Edit linked service** page, select **1.1** for version. For more information, see [Linked service properties](#linked-service-properties).

## Related content

For a list of data stores supported as sources and sinks by the copy activity, see [Supported data stores](<../copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>).
