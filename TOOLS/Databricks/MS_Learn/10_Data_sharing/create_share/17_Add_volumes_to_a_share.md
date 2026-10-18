---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_share/17_Add_volumes_to_a_share"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create shares for OpenSharing - Add volumes to a share

[← Add metric views to a share](<16_Add_metric_views_to_a_share.md>) · [Add Python UDFs to a share →](<18_Add_Python_UDFs_to_a_share.md>) · section 17/22 of [Create shares for OpenSharing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 17/22)** - Create OpenSharing shares in Azure Databricks to securely share tables, streaming tables, views, materialized views, metric views, volumes, models, and notebooks with recipients inside or outside your organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Volumes are Unity Catalog objects that represent a logical volume of storage in a cloud object storage location. They are intended primarily to provide governance over non-tabular data assets. See [What are Unity Catalog volumes?](<../../06_Data_guides/volumes/_index.md>).

Check that you meet the [requirements](<01_Requirements.md#requirements>) before adding volumes to a share.

### Additional requirements

- Volume sharing is supported only in Databricks-to-Databricks sharing.
- You must use a SQL warehouse on version 2023.50 or above or a compute resource on Databricks Runtime 14.1 or above when you add a volume to a share.
- If the volume storage on the provider side has custom network configurations (such as a firewall or private link), then the provider must verify that the recipient's data plane addresses are properly allowlisted to be able to connect to the storage location of the volume. Catalog Explorer might not display the volumes correctly on the recipient side.

Note

Volume comments are included in shares that are shared with a recipient using Databricks-to-Databricks sharing on or after July 25, 2024. If you want to start sharing comments through a share that was shared with a recipient before the release date, you must revoke and re-grant recipient access to trigger comment sharing.

### Share volumes with a recipient

This section describes how to add volumes to a share using Catalog Explorer, the Databricks CLI, or SQL commands in an Azure Databricks notebook or SQL query editor. If you prefer to use the Unity Catalog REST API, see [PATCH
/api/2.1/unity-catalog/shares/](https://docs.databricks.com/api/workspace/shares/update) in the REST API reference.

#### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared by me** tab, find the share you want to add a volume to and click its name.
4. Click **Manage assets > Edit assets**.
5. On the **Edit assets** page, search or browse for the volume that you want to share and select it.

   Alternatively, you can select the entire schema that contains the volume. See [Add schemas to a share](#schemas).
6. (Optional) Click ![Speech bubble plus icon.](<../../_media/speechbubbleplusicon_77e838_a12ba1.svg>) under the **Alias** column to specify an alternate volume name, or **Alias**, to make the volume name more readable.

   Aliases are not available if you select an entire schema.

   The alias is the name that the recipient sees and must use in queries. If an alias is specified, recipients cannot use the actual volume name.
7. Click **Save**.

#### SQL

Run the following command in a notebook or the Databricks SQL query editor:

```sql
ALTER SHARE <share-name> ADD VOLUME <catalog-name>.<schema-name>.<volume-name>
   [COMMENT "<comment>"]
   [AS <alias>];
```

Options include:

- `AS <alias>`: An alternate volume name, or alias, to make the volume name more readable. The alias is the volume name that the recipient sees and must use in queries. Recipients cannot use the actual volume name if an alias is specified. Use the format `<schema-name>.<volume-name>`.
- `COMMENT "<comment>"`: Comments appear in the Catalog Explorer UI and when you list and display volume details using SQL statements.

For more information about `ALTER SHARE` options, see [ALTER SHARE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-share).

#### CLI

Run the following command using Databricks CLI 0.210 or above:

```bash
 databricks shares update <share-name> \
   --json '{
     "updates": [
       {
         "action": "ADD",
         "data_object": {
           "name": "<volume-full-name>",
           "data_object_type": "VOLUME",
           "string_shared_as": "<volume-alias>"
         }
       }
     ]
   }'
```

`"string_shared_as": "<volume-alias>"` is optional and provides an alternate volume name, or alias, to make the volume name more readable. The alias is the volume name that the recipient sees and must use in queries. Recipients cannot use the actual volume name if an alias is specified. Use the format `<schema-name>.<volume-name>`.

To learn about additional parameters, run `databricks shares update --help` or see [PATCH /api/2.1/unity-catalog/shares/](https://docs.databricks.com/api/workspace/shares/update) in the REST API reference.

For information about removing volumes from a share, see [Update shares](<../manage_share/_index.md>).
