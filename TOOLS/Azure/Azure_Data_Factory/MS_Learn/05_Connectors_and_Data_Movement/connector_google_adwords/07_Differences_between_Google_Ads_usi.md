---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_google_adwords/07_Differences_between_Google_Ads_usi"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-google-adwords"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Google Ads using Azure Data Factory or Synapse Analytics - Differences between Google Ads using the recommended and the legacy driver version

[← Upgrade the Google Ads driver version](<06_Upgrade_the_Google_Ads_driver_vers.md>) · [Upgrade Google AdWords connector to Google Ads connector →](<08_Upgrade_Google_AdWords_connector_t.md>) · section 7/8 of [Copy data from Google Ads using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Learn how to copy data from Google Ads to supported sink data stores using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-google-adwords](https://learn.microsoft.com/en-us/azure/data-factory/connector-google-adwords); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The table below shows the feature differences between Google Ads using the recommended and the legacy driver version.

| Recommended driver version | Legacy driver version |
|:---|:---|
|Specifying Google Ads API version is supported.|Specifying Google Ads API version isn't supported.|
|ServiceAuthentication supports two properties: <br>&nbsp; • email<br>&nbsp; • privateKey |ServiceAuthentication supports four properties:<br>&nbsp; • email<br>&nbsp; • keyFilePath<br>&nbsp; • trustedCertPath<br>&nbsp; • useSystemTrustStore |
|Selecting a table in a dataset isn't supported.|Support selecting a table in a dataset and querying the table in copy activities.|
|Support GAQL syntax as the query language.|Support SQL syntax as the query language.|
|The output column names are the same as the field names defined in Google Ads.|The output column names don't match the field names defined in Google Ads.|
|The following mappings are used from Google Ads data types to interim data types used by the service internally.<br><br>float -> float <br>int32 -> int <br>int64 -> long |The following mappings are used from Google Ads data types to interim data types used by the service internally. <br><br>float -> string <br>int32 -> string <br>int64 -> string |
