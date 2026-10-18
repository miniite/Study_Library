---
id: "TOOLS/Databricks/MS_Learn/25_Administration/serverless"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/sql/serverless"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up serverless SQL warehouses

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/sql/serverless)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about serverless SQL warehouses and how to manage them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/sql/serverless](https://learn.microsoft.com/en-us/azure/databricks/admin/sql/serverless); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page explains how to set up serverless SQL warehouses for your workspace.

Important

Serverless SQL warehouses are enabled by default. Review this page to check that your workspace meets the necessary requirements. To make changes as described on this page, you must have Contributor or Owner permissions on the Azure workspace resource.

Note

Serverless SQL warehouses do **not** have public IP addresses. For more architectural information, see [High-level architecture](<../17_Architecture/high_level_architecture.md>).

## Requirements

- Your Azure Databricks workspace must be on the [Premium plan](https://databricks.com/product/pricing/platform-addons).
- Your workspace must be deployed in a [region](https://learn.microsoft.com/en-us/azure/databricks/resources/supported-regions) that supports Databricks SQL Serverless.

## Configure Azure storage firewalls

If you use an [Azure Storage firewall](https://learn.microsoft.com/en-us/azure/storage/common/storage-network-security?tabs=azure-portal) to protect access to Azure storage data sources, you must configure your firewall to allow access from the serverless compute nodes. See [Configure a firewall for serverless compute access](<../26_Security_compliance/serverless_firewall_config/_index.md>).

## Limitations

Serverless warehouses have the following limitations:

- External Hive legacy metastores are not supported. See [External Apache Hive metastore (legacy)](https://learn.microsoft.com/en-us/azure/databricks/archive/external-metastores/external-hive-metastore).
- Cluster policies, including spot instance policies, are not supported. See [Create and manage compute policies](<policies/_index.md>).
- The serverless compute plane for serverless SQL warehouses does not use the customer-configurable back-end Azure Private Link connectivity. The Azure Databricks control plane connects to the serverless compute plane with mTLS with IP access allowed only for the control plane IP address.
- Although the serverless compute plane does not use the secure cluster connectivity relay that is used for the classic compute plane, serverless SQL warehouses do **not** have public IP addresses.
- VNet Injection is not applicable.
- Serverless SQL warehouses don't use customer-managed keys for managed disks. See [Serverless compute and customer-managed keys](<../26_Security_compliance/customer_managed_keys.md#serverless>).
