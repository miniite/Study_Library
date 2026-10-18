---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/recipient/03_Read_the_shared_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/recipient"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access data shared with you using OpenSharing (for recipients) - Read the shared data

[← Get access to the data shared with you](<02_Get_access_to_the_data_shared_with.md>) · [overview ↑](<_index.md>) · section 3/3 of [Access data shared with you using OpenSharing (for recipients)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - This page shows how to access data that has been shared with you using OpenSharing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/recipient](https://learn.microsoft.com/en-us/azure/databricks/opensharing/recipient); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

How you read data that has been shared securely with you using OpenSharing depends on whether you received a credential file or you are using a Databricks workspace and you provided the data provider with your sharing identifier (the Databricks-to-Databricks model).

Note

If you get an error that says a data asset does not exist when trying to read your shares, see [Data asset "does not exist" error](<../troubleshooting.md#data-asset-dne>).

### Read shared data using a credential file (Databricks-to-Open sharing or Open-to-Databricks sharing)

If data has been shared with you using bearer tokens, use the credential file that you downloaded to authenticate to the data provider's account and read the shared data. Access persists as long as the underlying token is valid and the provider continues to share the data. Providers manage token expiration and rotation. Tokens are valid for a maximum of one year after creation. Updates to the data are available to you in near real time. You can read and make copies of the shared data, but you can't modify the source data.

To use Azure Databricks to access and read shared data, see [Import a provider and read shared data in Azure Databricks](<../read_data_open_databricks/_index.md>).

To use Apache Spark, pandas, and Power BI to access and read shared data, see [Read data shared with bearer tokens](<../read_data_open/_index.md>).

### Read shared data using a OIDC federation (Databricks-to-Open sharing)

If data has been shared with you using the Databricks-to-Open sharing protocol with OIDC federation, you use the URL that was sent to you to authenticate to the data provider's account and read the shared data. Access persists as long as the provider continues to share the data. Updates to the data are available to you in near real time. You can read and make copies of the shared data, but you can't modify the source data.

To learn how to access and read shared data using the OIDC token federation flow in Tableau and Power BI, see [Read data shared using Open ID Connect (OIDC) federation in a U2M flow](<../sharing_over_oidc_u2m/_index.md>). To learn how to access and read shared data using the OIDC token federation flow in a Python client app, see [Read data shared using Open ID Connect (OIDC) federation in an M2M flow](<../sharing_over_oidc_m2m.md>).

### Read shared data using Databricks-to-Databricks sharing

If data has been shared with you using the Databricks-to-Databricks model, then no credential file is required to access the shared data. Databricks takes care of the secure connection, and the shared data is automatically discoverable in your Databricks workspace.

To learn how to find, read, and manage that shared data in your Databricks workspace, see [Read data shared using Databricks-to-Databricks OpenSharing (for recipients)](<../read_data_databricks/_index.md>).

## Audit usage of shared data

If you have access to an Azure Databricks workspace, you can use Azure Databricks audit logs to understand who in your organization is accessing which data using OpenSharing. See [Audit and monitor data sharing](<../audit_logs.md>).

## Additional resources

- [Learn more about Azure Databricks](https://learn.microsoft.com/en-us/azure/databricks/scenarios/what-is-azure-databricks)
- [Learn more about OpenSharing](https://opensharing.io)
- [Learn more about Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>)
- [Troubleshoot common sharing issues in OpenSharing](<../troubleshooting.md>)
