---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/admin/03_Manage_service_principals_and_pers"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partner-connect/admin"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage connections in Partner Connect - Manage service principals and personal access tokens

[← Connect data managed by Unity Catalog to partner solutions](<02_Connect_data_managed_by_Unity_Cata.md>) · [Disconnect from a partner →](<04_Disconnect_from_a_partner.md>) · section 3/4 of [Manage connections in Partner Connect](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Administer Databricks Partner Connect: manage service principals, personal access tokens, and partner account users, and disconnect a workspace from a partner.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partner-connect/admin](https://learn.microsoft.com/en-us/azure/databricks/partner-connect/admin); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For partners that require Azure Databricks service principals, when someone in your Azure Databricks workspace connects to a specific partner for the first time, Partner Connect creates an Azure Databricks [service principal](<../../25_Administration/service_principals.md>) in your workspace for use with that partner. Partner Connect generates service principal display names by using the format `<PARTNER-NAME>_USER`. For example, for the partner Fivetran, the service principal's display name is `FIVETRAN_USER`.

Partner Connect also creates an Azure Databricks [personal access token](<../../23_Developers/pat/_index.md>) and associates it with that Azure Databricks service principal. Partner Connect provides this token's value to the partner behind the scenes to complete the connection to that partner. You cannot view or get this token's value. This token does not expire until you or someone else deletes it. See also [Disconnect from a partner](#disconnect).

Partner Connect grants the following access permissions to Azure Databricks service principals in your workspace:

| Partners | Permissions |
| --- | --- |
| Fivetran, Matillion, Power BI, Tableau, erwin Data Modeler, Precisely Data Integrity Suite | These solutions do not require Azure Databricks service principals. |
| dbt Cloud, Hevo Data, Rivery, Rudderstack, Snowplow | - The CAN USE token permission to create a personal access token. - SQL warehouse creation permission. - Access to your workspace. - Access to Databricks SQL. - (Unity Catalog) The `USE CATALOG` privilege on the selected catalog. - (Unity Catalog) The `CREATE SCHEMA` privilege on the selected catalog. - (Legacy Hive metastore) The `USAGE` privilege on the `hive_metastore` catalog. - (Legacy Hive metastore) The `CREATE` privilege on the `hive_metastore` catalog so Partner Connect can create objects in the legacy Hive metastore on your behalf. - Ownership of the tables that it creates. The service principal cannot query any tables that it does not create. |
| Prophecy | - The CAN USE token permission to create a personal access token. - Access your workspace. - Cluster creation permission. The service principal cannot access any clusters that it does not create. - Job creation permission. The service principal cannot access any jobs that it does not create. |
| John Snow Labs, Labelbox | - The CAN USE token permission to create a personal access token. - Access to your workspace. |
| Anomalo, AtScale, Census, Hex, Hightouch, Lightup, Monte Carlo, Preset, Privacera, Qlik Sense, Sigma, Stardog | - The CAN USE token permission to create a personal access token. - The CAN USE privilege on the selected Databricks SQL warehouse. - The `SELECT` privilege on the selected schema. - (Unity Catalog) The `USE CATALOG` privilege on the selected catalog. - (Unity Catalog) The `USE SCHEMA` privilege on the selected schema. - (Legacy Hive metastore) The `USAGE` privilege on the selected schema. - (Legacy Hive metastore) The `READ METADATA` privilege for the selected schema. |
| Dataiku | - The CAN USE token permission to create a personal access token. - SQL warehouse creation permission. - (Unity Catalog) The `USE CATALOG` privilege on the selected catalog. - (Unity Catalog) The `USE SCHEMA` privilege on the selected schemas. - (Unity Catalog) The `CREATE SCHEMA` privilege on the selected catalog. - (Legacy Hive metastore) The `USAGE` privilege on the `hive_metastore` catalog and on the selected schemas. - (Legacy Hive metastore) The `CREATE` privilege on the `hive_metastore` catalog so Partner Connect can create objects in the legacy Hive metastore on your behalf. - (Legacy Hive metastore) The `SELECT` privilege on the selected schemas. |
| SuperAnnotate | - The CAN USE token permission to create a personal access token. - The CAN USE privilege on the selected Databricks SQL warehouse. - The `SELECT` privilege on the selected schemas. - (Unity Catalog) The`USE CATALOG` privilege on the selected catalog. - (Unity Catalog) The `USE SCHEMA` privilege on the selected schemas. - (Legacy Hive metastore) The `USAGE` privilege on the `hive_metastore` catalog and on the selected schemas. - (Legacy Hive metastore) The `SELECT` privilege on the selected schemas. |
| Informatica Cloud Data Integration | - The CAN USE token permission to create a personal access token. - The CAN MANAGE privilege on the selected Databricks SQL warehouse. - The `CREATE` and `USAGE` privilege on data objects. - (Unity Catalog) The`USE CATALOG` privilege on the selected catalog. - (Unity Catalog) The `USE SCHEMA` privilege on the selected schemas. - (Legacy Hive metastore) The `USAGE` and `CREATE` privilege on the `hive_metastore` catalog and on the selected schemas. - (Legacy Hive metastore) The `SELECT` privilege on the selected schemas. |
