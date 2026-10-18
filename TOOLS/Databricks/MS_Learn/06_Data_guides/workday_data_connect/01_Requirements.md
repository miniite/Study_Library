---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/workday_data_connect/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/workday-data-connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Workday Data Connect catalog federation - Requirements

[← overview](<_index.md>) · [Step 1: Create a connection →](<02_Step_1_Create_a_connection.md>) · section 1/4 of [Workday Data Connect catalog federation](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to use catalog federation to govern Workday Data Connect Iceberg tables in Unity Catalog and query them directly from Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/workday-data-connect](https://learn.microsoft.com/en-us/azure/databricks/query-federation/workday-data-connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Review the following requirements before you set up Workday Data Connect catalog federation.

Workspace requirements:

- The workspace must be enabled for Unity Catalog. See [Get started with Unity Catalog](<../../27_Unity_Catalog/get_started.md>).

Compute requirements:

- Azure Databricks compute must use Databricks Runtime 19.8 or above and standard access mode. Dedicated access mode isn't supported.

Networking requirements:

- Network connectivity from Azure Databricks to your Workday Data Connect catalog endpoint at `https://<workday-host>/api/catalog`. You don't need to allowlist Azure Databricks IP addresses in Workday.

Permissions required:

- To create a connection, you must be a metastore admin or a user with the `CREATE CONNECTION` privilege on the Unity Catalog metastore attached to the workspace.
- To create a foreign catalog, you must have the `CREATE CATALOG` permission on the metastore and be either the owner of the connection or have the `CREATE FOREIGN CATALOG` privilege on the connection.

Workday requirements:

- Workday Data Connect enabled for your Workday tenant, with the tables that you want to query shared through its Iceberg REST catalog. See [Get Started with Workday Data Lake](https://doc.workday.com/admin-guide/en-us/workday-data-cloud/data-out/workday-data-lake/workday-data-lake.html).
- A Workday Integration System User (ISU) registered as a principal on the Workday Data Connect catalog, a principal role for that ISU that grants read access to the shared tables, and an RSA key pair for that principal. To register the API client, see [Register API Client for Data Lake (JWT Bearer Grant)](https://doc.workday.com/admin-guide/en-us/workday-data-cloud/data-out/workday-data-lake/register-api-client-for-data-lake--jwt-bearer-gran.html).
