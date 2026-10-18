---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/external_access"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/external-access/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access Databricks data using external systems

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/external-access/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about recommended patterns for using external systems to access data registered to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/external-access/](https://learn.microsoft.com/en-us/azure/databricks/external-access/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page provides an overview of functionality and recommendations for making data managed and governed by Azure Databricks available to external systems.

These patterns focus on scenarios where your organization needs to integrate trusted tools or systems to Azure Databricks data. If you are looking for guidance on sharing data outside of your organization, see [Share data and AI assets securely](<../10_Data_sharing/data_sharing.md>).

## What external access does Azure Databricks support?

Azure Databricks recommends using Unity Catalog to govern all your data assets. Unity Catalog provides integrations to Delta Lake clients using the [Unity REST API](<unity_rest/_index.md>) and Apache Iceberg clients using the [Iceberg REST catalog](<iceberg/_index.md>). For a full list of supported integrations, see [Unity Catalog integrations](<integrations.md>).

Unity Catalog also supports [compatibility mode](<compatibility_mode/_index.md>) for managed tables, materialized views, and streaming tables, which allows read-only access from clients that do not support the REST APIs. In this case, they can directly access the data in a cloned copy of the data.

The following table provides an overview of support formats and access patterns for Unity Catalog objects.

| Unity Catalog object | Formats supported | Access patterns |
| --- | --- | --- |
| Managed tables | Delta Lake, Iceberg | Unity REST API, Iceberg REST catalog, OpenSharing, compatibility mode (read-only) |
| [Views](<views_529de1.md>) | Delta Lake, Iceberg | Unity REST API, Iceberg REST catalog |
| Materialized views and streaming tables | Delta Lake, Iceberg | Use [external access for pipelines](<external_for_pipelines/_index.md>) for clients that support Delta 4.0 or Iceberg v3. [Compatibility mode](<compatibility_mode/_index.md>) for older clients. Read-only. Unity REST API, Iceberg REST catalog, file access (via compatibility mode) |
| External tables | Delta Lake | Unity REST API, Iceberg REST catalog, OpenSharing, cloud URIs |
| External tables | CSV, JSON, Avro, Parquet, ORC, text | Unity REST API, cloud URIs |
| External volumes | All data types | Cloud URIs |
| Foreign tables\* | Delta Lake, Iceberg | Unity REST API, Iceberg REST catalog (Preview), OpenSharing |
| Foreign tables\* | CSV, JSON, Avro, Parquet, ORC, text | Unity REST API, cloud URIs |

\* Only foreign tables federated using [catalog federation](<catalog_federation.md>) are supported. To guarantee fresh reads from external engines on foreign tables, customers can periodically refresh metadata using Lakeflow jobs.

For more details on these Unity Catalog objects, see the following:

- [Unity Catalog managed tables for Delta Lake and Apache Iceberg](<../21_Tables/managed/_index.md>)
- [Work with external tables](<../21_Tables/external.md>)
- [What are Unity Catalog volumes?](<volumes/_index.md>)

## Unity Catalog credential vending

Unity Catalog credential vending allows users to configure external clients to inherit privileges on data governed by Azure Databricks. Both Iceberg and Delta clients can support credential vending. See [Unity Catalog credential vending for external system access](<credential_vending.md>).

## Access tables with Delta clients

Use the Unity REST API to read, write to, and create Unity Catalog managed and external tables backed by Delta Lake from supported Delta clients. See [Access Databricks tables from Delta clients](<unity_rest/_index.md>).

Important

Creating and writing to Unity Catalog managed tables from Delta clients is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

For external tables, Unity Catalog does not govern reads and writes performed directly against cloud object storage from external systems, so you must configure additional policies and credentials in your cloud account to ensure that data governance policies are respected outside Azure Databricks.

Note

The Azure Databricks documentation lists limitations and compatibility considerations based on Databricks Runtime versions and platform features. You must confirm what reader and writer protocols and table features your client supports. See [delta.io](https://delta.io/integrations).

## Access tables with Iceberg clients

Azure Databricks provides Iceberg clients with read, write, and create support for tables registered to Unity Catalog. Supported clients include Apache Spark, Apache Flink, Trino, and Snowflake. See [Access Azure Databricks tables from Apache Iceberg clients](<iceberg/_index.md>).

## Share read-only tables across domains

You can use OpenSharing to grant read-only access to managed or external Delta tables across domains and supported systems. Software systems that support zero-copy reads of OpenSharing tables include SAP, Amperity, and Oracle. See [Share data and AI assets securely](<../10_Data_sharing/data_sharing.md>).

Note

You can also use OpenSharing to grant read-only access to customers or partners. OpenSharing also backs data shared using the [Databricks Marketplace](<../10_Data_sharing/marketplace.md>).

## Access non-Delta Lake tabular data with external tables

Unity Catalog external tables support many formats other than Delta Lake, including Parquet, ORC, CSV, and JSON. External tables store all data files in directories in a cloud object storage location specified by a cloud URI provided during table creation. Other systems access these data files directly from cloud object storage.

Unity Catalog does not govern reads and writes performed directly against cloud object storage from external systems, so you must configure additional policies and credentials in your cloud account to ensure that data governance policies are respected outside Azure Databricks.

Reading and writing to external tables from multiple systems can lead to consistency issues and data corruption because no transactional guarantees are provided for formats other than Delta Lake.

Unity Catalog might not pick up new partitions written to external tables backed by formats other than Delta Lake. Databricks recommends regularly running `MSCK REPAIR TABLE table_name` to ensure Unity Catalog has registered all data files written by external systems.

## Access non-tabular data with external volumes

Databricks recommends using external volumes to store non-tabular data files that are read or written by external systems in addition to Azure Databricks. See [What are Unity Catalog volumes?](<volumes/_index.md>).

Unity Catalog does not govern reads and writes performed directly against cloud object storage from external systems, so you must configure additional policies and credentials in your cloud account to ensure that data governance policies are respected outside Azure Databricks.

Volumes provides APIs, SDKs, and other tools for getting files from and putting files into volumes. See [Work with files in Unity Catalog volumes](<volume_files/_index.md>).

Note

OpenSharing allows you to share volumes to other Azure Databricks accounts, but does not integrate with external systems.
