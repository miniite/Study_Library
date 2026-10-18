---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_share/13_Add_views_to_a_share"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create shares for OpenSharing - Add views to a share

[← Add foreign Delta tables to a share](<12_Add_foreign_Delta_tables_to_a_shar.md>) · [Add dynamic views to a share to filter rows and columns →](<14_Add_dynamic_views_to_a_share_to_fi.md>) · section 13/22 of [Create shares for OpenSharing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/22)** - Create OpenSharing shares in Azure Databricks to securely share tables, streaming tables, views, materialized views, metric views, volumes, models, and notebooks with recipients inside or outside your organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Views are read-only objects created from one or more tables or other views. A view can be created from tables and other views that are contained in multiple schemas and catalogs in a Unity Catalog metastore. See [Create and manage views](<../../06_Data_guides/create_views.md>).

When sharing views, the data is queried and temporarily materialized. The materialized data is stored in the storage location of the view's parent schema or catalog, or in the metastore root location.

Check that you meet the [requirements](<01_Requirements.md#requirements>) before adding views to a share.

### Additional requirements

- Shareable views must be defined on Delta tables, foreign tables, other shareable views, or local materialized views and streaming tables.
- You must use a SQL warehouse or a compute on Databricks Runtime 13.3 LTS or above when you add a view to a share.
- If your workspace has workspace-catalog bindings enabled, check that the workspace has read and write access to the catalog. For more information, see [Workspace-catalog binding](<../../27_Unity_Catalog/workspace_catalog_binding.md>).
- When sharing views, the data might be queried and temporarily materialized on the provider side, depending on the recipient's compute type and account relationship. The materialized data is stored in the storage location of the view's parent schema or catalog, or in the metastore root location. For details about when materialization occurs and who pays for it, see [Do recipients have direct access to the underlying data in shared views, materialized views, and streaming tables?](<../opensharing/_index.md>) and [How do I incur and check OpenSharing costs?](<../opensharing/_index.md>).
- If the storage location has custom network configurations, such as a firewall or private link, you must verify that your recipients are allowlisted to connect to the storage location. For instructions on configuring firewall rules for serverless compute, see [Configure a firewall for serverless compute access](<../../26_Security_compliance/serverless_firewall_config/_index.md>).

- Alternatively, use [Share data behind a firewall with SecureConnect](<../secureconnect_provider/_index.md>) to broker access without per-recipient allowlisting.

### Limitations

- You cannot share views that reference shared tables or shared views.
- If the recipient doesn't have direct access to the underlying data, `LIMIT` clauses and predicate pushdown aren't supported. The system fully materializes all query results before returning them to the recipient, regardless of query filters. See [Do recipients have direct access to the underlying data in shared views, materialized views, and streaming tables?](<../opensharing/_index.md>).

### Share views with a recipient

This section describes how to add views to a share using Catalog Explorer, Databricks CLI, or SQL commands in an Azure Databricks notebook or the Databricks SQL query editor. If you prefer to use the Unity Catalog REST API, see [PATCH /api/2.1/unity-catalog/shares/](https://docs.databricks.com/api/workspace/shares/update) in the REST API reference.

#### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared by me** tab, find the share you want to add a view to and click its name.
4. Click **Manage assets > Add data assets**.
5. On the **Add tables** page, search or browse for the view that you want to share and select it.
6. (Optional) Click ![Speech bubble plus icon.](<../../_media/speechbubbleplusicon_77e838_a12ba1.svg>) under the **Alias** column to specify an alternate view name, or **Alias**, to make the view name more readable. The alias is the name that the recipient sees and must use in queries. Recipients cannot use the actual view name if an alias is specified.
7. Click **Save**.

#### SQL

Run the following command in a notebook or the Databricks SQL query editor:

```sql
ALTER SHARE <share-name> ADD VIEW <catalog-name>.<schema-name>.<view-name>
   [COMMENT "<comment>"]
   [AS <alias>];
```

Options include:

- `AS <alias>`: An alternate view name, or alias, to make the view name more readable. The alias is the view name that the recipient sees and must use in queries. Recipients cannot use the actual view name if an alias is specified. Use the format `<schema-name>.<view-name>`.
- `COMMENT "<comment>"`: Comments appear in the Catalog Explorer UI and when you list and display view details using SQL statements.

For more information about `ALTER SHARE` options, see [ALTER SHARE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-share).

#### CLI

Run the following Databricks CLI command:

```bash
databricks shares update <share-name> \
  --json '{
    "updates": [
      {
        "action": "ADD",
        "data_object": {
          "name": "<view-full-name>",
          "data_object_type": "VIEW",
          "shared_as": "<view-alias>"
        }
      }
    ]
  }'
```

`"shared_as": "<view-alias>"` is optional and provides an alternate view name, or alias, to make the view name more readable. The alias is the view name that the recipient sees and must use in queries. Recipients cannot use the actual view name if an alias is specified. Use the format `<schema-name>.<view-name>`.

To learn about additional parameters, run `databricks shares update --help` or see [PATCH /api/2.1/unity-catalog/shares/](https://docs.databricks.com/api/workspace/shares/update) in the REST API reference.

For information about removing views from a share, see [Update shares](<../manage_share/_index.md>).
