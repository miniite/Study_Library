---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_share/19_Add_FeatureSpecs_to_a_share"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create shares for OpenSharing - Add `FeatureSpecs` to a share

[← Add Python UDFs to a share](<18_Add_Python_UDFs_to_a_share.md>) · [Add models to a share →](<20_Add_models_to_a_share.md>) · section 19/22 of [Create shares for OpenSharing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 19/22)** - Create OpenSharing shares in Azure Databricks to securely share tables, streaming tables, views, materialized views, metric views, volumes, models, and notebooks with recipients inside or outside your organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A `FeatureSpec` is a user-defined set of features and functions. Recipients can create a Feature Serving Endpoint from the shared `FeatureSpec`. To learn how to create `FeatureSpecs`, see [Create a `FeatureSpec`](<../../15_Machine_learning/feature_function_serving/02_Create_a_FeatureSpec.md#create-a-featurespec>).

Check that you meet the [requirements](<01_Requirements.md#requirements>) before adding `FeatureSpecs` to a share.

### Additional requirements

- All dependencies must be added to the share. When using the UI to add a `FeatureSpec` to a share, all dependencies should automatically be added to the share.
- If a dependency is added to the model, it must be added to the share as well.

### Additional limitations

- If this asset is a dependency of another model, you cannot specify an alias.
- You cannot share `FeatureSpecs` with an open recipient.

### Share `FeatureSpecs` with a recipient

This section describes how to add `FeatureSpecs` to a share using Catalog Explorer, the Databricks CLI, or SQL commands in an Azure Databricks notebook or SQL query editor. If you prefer to use the Unity Catalog REST API, see [PATCH
/api/2.1/unity-catalog/shares/](https://docs.databricks.com/api/workspace/shares/update) in the REST API reference.

#### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared by me** tab, find the share you want to add a `FeatureSpec` to and click its name.
4. Click **Manage assets > Edit assets**.
5. On the **Edit assets** page, search or browse for the `FeatureSpec` that you want to share and select it.

   Alternatively, you can select the entire schema that contains the `FeatureSpec`. See [Add schemas to a share](#schemas).
6. (Optional) Click ![Speech bubble plus icon.](<../../_media/speechbubbleplusicon_77e838_a12ba1.svg>) under the **Alias** column to specify an alternate `FeatureSpec` name, or **Alias**, to make the `FeatureSpec` name more readable.

   Aliases are not available if you select an entire schema.

   The alias is the name that the recipient sees and must use in queries. If an alias is specified, recipients cannot use the actual `FeatureSpec` name.
7. If there are any dependencies, the **Add all dependencies** dialog tells you that they are all automatically added. Click **Add all dependencies**.
8. Click **Save**.

#### SQL

Run the following command, which uses `ADD MODEL`, in a notebook or the Databricks SQL query editor:

```sql
ALTER SHARE <share-name> ADD MODEL <catalog-name>.<schema-name>.<featurespec-name>
   [AS <alias>];
```

--Options include:

- `AS <alias>`: An alternate `FeatureSpec` name, or alias, to make the `FeatureSpec` name more readable. The alias is the `FeatureSpec` name that the recipient sees and must use in queries. Recipients cannot use the actual `FeatureSpec` name if an alias is specified. Use the format `<schema-name>.<featurespec-name>`.

For more information about `ALTER SHARE` options, see [ALTER SHARE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-share).

#### CLI

Run the following command, which specifies the object type as model, using Databricks CLI 0.210 or above:

```bash
 databricks shares update <share-name> \
   --json '{
     "updates": [
       {
         "action": "ADD",
         "data_object": {
           "name": "<featurespec-full-name>",
           "data_object_type": "MODEL",
           "string_shared_as": "<featurespec-alias>"
         }
       }
     ]
   }'
```

`"string_shared_as": "<volume-alias>"` is optional and provides an alternate `FeatureSpec` name, or alias, to make the `FeatureSpec` name more readable. The alias is the `FeatureSpec` name that the recipient sees and must use in queries. Recipients cannot use the actual `FeatureSpec` name if an alias is specified. Use the format `<schema-name>.<featurespec-name>`.

To learn about additional parameters, run `databricks shares update --help` or see [PATCH /api/2.1/unity-catalog/shares/](https://docs.databricks.com/api/workspace/shares/update) in the REST API reference.
