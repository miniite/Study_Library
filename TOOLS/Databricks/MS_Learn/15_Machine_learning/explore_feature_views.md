---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/explore_feature_views"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/explore-feature-views"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Explore Feature Views in Unity Catalog

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/explore-feature-views)

<!-- explainer:start -->
> **From Microsoft Learn** - Explore Databricks Feature Views and materialization status to discover existing features and debug issues for model training, batch scoring, and online serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/explore-feature-views](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/explore-feature-views); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

As covered in [Feature Views](<feature_views/_index.md>), a Feature View can be registered in Unity Catalog as a logical feature definition and then materialized for more efficient training and inference. After you create and register Feature View definitions in Unity Catalog, you can optionally materialize them. The Feature View definitions and materialization status are viewable from the Catalog Explorer for discovery and debugging.

## Permissions

- To search for and open a Feature View definition, you need the `READ FEATURE` privilege on the Feature View, along with `USE CATALOG` and `USE SCHEMA` on the parent catalog and schema.
- Viewing the status of materialized features requires the same `READ FEATURE` privilege. However, to follow a link to the underlying materialization pipeline, you need access to the workspace that is running that pipeline.

## Use the Catalog Explorer

Feature Views are shown in the Unity Catalog [Catalog Explorer](<../06_Data_guides/catalog_explorer.md>) under the **Functions** heading inside a catalog and schema, alongside any other functions you may have. You can distinguish Feature Views from other functions by the icon used. Feature Views are also visible inside the **Functions** tab inside the Schema details view. See [What are schemas in Azure Databricks?](<../06_Data_guides/schemas.md>) for more information on Unity Catalog schemas.

## Explore Feature Views

Below is an example Feature View details page in the Catalog Explorer. It contains a Definition section and a materialized features section, as discussed below.

![Feature View detail page](<../_media/feature_view_full_1a346a_2b3ffd.png>)

### Definition section

The definition section displays basic information about the feature with links to the underlying source table. A feature view is a Unity Catalog securable object, so principals can be granted permissions in the Permissions tab like any Unity Catalog securable. See [Feature Views](<feature_views/_index.md>) for more information about Feature View definitions.

![Feature view definition](<../_media/feature_view_definition_d58c32_1f7dee.png>)

### Materialized features section

When you materialize a Feature View, Databricks stores its computed feature values in a table so they can be reused for model training, batch scoring, and online serving. The materialized features section shows the state of these tables:

- Each materialized feature is backed by a table that holds the feature data at rest. Offline features are stored in a Delta table, while online features are stored in the online Feature Store. You can click through to view the backing table.
- Features are materialized as a group, so a single table holds multiple features, with each feature stored as one column.
- Each backing table is an independent Unity Catalog object, so you govern access to it like any other Unity Catalog table.
- The last materialization time and its success or failure are shown for each materialized feature.

![Feature view materialized features pane](<../_media/feature_view_materialized_d6f016_991509.png>)

### Materialization failures

Before any feature values are computed, Databricks runs a validation job for offline and online materialized features. This job separates user-facing errors, such as permission or configuration errors, from platform errors. Validation errors are surfaced directly on the materialized feature so you can correct the underlying issue.

If the underlying materialization pipeline fails after validation passes, this is likely a platform error that you can report to your Databricks support team for investigation.

The way a feature materializes depends on its [trigger](<materialized_features/_index.md>):

- Features that use a `CronSchedule` or `TableTrigger` are materialized in batches. The results and any error messages are shown in the materialized features section.
- Features that use a `StreamingMode` trigger are materialized by a Lakeflow declarative pipeline. Once the Feature View definition passes validation, a link to the pipeline is shown so that you can view it.

As the materialization pipelines are system-managed, you cannot modify them directly, but you can use the [REST API](<feature_views_api_reference/_index.md>) or the [feature engineering SDK](<python_api.md>) to delete these materialized features and their associated pipelines.

## Limitations

- Feature View batch materialization is not currently visible inside the Jobs & Pipelines tab inside the UI. Feature View materialization pipelines for streaming triggers are, however, visible inside the Jobs & Pipelines tab under the System Managed tab.
- Features are not currently searchable inside the Catalog Explorer and do not show up under the **Recent** tab. However, you can navigate to Feature Views inside the Catalog Explorer.
- You cannot currently set alerts on materialization pipelines.
