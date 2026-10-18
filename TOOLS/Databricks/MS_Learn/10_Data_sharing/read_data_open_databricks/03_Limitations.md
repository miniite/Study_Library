---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/read_data_open_databricks/03_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-open-databricks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Import a provider and read shared data in Azure Databricks - Limitations

[← Import a provider and query shared data](<02_Import_a_provider_and_query_shared.md>) · [overview ↑](<_index.md>) · section 3/3 of [Import a provider and read shared data in Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Import an open provider into Databricks and read its shared tables in Catalog Explorer or a Python notebook.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-open-databricks](https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-open-databricks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Open-to-Databricks sharing is based on the [OpenSharing protocol](https://github.com/OpenSharing-IO/OpenSharing/tree/main/spec/protocols). The following support applies when you import an open provider into Azure Databricks:

- Only Delta tables that support the Delta Sharing protocol. Iceberg-only tables are not supported.
- Both presigned URL and [cloud token (directory-based) access](<../share_data_open.md#cloud-tokens-and-directory-based-access>) are supported. Azure Databricks prefers cloud token access when the provider makes it available.
- Only the following cloud token storage schemes are supported: `s3`, `s3a`, `s3n`, `abfss`, `wasbs`, `gs`, and `r2`.

To read non-Delta data such as Iceberg, CSV, Parquet, or JSON from an external source, use Lakehouse Federation instead. See [Connect to external databases and catalogs](<../../06_Data_guides/query_federation.md>).

When you use libraries such as `pandas` or the `delta-sharing` connector directly on serverless compute to read shared data, the connectors don't work in the following cases:

- Your serverless network policy uses [serverless egress control](<../../26_Security_compliance/network_policies.md>) in **Restricted access** mode.
- The provider has enabled [SecureConnect](<../secureconnect_recipient.md>).

In these cases, Databricks recommends you to install the share using [Catalog Explorer](#catalog-explorer).
