---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_share/20_Add_models_to_a_share"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create shares for OpenSharing - Add models to a share

[← Add `FeatureSpecs` to a share](<19_Add_FeatureSpecs_to_a_share.md>) · [Add notebook files to a share →](<21_Add_notebook_files_to_a_share.md>) · section 20/22 of [Create shares for OpenSharing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 20/22)** - Create OpenSharing shares in Azure Databricks to securely share tables, streaming tables, views, materialized views, metric views, volumes, models, and notebooks with recipients inside or outside your organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Check that you meet the [requirements](<01_Requirements.md#requirements>) before adding models to a share.

Note

Model comments and model version comments are included in shares that are shared using Databricks-to-Databricks sharing.

### Additional requirements

- Model sharing is supported only in Databricks-to-Databricks sharing.
- You must use a SQL warehouse on version 2023.50 or above or a compute resource on Databricks Runtime 14.0 or above when you add a model to a share.

### Share models with a recipient

This section describes how to add models to a share using Catalog Explorer, the Databricks CLI, or SQL commands in an Azure Databricks notebook or SQL query editor. If you prefer to use the Unity Catalog REST API, see [PATCH
/api/2.1/unity-catalog/shares/](https://docs.databricks.com/api/workspace/shares/update) in the REST API reference.

To add models to a share:

#### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared by me** tab, find the share you want to add a model to and click its name.
4. Click **Manage assets > Edit assets**.
5. On the **Edit assets** page, search or browse for the model that you want to share and select it.

   Alternatively, you can select the entire schema that contains the model. See [Add schemas to a share](#schemas).
6. (Optional) Click ![Speech bubble plus icon.](<../../_media/speechbubbleplusicon_77e838_a12ba1.svg>) under the **Alias** column to specify an alternate model name, or **Alias**, to make the model name more readable.

   Aliases are not available if you select an entire schema.

   The alias is the name that the recipient sees and must use in queries. Recipients cannot use the actual model name if an alias is specified.
7. Click **Save**.

#### SQL

Run the following command in a notebook or the Databricks SQL query editor:

```sql
ALTER SHARE <share-name> ADD MODEL <catalog-name>.<schema-name>.<model-name>
   [COMMENT "<comment>"]
   [AS <alias>];
```

Options include:

- `AS <alias>`: An alternate model name, or alias, to make the model name more readable. The alias is the model name that the recipient sees and must use in queries. Recipients cannot use the actual model name if an alias is specified. Use the format `<schema-name>.<model-name>`.
- `COMMENT "<comment>"`: Comments appear in the Catalog Explorer UI and when you list and display model details using SQL statements.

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
           "name": "<model-full-name>",
           "data_object_type": "MODEL",
           "string_shared_as": "<model-alias>"
         }
       }
     ]
   }'
```

`"string_shared_as": "<model-alias>"` is optional and provides an alternate model name, or alias, to make the model name more readable. The alias is the model name that the recipient sees and must use in queries. Recipients cannot use the actual model name if an alias is specified. Use the format `<schema-name>.<model-name>`.

To learn about additional parameters, run `databricks shares update --help` or see [PATCH /api/2.1/unity-catalog/shares/](https://docs.databricks.com/api/workspace/shares/update) in the REST API reference.

For information about removing models from a share, see [Update shares](<../manage_share/_index.md>).
