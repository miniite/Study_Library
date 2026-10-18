---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/admin"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/external-access/admin"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable external data access to Unity Catalog

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/external-access/admin)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure Unity Catalog database objects for access from external systems.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/external-access/admin](https://learn.microsoft.com/en-us/azure/databricks/external-access/admin); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks provides access to Unity Catalog tables using the Unity REST API and Apache Iceberg REST catalog.

A metastore admin must enable external data access for each metastore you need to access externally. The user or service principal that configures the connection must have the `EXTERNAL USE SCHEMA` privilege for each schema where they need to perform supported operations: reading from managed tables or creating, reading, and writing to external tables.

The Unity REST API supports direct reads for Delta tables. The Iceberg REST catalog supports reads for Delta tables and reads and writes for Iceberg tables. See [Access Databricks data using external systems](<external_access.md>).

## Enable external data access on the metastore

To allow external engines to access data in a metastore, a metastore admin must enable external data access for the metastore. This option is disabled by default to prevent unauthorized external access.

To enable external data access, do the following:

1. In an Azure Databricks workspace attached to the metastore, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click the ![Gear icon.](<../_media/gearicon_a97e6e_71c917.svg>) gear icon at the top of the **Catalog** pane and select **Metastore**.
3. On the **Details** tab, enable **External data access**.

Note

These options are only displayed for sufficiently privileged users. If you do not see these options, you do not have permissions to enable external data access for a metastore.

## Grant a principal Unity Catalog privileges

External clients connecting to Azure Databricks need authorization from a sufficiently privileged principal.

Azure Databricks supports OAuth and personal access tokens (PAT) for authentication. See [Authorize access to Azure Databricks resources](<../23_Developers/auth.md>).

The principal who requests the temporary credential must have:

- The `EXTERNAL USE SCHEMA` privilege on the containing schema or its parent catalog.

  This privilege must always be granted explicitly. Only the parent catalog owner can grant it. To avoid accidental exfiltration, `ALL PRIVILEGES` does not include the `EXTERNAL USE SCHEMA` privilege, and schema owners do not have this privilege by default.
- `SELECT` permission on the table, `USE CATALOG` on its parent catalog, and `USE SCHEMA` on its parent schema.
- If creating external tables, the principal must also have the `CREATE TABLE` privilege on the schema and both the `CREATE EXTERNAL TABLE` and `EXTERNAL USE LOCATION` privileges on the target external location.

  `EXTERNAL USE LOCATION` must always be granted explicitly. Only users with the `MANAGE` privilege on the external location can grant it. To avoid accidental exfiltration, `ALL PRIVILEGES` does not include the `EXTERNAL USE LOCATION` privilege, and location owners do not have this privilege by default.

The following example syntax demonstrates granting `EXTERNAL USE SCHEMA` to a user:

```sql
GRANT EXTERNAL USE SCHEMA ON SCHEMA catalog_name.schema_name TO `user@company.com`
```

The following example syntax demonstrates granting `EXTERNAL USE LOCATION` to a user:

```sql
GRANT EXTERNAL USE LOCATION ON EXTERNAL LOCATION external_location_name TO `user@company.com`
```

Assuming the user has the permissions to read all desired tables in the schema, no additional permissions are needed. If you need to grant additional permissions to read tables, see [Unity Catalog privileges reference](<../27_Unity_Catalog/privileges_reference/_index.md>).

## Next steps

- To add external data access to your materialized views and streaming tables, see [Enable external data access to streaming tables and materialized views](<external_for_pipelines/_index.md>).
