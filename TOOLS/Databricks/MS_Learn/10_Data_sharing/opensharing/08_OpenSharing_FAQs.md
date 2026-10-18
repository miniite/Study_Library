---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/opensharing/08_OpenSharing_FAQs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is OpenSharing? - OpenSharing FAQs

[← Delta Lake feature support matrix](<07_Delta_Lake_feature_support_matrix.md>) · [Limitations →](<09_Limitations.md>) · section 8/9 of [What is OpenSharing?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - OpenSharing is Databricks' open protocol for securely sharing data and AI assets with users outside your organization, whether or not they use Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/](https://learn.microsoft.com/en-us/azure/databricks/opensharing/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following are frequently asked questions about OpenSharing.

### Do I need Unity Catalog to use OpenSharing?

No, you do not need Unity Catalog to share (as a provider) or consume shared data (as a recipient). However, Unity Catalog provides benefits such as support for non-tabular and AI asset sharing, out-of-the-box governance, simplicity, and query performance.

Providers can share data in two ways:

- Put the assets to share under Unity Catalog management and share them using the built-in Azure Databricks OpenSharing server.

  You do not need to migrate all assets to Unity Catalog. You need only one Azure Databricks workspace that is enabled for Unity Catalog to manage assets that you want to share. In some accounts, new workspaces are enabled for Unity Catalog automatically. See [Get started with Unity Catalog](<../../27_Unity_Catalog/get_started.md>).
- Implement the [Databricks-to-Open sharing server](https://go.delta.io/sharing) to share data, without necessarily using your Azure Databricks account.

Recipients can consume data in two ways:

- Without a Databricks workspace. Use open source OpenSharing connectors that are available for many data platforms, including Power BI, pandas, and open source Apache Spark. See [Read data shared with bearer tokens](<../read_data_open/_index.md>) and the [OpenSharing open source project](https://opensharing.io).
- In a Databricks workspace. Recipient workspaces don't need to be enabled for Unity Catalog, but there are advantages of governance, simplicity, and performance if they are.

  Recipient organizations who want these advantages don't need to migrate all assets to Unity Catalog. You need only one Azure Databricks workspace that is enabled for Unity Catalog to manage assets that are shared with you. In some accounts, new workspaces are enabled for Unity Catalog automatically. See [Get started with Unity Catalog](<../../27_Unity_Catalog/get_started.md>).

See [Read data shared with bearer tokens](<../read_data_open/_index.md>) and [Read data shared using Databricks-to-Databricks OpenSharing (for recipients)](<../read_data_databricks/_index.md>).

### Do I need to be a Databricks customer to use OpenSharing?

No, OpenSharing is an open protocol. You can share non-Databricks data with recipients on any data platform. Providers can configure an open OpenSharing server to share from any computing platform. Recipients can consume shared data using open source OpenSharing connectors for many data products, including Power BI, pandas, and open source Spark.

However, using OpenSharing on Azure Databricks, especially sharing from a Unity Catalog-enabled workspace, has many advantages.

For details, see the first question in this FAQ.

### How do I incur and check OpenSharing costs?

The cost of OpenSharing incurs when sharing and accessing views, materialized views, and streaming tables. These are the potential sources of cost for sharing:

- Compute cost, charged by Azure Databricks.

- Storage and network transfer (egress) cost, charged by the storage vendor, or by Azure Databricks if the provider uses [SecureConnect](<../secureconnect_provider/04_Billing.md#billing>).

- Foreign compute source cost, when sharing foreign schemas and tables.

The method by which compute is performed and who pays for it depends on several factors:

- The type of recipient compute
- Whether sharing occurs within the same Azure Databricks account or across accounts

The following table describes the billing method for sharing and accessing *views* using OpenSharing:

| Recipient compute | Account relationship | Who pays | SKU used for billing | Access method |
| --- | --- | --- | --- | --- |
| Databricks Serverless | Any | Recipient\* | Recipient’s serverless | Recipient receives direct access to underlying data |
| Databricks Classic | Same account | Recipient\* | Recipient’s classic | Recipient receives direct access to underlying data |
| Databricks Classic | Different account | Recipient | Provider’s interactive serverless | Provider performs filtering |
| Databricks-to-Open sharing Connectors | Any | Provider | Provider’s interactive serverless | Provider performs filtering |

\* When you use OpenSharing with a recipient using Serverless compute in a different account, or with a recipient in the same account, there is no incremental charge. This means there is no additional cost for materializing the data asset.

When sharing *foreign tables*, materialization is always performed and stored on the provider's side. For foreign Iceberg tables, materialization is performed on the provider's side when sharing with an open recipient not using an Iceberg client. Providers might see an additional charge attributed to default storage used for data materialization.

When sharing *foreign tables* using the Databricks-to-Databricks sharing flow, filtering is always performed on the provider's side, and the recipient pays the filtering compute cost. If you use the Databricks open sharing protocol, filtering is performed on the provider's side and the provider pays the cost.

Billing attribution is also queryable using the [Billable usage system table reference](<../../25_Administration/billing/_index.md>) and [OpenSharing materialization history system table reference](<../../25_Administration/materialization.md>). If the recipient pays for attribution, then only the recipient can see the associated record in the system table. For example queries, see [Sample queries](<../../25_Administration/materialization.md#sample-queries>).

### Does OpenSharing incur egress costs?

OpenSharing within a region incurs no egress cost. Unlike other data sharing platforms, OpenSharing does not require data replication. This model has many advantages, but it means that your cloud vendor may charge data egress fees when you share data across clouds or regions. Azure Databricks supports sharing from Cloudflare R2, which incurs no egress fees, and provides other tools and recommendations to monitor and avoid egress fees. See [Monitor and manage OpenSharing egress costs (for providers)](<../manage_egress.md>).

However, if the provider uses [SecureConnect](<../secureconnect_provider/04_Billing.md#billing>), data transfer is billed by Azure Databricks instead of the cloud vendor.

### Do recipients have direct access to the underlying data in shared views, materialized views, and streaming tables?

For shared views, materialized views, and streaming tables, the data recipient has direct access if one of the following is true:

- The recipient uses serverless compute or non-dedicated classic compute on the same Azure Databricks account.
- The recipient uses serverless compute on a different Azure Databricks account.

Otherwise, data is materialized and filtered on the provider side.

When [SecureConnect](<../secureconnect_provider/_index.md>) is enabled, these assets are always materialized and filtered on the provider side, even in the scenarios listed above.

The data materialization is stored under the shared data asset's parent storage location.

When sharing materialized assets, the compute processes the request by applying necessary filters and creating temporary materialization cached in the provider's storage. This filtered data is delivered to recipients using pre-signed short-lived URLs, ensuring secure access while maintaining provider-to-recipient access control.

### Can providers revoke recipient access?

Yes, recipient access can be revoked on-demand and at specified levels of granularity. You can deny recipient access to specific shares and specific IP addresses, filter tabular data for a recipient, revoke recipient tokens, and delete recipients entirely. See [Revoke recipient access to a share](<../grant_access.md#revoke>) and [Create data recipients for OpenSharing (Databricks-to-Databricks sharing)](<../create_recipient.md>).

### Isn't it insecure to use pre-signed URLs?

OpenSharing uses pre-signed URLs to provide temporary access to a file in object storage. They are only given to recipients that already have access to the shared data. They are secure because they are short-lived and don't expand the level of access beyond what recipients have already been granted.

### Are the tokens used in the Databricks-to-Open sharing protocol secure?

Because OpenSharing enables cross-platform sharing, unlike other available data sharing platforms, the sharing protocol requires an open token. Providers can ensure token security by configuring the token lifetime, setting networking controls, and revoking access on demand. In addition, the token does not expand the level of access beyond what recipients have already been granted. See [Security considerations for tokens](<../create_recipient_token/_index.md>).

If you prefer not to use tokens to manage access to recipient shares, you should use [Databricks-to-Databricks sharing](<../share_data_databricks.md>) or contact your Databricks account team for alternatives.

### What is the difference between Lakeflow Connect and OpenSharing?

OpenSharing allows you to securely share live data across platforms, clouds, and regions. Databricks recommends ingestion using managed connectors because they scale to accommodate high data volumes, low-latency querying, and third-party API limits. However, you might want to query your data without moving it.

When you have a choice between managed connectors and OpenSharing, choose OpenSharing for the following scenarios:

- Limiting data duplication.
- Querying the freshest possible data.
