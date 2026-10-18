---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/migrate"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/migrate"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakehouse Federation: Migrate legacy query federation connections

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query-federation/migrate)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to migrate legacy query federation connections to Azure Databricks Lakehouse Federation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/migrate](https://learn.microsoft.com/en-us/azure/databricks/query-federation/migrate); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you have set up [legacy query federation connections](https://learn.microsoft.com/en-us/azure/databricks/archive/connectors/external-systems), Databricks recommends that you migrate them to use [Lakehouse Federation](<query_federation.md>).

Legacy query federation involved creating tables in Azure Databricks that referenced an external data source. To “move” those tables into Unity Catalog using Lakehouse Federation, you must create a Lakehouse Federation connection and foreign catalog for the database that includes the table. You can then grant user access to the catalog, or to schemas and tables in the catalog, using Unity Catalog.

A single foreign catalog may be able to cover multiple tables that you have set up for legacy query federation.

In the following example:

- The “Legacy syntax” tab shows the syntax that was used to create a table named `postgresql_table` in Azure Databricks that references the `my-postgres-table` in the `my-postgres-database` database on the `postgres-demo.lb123.us-west-2.rds.amazonaws.com:5432` server.
- The “Lakehouse Federation” tab shows the creation of a connection to the `postgres-demo.lb123.us-west-2.rds.amazonaws.com:5432` server, followed by the creation of a foreign catalog, `my-postgres-catalog` that maps to the `my-postgres-database` database.

## Legacy syntax

```sql
CREATE TABLE postgresql_table
USING postgresql
OPTIONS (
    dbtable 'my-postgres-table',
    host 'postgres-demo.lb123.us-west-2.rds.amazonaws.com',
    port '5432',
    database 'my-postgres-database',
    user 'postgres_user',
    password 'password123'
);
```

## Lakehouse Federation

```sql
--Create a connection:
CREATE CONNECTION postgres-connection TYPE postgresql
OPTIONS (
    host 'postgres-demo.lb123.us-west-2.rds.amazonaws.com',
    port '5432',
    user 'postgres_user',
    password 'password123'
);

--Create a foreign catalog that mirrors the database:
CREATE FOREIGN CATALOG my-postgres-catalog USING CONNECTION postgres-connection
OPTIONS (database 'my-postgres-database');
```

The foreign catalog will surface `my-postgres-table` and all of the other tables in `my-postgres-database`, and you can use Unity Catalog to manage access to those tables from your Azure Databricks workspace.

Note

Your original query federation configuration may include options that are not available in Lakehouse Federation. You might not need those options when you move to Lakehouse Federation, but if you do need them, you can continue to use the legacy query federation connection rather than migrating.

Detailed instructions for creating connections and foreign catalogs are available for each supported connection type. See the article for your connection type, listed in the table of contents in this documentation site's left navigation pane.
