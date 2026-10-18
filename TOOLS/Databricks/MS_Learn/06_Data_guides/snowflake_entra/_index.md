---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/snowflake_entra"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-entra"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Snowflake (Microsoft Entra ID)

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-entra)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure Azure Databricks Lakehouse Federation to run federated queries on Snowflake data that is not managed by Azure Databricks. Authenticate using Microsoft Entra ID.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-entra](https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-entra); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to set up Lakehouse Federation to run federated queries on Snowflake data that is not managed by Azure Databricks. To learn more about Lakehouse Federation, see [Connect to external databases and catalogs](<../query_federation.md>)

To connect to your Snowflake database using Lakehouse Federation, you must create the following in your Azure Databricks Unity Catalog metastore (workspaces created after November 9, 2023 already have a Unity Catalog metastore provisioned automatically):

- A *connection* to your Snowflake database.
- A *foreign catalog* that mirrors your Snowflake database in Unity Catalog so that you can use Unity Catalog query syntax and data governance tools to manage Azure Databricks user access to the database.

This page covers how to run federated queries on Snowflake data using Microsoft Entra ID as external OAuth provider. It will cover both U2M (authorization code) and M2M (client credentials) flows.

For other authentication methods, see the following pages:

- [Snowflake built-in OAuth](<../snowflake.md>)
- [OAuth with Okta](<../snowflake_okta/_index.md>)
- [OAuth access token](<../snowflake_oauth_access_token/_index.md>)
- [PEM private key](<../snowflake_pem/_index.md>)
- [Basic authentication (username/password)](<../snowflake_basic_auth/_index.md>)

You can run federated queries on Snowflake using query federation or catalog federation.

In query federation, JDBC pushes the Unity Catalog query down to the external database. This is ideal for on-demand reporting or proof-of-concept work on your ETL pipelines.

In catalog federation, the Unity Catalog query runs directly against file storage. This approach is helpful for incremental migration without code adaptation or as a longer-term hybrid model for organizations that must maintain some data in Snowflake alongside their data registered in Unity Catalog. See [Enable Snowflake catalog federation](<../snowflake_catalog_federation/_index.md>).

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Determine an OAuth flow](<02_Determine_an_OAuth_flow.md>)
3. [Configure Microsoft Entra ID](<03_Configure_Microsoft_Entra_ID.md>)
4. [Create a security integration in Snowflake](<04_Create_a_security_integration_in_S.md>)
5. [Create a connection](<05_Create_a_connection.md>)
6. [Case-sensitive database identifiers](<06_Case_sensitive_database_identifier.md>)
