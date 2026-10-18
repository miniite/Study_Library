---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_share/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create shares for OpenSharing - Requirements

[← overview](<_index.md>) · [Create a share object →](<02_Create_a_share_object.md>) · section 1/22 of [Create shares for OpenSharing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/22)** - Create OpenSharing shares in Azure Databricks to securely share tables, streaming tables, views, materialized views, metric views, volumes, models, and notebooks with recipients inside or outside your organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Check that you meet the listed requirements for each task you want to complete.

Tip

When adding data assets to a share, Databricks recommends that you use a group as the share owner.

| Task | Requirements |
| --- | --- |
| Create a share | - Have the `CREATE SHARE` privilege for the Unity Catalog metastore where the data you want to share is registered. - Create the share using an Azure Databricks workspace that has that Unity Catalog metastore attached. |
| Add the following to a share:   - Tables - Streaming tables - Managed Iceberg tables - Foreign tables - Foreign Iceberg tables - Foreign Delta tables - Views - Materialized views - Metric views | - Be the share owner. - Have the `USE CATALOG` and `USE SCHEMA` privilege on the catalog and schema that contain the data asset. - Have the `SELECT` privilege on the data asset. You must keep that privilege in order for the asset to continue to be shared. If you lose it, the recipient cannot access the asset through the share. |
| Share an entire schema or foreign schema | - Be the share owner and the schema owner, or have `USE SCHEMA`. - Have `SELECT` on the schema to share tables. - Have `READ VOLUME` on the schema to share volumes. |
| Add volumes to a share | - Be the share owner. - Have the `USE CATALOG` and `USE SCHEMA` privilege on the catalog and schema that contain the volume, or ownership of the catalog or schema. - Have the `READ VOLUME` privilege on the volume. You must keep that privilege in order for the volume to continue to be shared. If you lose it, the recipient cannot access the volume through the share. |
| Add Python UDFs to a share | - Be the share owner. - Have the `USE CATALOG` and `USE SCHEMA` privilege on the catalog and schema that contain the Python UDF, or ownership of the catalog or schema. - Have the `EXECUTE` privilege on the Python UDF. You must keep that privilege in order for the Python UDF to continue to be shared. If you lose it, the recipient cannot access the Python UDF through the share. |
| Add models to a share | - Be the share owner. - Have the `USE CATALOG` and `USE SCHEMA` privilege on the catalog and schema that contain the model, or ownership of the catalog or schema. - Have the `EXECUTE` privilege on the model. You must keep that privilege in order for the model to continue to be shared. If you lose it, the recipient cannot access the model through the share. |
| Add notebook files to a share | - Be the share owner, with CAN READ permission on the notebook. |

### Compute requirements

- If you use a Databricks notebook to create the share, your compute resource must use Databricks Runtime 11.3 LTS or above and have a standard or dedicated access mode (formerly shared and single user).
- If you use SQL statements to add a schema to a share (or update or remove a schema), you must use a SQL warehouse or compute running Databricks Runtime 13.3 LTS or above. Doing the same using Catalog Explorer has no compute requirements.
