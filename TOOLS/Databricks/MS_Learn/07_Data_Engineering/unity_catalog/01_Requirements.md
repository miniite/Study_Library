---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/unity_catalog/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Unity Catalog with pipelines - Requirements

[← overview](<_index.md>) · [Limitations →](<02_Limitations.md>) · section 1/9 of [Use Unity Catalog with pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Configure Lakeflow pipelines with Unity Catalog: requirements, Unity Catalog and Hive metastore sources, permissions, lineage, and row filters and column masks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/ldp/unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To create streaming tables and materialized views in a target schema in Unity Catalog, you must have the following permissions on the schema and parent catalog:

- `USE CATALOG` privileges on the target catalog.
- `CREATE MATERIALIZED VIEW` and `USE SCHEMA` privileges on the target schema if your pipeline creates [materialized views](<../materialized_views.md>).
- `CREATE TABLE` and `USE SCHEMA` privileges on the target schema if your pipeline creates [streaming tables](<../streaming_tables.md>).
- If your pipeline creates new schemas, you must have `USE CATALOG` and `CREATE SCHEMA` privileges on the target catalog.

Compute requirements to run a Unity Catalog-enabled pipeline:

- Your compute resource must be configured with standard access mode. Dedicated compute is not supported. See [Access modes](<../../18_Compute/configure/_index.md>).

Compute required to query tables that are created by pipelines using Unity Catalog (including streaming tables and materialized views) includes any of the following:

- SQL warehouses
- Standard access mode compute on Databricks Runtime 13.3 LTS or above.
- Dedicated access mode compute, if fine-grained access control is enabled on the dedicated compute (that is, it is running on Databricks Runtime 15.4 or above and serverless compute is enabled for the workspace). For more information, see [Fine-grained access control on dedicated compute](<../../18_Compute/single_user_fgac/_index.md>).
- Dedicated access mode compute on 13.3 LTS through 15.3, only if the table owner runs the query.

Additional compute limitations apply. See the section that follows.
