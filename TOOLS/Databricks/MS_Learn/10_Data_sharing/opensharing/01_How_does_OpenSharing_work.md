---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/opensharing/01_How_does_OpenSharing_work"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is OpenSharing? - How does OpenSharing work?

[← overview](<_index.md>) · [Shares, providers, and recipients →](<02_Shares_providers_and_recipients.md>) · section 1/9 of [What is OpenSharing?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - OpenSharing is Databricks' open protocol for securely sharing data and AI assets with users outside your organization, whether or not they use Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/](https://learn.microsoft.com/en-us/azure/databricks/opensharing/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[OpenSharing](https://opensharing.io) is an [open protocol](https://go.delta.io/sharing) developed by Databricks for secure data sharing with other organizations. It works regardless of the computing platforms those organizations use.

There are a few ways to share data using OpenSharing:

1. **The Databricks-to-Databricks sharing protocol**, which lets you share data and AI assets from your Unity Catalog-enabled workspace with users who also have access to a Unity Catalog-enabled Databricks workspace.

   This approach uses the OpenSharing server that is built into Azure Databricks. It supports some OpenSharing features that are not supported in the other protocols, including notebook sharing, Unity Catalog volume sharing, Unity Catalog AI model sharing, Unity Catalog data governance, auditing, and usage tracking for both providers and recipients. The integration with Unity Catalog simplifies setup and governance for both providers and recipients and improves performance.

   See [What is the OpenSharing Databricks-to-Databricks protocol?](<../share_data_databricks.md>).
2. **The Databricks-to-Open sharing protocol**, which lets you share tabular data that you manage in a Unity Catalog-enabled Databricks workspace with users on any computing platform.

   This approach uses the OpenSharing server that is built into Azure Databricks and is useful when you manage data using Unity Catalog and want to share it with users who don't use Databricks or don't have access to a Unity Catalog-enabled Databricks workspace. The integration with Unity Catalog on the provider side simplifies setup and governance for providers.

   See [What is the Databricks-to-Open sharing protocol?](<../share_data_open.md>).
3. **A customer-managed implementation of the open-source OpenSharing server**, which lets you share from any platform to any platform, whether Databricks or not.

   The Azure Databricks documentation does not cover instructions for setting up your own OpenSharing server. See [the open source project](https://go.delta.io/sharing).
4. **The SAP Business Data Cloud (BDC) Connector for Azure Databricks**, which lets you share data between your Unity Catalog-enabled workspace and an SAP BDC account.

   This approach uses the SAP BDC Connector, which utilizes OpenSharing for live, zero-copy access to SAP BDC data products.

   See [What is the SAP BDC Connector for Azure Databricks?](<../sap_bdc.md#what-is>).
