---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/snowflake_catalog_federation/02_Set_up_catalog_federation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-catalog-federation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable Snowflake catalog federation - Set up catalog federation

[← Requirements](<01_Requirements.md>) · [Grant permissions to access federated tables →](<03_Grant_permissions_to_access_federa.md>) · section 2/5 of [Enable Snowflake catalog federation](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to enable Snowflake federation to use catalog federation to directly access Snowflake Managed Iceberg tables in cloud storage. Enable Unity Catalog to govern tables registered in Snowflake.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-catalog-federation](https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-catalog-federation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The general steps for setting up catalog federation are similar to setting up query federation: create a connection to Snowflake first, then create and configure a foreign catalog. However, you must also create a *storage credential* and an *external location* for the paths to the Apache Iceberg tables registered in Snowflake.

1. Create an external location for Iceberg tables.

   You must configure an external location in Unity Catalog to govern access to the cloud storage locations that hold the Iceberg tables registered in your Snowflake database. External locations are Unity Catalog securable objects that associate storage credentials with cloud storage container paths. See [Overview of external locations](<../cloud_storage/_index.md>).

   You can create an external location using the following interfaces:

   - [Catalog Explorer](<../external_locations_adls/_index.md>)
   - [SQL](<../external_locations_adls/_index.md>)

   The external location will be specified as an authorized path during foreign catalog configuration.
2. Create a connection to Snowflake Horizon Catalog and create a foreign catalog using one of the authentication methods listed above. The prompt requires you to set catalog name, type, connection, and database. You must also configure the following fields:

   - **Authorized paths**: Cloud storage paths that can be accessed by the catalog. The federated catalog cannot query tables outside these paths. Paths must be part of an external location. You can edit authorized paths after creating the catalog. See [What are authorized paths?](<../hms_federation_concepts/_index.md>).
   - **Storage location**: A location in cloud storage to store metadata for Iceberg tables in this catalog. This setting allows you to read Iceberg tables in a foreign catalog by object storage. Reads and writes to Iceberg tables with the JDBC protocol is not supported, but non-Iceberg tables are not affected.

### Advanced connection options

Snowflake connections support the following advanced option for restricted-egress or private connectivity environments:

- `disableOCSPChecks`: Set to `true` to disable Online Certificate Status Protocol (OCSP) certificate revocation checks in the Snowflake JDBC driver.
  Disabling OCSP checks skips certificate revocation checking.

Important

Allow outbound traffic to the Snowflake OCSP responder whenever possible. Leave `disableOCSPChecks` unset or set it to `false`. Set it to `true` only if your restricted-egress or private connectivity setup cannot allow this traffic.

This option is not shown in Catalog Explorer. You can set it when you create the connection with SQL:

```sql
CREATE CONNECTION <connection-name> TYPE snowflake
OPTIONS (
  <connection-options>,
  disableOCSPChecks 'true'
);
```

For an existing connection, use [ALTER CONNECTION](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-connection).
