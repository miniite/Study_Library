---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/online_feature_store/04_Publish_a_feature_table_to_an_onli"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/online-feature-store"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Online Feature Stores - Publish a feature table to an online store

[← Add read replicas to an online store](<03_Add_read_replicas_to_an_online_sto.md>) · [Limitations →](<05_Limitations.md>) · section 4/6 of [Databricks Online Feature Stores](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Databricks Online Feature Stores, powered by Databricks Lakebase, serve feature data to real-time applications and model serving endpoints with low latency.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/online-feature-store](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/online-feature-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After your online store is in the **AVAILABLE** state, you can publish feature tables to make them available for low-latency access. The `publish_table` API synchronizes data from your offline feature table to online store created using `create_online_store` API. Review the table below to ensure that your source offline table was created correctly for the real-time use case.

| Use case | Create the offline feature table using this method |
| --- | --- |
| Only the **latest** feature values for each entity ID are available in the online store for real-time applications. Multiple rows with the same primary key value but different time series key values may exist in the offline data source, and will be deduplicated in the publish pipeline. This case is most frequently used for online model or feature serving endpoints. | [Create table **with** time series designation](<../time_series/_index.md>) |
| The latest and all previous time series feature values from offline table are available in the online store for access by real-time applications. All rows from the source (offline) table are published without deduplication. Use this only when an endpoint must retrieve a specific historical feature value by entity ID and an exact date/timestamp — for example, to verify or back-test predictions against the exact feature values that were served at a past point in time. This is an exact-match lookup on a string primary key, not a point-in-time (as-of) or temporal range query. To use a `DATE` or `TIMESTAMP` column as a plain lookup key (without time series semantics), change the column type to `STRING`. | [Create table **without** time series designation](<../feature_tables_uc/_index.md>) |

### Prerequisites for publishing to online stores

All feature tables (with or without time series) must meet these requirements before publishing:

1. **Primary key constraint**: Required for online store publishing
2. **Non-nullable primary keys**: Primary key columns cannot contain NULL values
3. **Change Data Feed enabled**: Required for the `CONTINUOUS` and `TRIGGERED` publish modes. See [Use change data feed](<../../21_Tables/change_data_feed/_index.md>) for how to enable Delta Table Change Data Feed, and [Publish modes](#publish-modes) for a discussion of publish modes.

```sql
-- Enable CDF if not already enabled
ALTER TABLE catalog.schema.your_feature_table
SET TBLPROPERTIES ('delta.enableChangeDataFeed' = 'true');

-- Ensure primary key columns are not nullable
ALTER TABLE catalog.schema.your_feature_table
ALTER COLUMN user_id SET NOT NULL;
```

### Publish a feature table

To publish a feature table to an online store:

```python
from databricks.ml_features.entities.online_store import DatabricksOnlineStore

# Get the online store instance
# For Lakebase Autoscaling projects creating using the Lakebase API or UI,
# `name` is the last part of the resouce name: projects/{online_store_name}
online_store = fe.get_online_store(name="my-online-store")

# Publish the feature table to the online store
fe.publish_table(
    online_store=online_store,
    source_table_name="catalog_name.schema_name.feature_table_name",
    # for online_table_name, the catalog name, schema name, and table name each are limited to a maximum of 63 bytes
    online_table_name="catalog_name.schema_name.online_feature_table_name",
    # `publish_mode` argument is optional and defaults to "TRIGGERED" mode if not specified
)
```

The `publish_table` operation does the following:

1. Create a table in the online store if it doesn't exist.
2. Sync the feature data from the offline feature table to the online store.
3. Set up the necessary infrastructure for keeping the online store in sync with the offline table.

`publish_table` always uses the default branch of the Lakebase Autoscaling project.

### Publish modes

The `publish_mode` parameter determines how and when the online table is updated with changes from the offline feature table.

See [Sync modes](<../../08_Lakebase_Postgres/sync_tables/_index.md>) for full details on the supported modes.

The supported modes are summarized below:

| Mode | Description |
| --- | --- |
| `TRIGGERED` | Default. Incrementally updates the online table with changes from the offline table using the API or on a schedule. Options to trigger the data sync periodically:   - Create a notebook that runs `publish_table`. Create a scheduled Lakeflow Job that runs this notebook to incrementally update the online features. See [Notebook task for jobs](<../../07_Data_Engineering/notebook.md>). - Schedule updates to the pipeline with id from the returned object of `publish_table`. See [Run a pipeline update](<../../07_Data_Engineering/updates/_index.md>).   This mode requires Change Data Feed to be enabled on the offline table. See [Prerequisites for publishing to online stores](#prerequisites-for-publishing-to-online-stores). |
| `CONTINUOUS` | The online table is set up with a streaming pipeline to immediately update the online store as new data written to the offline feature table. |
| `SNAPSHOT` | Performs a one-time sync that copies all data from the source table to the online store. This mode is efficient when there are large number of updates on existing rows between two sync operations. |

The `publish_mode` parameter replaces the `streaming` parameter starting from v0.13.0.1 and prior versions. For backward compatibility, if `streaming=True` is passed, it is equivalent to setting `publish_mode="CONTINUOUS"`.

### Delete an online table

To delete an online table, use the Databricks SDK:

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()
w.feature_store.delete_online_table(online_table_name="catalog_name.schema_name.online_feature_table_name")
```

Important

This is the *only* recommended method for deleting an online table. It removes the the table from both Unity Catalog and the database. Other methods such as the Databricks SQL command [`DROP TABLE`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-drop-table) or the Python SDK command to [delete a synced table](<../../08_Lakebase_Postgres/sync_tables/08_Delete_a_synced_table.md#delete-a-synced-table>) *do not* delete the table from underlying database storage.

## Explore and query online features

After your published table status shows as "AVAILABLE", you can explore and query the feature data in several ways:

**Unity Catalog UI**: Navigate to the online table in Unity Catalog to view sample data and explore the schema directly in the UI. This provides a convenient way to inspect your feature data and verify that the publishing process completed successfully.

**SQL Editor**: For more advanced querying and data exploration, you can use the SQL editor to run PostgreSQL queries against your online feature tables. This allows you to perform complex queries, joins, and analysis on your feature data. For detailed instructions on using the SQL editor with online stores, see [Query from Lakebase SQL Editor](<../../08_Lakebase_Postgres/sql_editor.md>).

## Use online features in real-time applications

To serve features to real-time applications and services, create a feature serving endpoint. See [Serve feature tables](<../feature_function_serving/_index.md>).

Models that are trained using features from Databricks automatically track lineage to the features they were trained on. When deployed as endpoints, these models use Unity Catalog to find appropriate features in online stores. For details, see [Use features in online workflows](<../online_workflows.md>).

## Delete an online store

To delete an online store:

```python
fe.delete_online_store(name="my-online-store")
```

Note

Deleting an online published table can lead to unexpected failures in downstream dependencies. Before you delete a table, you should ensure that its online features are no longer used by model serving or feature serving endpoints.

## Cost optimization best practices

- **Reuse online stores**: You can publish multiple feature tables to a single online store. For development, testing, and training scenarios, we recommend sharing one online store across multiple projects or users rather than creating separate stores.
- **Right-size capacity**: Start with CU\_2 for testing and only scale up or down based on performance and cost.
- **Delete online stores that are not in use**: Online stores continuously incur costs. [Delete online stores](#delete-an-online-store) that are no longer needed.
