---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/opensharing/03_Databricks_to_Open_sharing_versus"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is OpenSharing? - Databricks-to-Open sharing versus Databricks-to-Databricks sharing

[← Shares, providers, and recipients](<02_Shares_providers_and_recipients.md>) · [How do provider admins set up OpenSharing and share data? →](<04_How_do_provider_admins_set_up_Open.md>) · section 3/9 of [What is OpenSharing?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - OpenSharing is Databricks' open protocol for securely sharing data and AI assets with users outside your organization, whether or not they use Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/](https://learn.microsoft.com/en-us/azure/databricks/opensharing/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes the two protocols for sharing from a Databricks workspace that is enabled for Unity Catalog.

Note

This section assumes that the provider is on a Unity Catalog-enabled Azure Databricks workspace. To learn about setting up an open-source OpenSharing server to share from a non-Databricks platform or non-Unity Catalog workspace, see [the open source project](https://go.delta.io/sharing).

The way a provider uses OpenSharing in Azure Databricks depends on who they are sharing data with:

- *Open sharing* lets you share data with any user, whether or not they have access to Azure Databricks.
- *Databricks-to-Databricks sharing* lets you share data with Azure Databricks users whose workspace is attached to a Unity Catalog metastore that is different from yours. Databricks-to-Databricks also supports notebook, volume, and model sharing, which is not available in Databricks-to-Open sharing.

### What is open OpenSharing?

If you want to share data with users outside of your Azure Databricks workspace, regardless of whether they use Databricks, you can use open OpenSharing to share your data securely. As a data provider, you manage authentication with the sharing recipient using either of the following methods:

- You generate a long-lived bearer token and share it securely with the recipient. They use the token to authenticate and get read access to the tables you've included in the shares you've given them access to.
- You use Open ID Connect (OIDC) federation, granting short-lived Databricks OAuth tokens to the recipient in exchange for JWT tokens that the recipient's identity provider (IdP) passes to Databricks.

Recipients can access the shared data using many computing tools and platforms, including:

- Azure Databricks
- Apache Spark
- Pandas
- Power BI

For a full list of OpenSharing connectors and information about how to use them, see the [OpenSharing](https://opensharing.io) documentation.

See also [What is the Databricks-to-Open sharing protocol?](<../share_data_open.md>).

### What is Databricks-to-Databricks OpenSharing?

If you want to share data with users who have a Databricks workspace that is [enabled for Unity Catalog](<../../27_Unity_Catalog/enable_workspaces.md>), you can use Databricks-to-Databricks OpenSharing. Databricks-to-Databricks sharing lets you share data with users in other Databricks accounts, whether they're on AWS, Azure, or GCP. It's also a great way to securely share data across different Unity Catalog metastores in your own Databricks account. Note that there is no need to use OpenSharing to share data between workspaces attached to the same Unity Catalog metastore, because in that scenario you can use Unity Catalog itself to manage access to data across workspaces.

One advantage of Databricks-to-Databricks sharing is that the share recipient doesn't need a token to access the share, and the provider doesn't need to manage recipient tokens. The security of the sharing connection, including all identity verification, authentication, and auditing, is managed entirely through OpenSharing and the Databricks platform. Another advantage is the ability to share Databricks notebook files, Unity Catalog volumes, and Unity Catalog models.

See also [What is the OpenSharing Databricks-to-Databricks protocol?](<../share_data_databricks.md>).
