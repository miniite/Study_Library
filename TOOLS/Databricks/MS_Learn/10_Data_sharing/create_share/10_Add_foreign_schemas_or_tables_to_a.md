---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_share/10_Add_foreign_schemas_or_tables_to_a"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create shares for OpenSharing - Add foreign schemas or tables to a share

[← Add managed Iceberg tables to a share](<09_Add_managed_Iceberg_tables_to_a_sh.md>) · [Add foreign Iceberg tables to a share →](<11_Add_foreign_Iceberg_tables_to_a_sh.md>) · section 10/22 of [Create shares for OpenSharing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/22)** - Create OpenSharing shares in Azure Databricks to securely share tables, streaming tables, views, materialized views, metric views, volumes, models, and notebooks with recipients inside or outside your organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakehouse Federation enables you to use Azure Databricks to run queries against external data sources such as PostgreSQL and MySQL. A foreign table's data and metadata stay in the source system. Azure Databricks queries the data there through query federation, and Unity Catalog adds data governance. A foreign schema is a schema of these tables. To learn more about connecting to external sources, see [Connect to external databases and catalogs](<../../06_Data_guides/query_federation.md>).

OpenSharing enables you to securely share foreign data from its original location, without copying data into Azure Databricks, complex network setups, or credential transfers.

Note

This is different from [foreign Delta table](#foreign-delta) sharing, which shares Delta-format tables registered in a foreign catalog such as OneLake or a Hive metastore.

Check that you meet the [requirements](<01_Requirements.md#requirements>) before adding foreign schemas or tables to a share.

### Additional requirements

- You must enable **Serverless compute for workflows, notebooks, and Lakeflow pipelines** in the account where foreign schema or foreign table sharing is set up. See [Connect to serverless compute](<../../18_Compute/serverless.md>).
- When sharing foreign schemas and tables, the data is queried and temporarily materialized on the provider's side. By default, the materialized data is stored in a hidden schema using Azure Databricks [default storage](<../../25_Administration/default_storage.md>). Verify that you meet the [requirements](<../../25_Administration/default_storage.md#requirements>) and observe the [limitations](<../../25_Administration/default_storage.md#limitations>) for default storage.

  For details about default storage regional availability, see [Serverless availability](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#serverless-azure).

  To opt out the use of Azure Databricks default storage and use your own storage for temporary materialization, open a [support case](https://azure.microsoft.com/support/options/).

  Important

  Foreign tables that are too large to materialize can't be shared. If materialization exceeds limits, the query fails.

### Limitations

- Shared foreign tables don't support `LIMIT` clauses or predicate pushdown. The system fully materializes all query results before returning them to the recipient, regardless of query filters.

### Recommended usage patterns

Query results are generated on-demand for each query, so foreign table and schema sharing might not be as cost-efficient compared to sharing tables or materialized views. Azure Databricks recommends the following to improve performance:

- Keep the size of typical query results less than 10 GBs.
- Use ad-hoc exploratory queries instead of frequent data dumps.
- When using cloud-token sharing, consider sharing materialized views created on top of foreign tables for cost-efficiency and better performance.

### Share the foreign schema or table with a recipient

To add foreign schemas or tables to a share, use Catalog Explorer, the Databricks Unity Catalog CLI, or SQL commands in an Azure Databricks notebook or the Databricks SQL query editor.

#### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared by me** tab, find the share you want to add a foreign table or schema to and click its name.
4. Click **Manage assets > Edit assets**.
5. On the **Edit assets** page, search or browse for the foreign table or schema that you want to share and select it.
6. (Optional) In the **Alias** column, click ![Speech bubble plus icon.](<../../_media/speechbubbleplusicon_77e838_a12ba1.svg>) to specify an alias, or alternate foreign schema or table name, to make the foreign schema or table name more readable. The alias is the name that the recipient sees and must use in queries. Recipients cannot use the actual foreign schema or table name if an alias is specified.
7. Click **Save**.

#### SQL

```sql
ALTER SHARE <share-name>
  ADD {TABLE | SCHEMA} {federated_catalog.federated_schema.federated_table | federated_catalog.federated_schema}
  [COMMENT "<comment>"]
  [AS <alias>];
```

Options include:

- `AS <alias>`: An alternate name, or alias, to make the data asset name more readable. The alias is the data asset name that the recipient sees and must use in queries. Recipients cannot use the actual name if an alias is specified. Use the format `<catalog-name>.<schema-name>.<view-name>`.
- `COMMENT "<comment>"`: Comments appear in the Catalog Explorer UI and when you list and display data asset details using SQL statements.

For more information about `ALTER SHARE` options, see [ALTER SHARE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-share).

#### CLI

```bash
databricks shares update <share-name> \
  --json '{
    “updates”: [
      {
        “action”: “ADD”,
        “data_object”: {
          “name”: “<federated-data-asset-full-name>",
          “data_object_type”: “{TABLE | SCHEMA}”,
          "shared_as": "<foreign-data-asset-alias>",
          “comment”: “<comment>”
        }
      }
    ]
  }'
```
