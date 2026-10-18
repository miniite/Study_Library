---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ui"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/workspace-feature-store/ui"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Explore features and lineage (legacy)

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/workspace-feature-store/ui)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about feature discoverability and lineage tracking with Databricks Feature Store. Search for feature tables, identify source data and downstream models and jobs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/workspace-feature-store/ui](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/workspace-feature-store/ui); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This documentation covers the legacy Workspace Feature Store. Databricks recommends using [Feature Engineering in Unity Catalog](<feature_tables_uc/_index.md>). If your workspace is enabled for Unity Catalog, see [Explore feature tables in Unity Catalog](<ui_uc.md>) for information about feature discovery and lineage.

With Databricks Workspace Feature Store, you can:

- Search for feature tables by feature table name, feature, data source, or tag.
- Control access to feature tables.
- Identify the data sources used to create a feature table.
- Identify models that use a particular feature.
- Add a tag to a feature table.
- Check feature freshness.

To access the Workspace Feature Store UI, in the sidebar, under **AI/ML**, click **Features**. A table lists all of the available feature tables, along with the features in the table and the following metadata:

- Who created the feature table.
- Data sources used to compute the feature table.
- Online stores where the feature table has been published.
- Scheduled jobs that compute the features in the feature table.
- The last time a notebook or job wrote to the feature table.

![Feature store page](<../_media/feature_store_ui_605d73_a952df.png>)

## Search and browse for feature tables

Use the search box to search for feature tables. You can enter all or part of the name of a feature table, a feature, or a data source used for feature computation. You can also enter all or part of the key or value of a tag. Search text is case-insensitive.

![Feature search example](<../_media/feature_search_example_c36e02_694327.png>)

## Control access to feature tables

See [Access control (legacy)](<access_control.md>).

## Track feature lineage and freshness

In the UI you can track both how a feature was created and where it is used. For example, you can track the raw data sources, notebooks, and jobs that were used to compute the features. You can also track the online stores where the feature is published, the models trained with it, the serving endpoints that access it, and the notebooks and jobs that read it.

Click the name of any feature table to display the feature table page.

On the feature table page, the **Producers** table provides information about all of the notebooks and jobs that write to this feature table so you can easily confirm the status of scheduled jobs and the freshness of the feature table.

![producers table](<../_media/producers_table_c527c6_dd98ad.png>)

The **Features** table lists all of the features in the table and provides links to the models, endpoints, jobs, and notebooks that use the feature.

![features table](<../_media/features_table_02507a_09f610.png>)

To return to the main features UI page, click **Features** near the top of the page.

## Add a tag to a feature table

Tags are key-value pairs that you can create and use to [search for feature tables](#search-and-browse-for-feature-tables).

1. On the feature table page, click ![Tag icon](<../_media/tags_ad9deb_cd62a4.png>) if it is not already open. The tags table appears.

   ![tag table](<../_media/tags_open_f35860_627427.png>)
2. Click in the **Name** and **Value** fields and enter the key and value for your tag.
3. Click **Add**.

   ![add tag](<../_media/tag_add_ad6d03_e7086d.png>)

### Edit or delete a tag

To edit or delete an existing tag, use the icons in the **Actions** column.

![tag actions](<../_media/tag_edit_or_delete_3720b1_28d5b1.png>)
