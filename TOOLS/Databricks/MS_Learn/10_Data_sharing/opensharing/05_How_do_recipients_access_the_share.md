---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/opensharing/05_How_do_recipients_access_the_share"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is OpenSharing? - How do recipients access the shared data?

[← How do provider admins set up OpenSharing and share data?](<04_How_do_provider_admins_set_up_Open.md>) · [OpenSharing and streaming →](<06_OpenSharing_and_streaming.md>) · section 5/9 of [What is OpenSharing?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - OpenSharing is Databricks' open protocol for securely sharing data and AI assets with users outside your organization, whether or not they use Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/](https://learn.microsoft.com/en-us/azure/databricks/opensharing/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Recipients access shared data assets in read-only format. Shared notebook files are read-only, but they can be cloned and then modified and run in the recipient workspace just like any other notebook.

Secure access depends on the sharing model:

- Databricks-to-Open sharing (recipient does not have a Databricks workspace enabled for Unity Catalog) has two options:

  - In the bearer token flow, the recipient provides the credential whenever they access the data in their tool of choice, including Apache Spark, pandas, Power BI, Databricks, and many more. See [Read data shared with bearer tokens](<../read_data_open/_index.md>).
  - In the OIDC token federation flow, the recipient or the recipient's client app accesses the data using their own identity provider (IdP). See [Read data shared using Open ID Connect (OIDC) federation in a U2M flow](<../sharing_over_oidc_u2m/_index.md>) and [Read data shared using Open ID Connect (OIDC) federation in an M2M flow](<../sharing_over_oidc_m2m.md>).
- Databricks-to-Databricks (recipient workspace is enabled for Unity Catalog): The recipient accesses the data using Databricks. They can use Unity Catalog to grant and deny access to other users in their Databricks account. See [Read data shared using Databricks-to-Databricks OpenSharing (for recipients)](<../read_data_databricks/_index.md>).

Whenever the data provider updates data tables or volumes in their own Databricks account, the updates appear in near real time in the recipient's system. To learn how to access data that has been shared with you using OpenSharing, see [Access data shared with you using OpenSharing (for recipients)](<../recipient/_index.md>).

## How do you keep track of who is sharing and accessing shared data?

Data providers on Unity Catalog-enabled Azure Databricks workspaces can use Azure Databricks audit logging and system tables to monitor the creation and modification of shares and recipients, and can monitor recipient activity on shares. See [Audit and monitor data sharing](<../audit_logs.md>).

Data recipients who use shared data in a Databricks workspace can use Databricks audit logging and system tables to understand who is accessing which data. See [Audit and monitor data sharing](<../audit_logs.md>).

## Sharing volumes

You can share volumes using the Databricks-to-Databricks sharing flow. See [Add volumes to a share](<../create_share/_index.md>) (for providers) and [Read data shared using Databricks-to-Databricks OpenSharing (for recipients)](<../read_data_databricks/_index.md>) (for recipients).

## Sharing models

You can share models using the Databricks-to-Databricks sharing flow. See [Add models to a share](<../create_share/_index.md>) (for providers) and [Read data shared using Databricks-to-Databricks OpenSharing (for recipients)](<../read_data_databricks/_index.md>) (for recipients).

## Sharing notebooks

You can use OpenSharing to share notebook files using the Databricks-to-Databricks sharing flow. See [Add notebook files to a share](<../create_share/_index.md>) (for providers) and [Read shared notebooks](<../read_data_databricks/_index.md>) (for recipients).

## Restricting access at the row and column level when sharing views

You can share dynamic views that restrict access to certain table data based on recipient properties. See [Add dynamic views to a share to filter rows and columns](<../create_share/_index.md>).
