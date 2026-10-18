---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_function_serving/07_Update_dependencies_of_a_live_Feat"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-function-serving"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serve feature tables - Update dependencies of a live Feature Serving endpoint

[← Update an endpoint](<06_Update_an_endpoint.md>) · [Delete an endpoint →](<08_Delete_an_endpoint.md>) · section 7/8 of [Serve feature tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Serve feature tables from Unity Catalog for real-time access using Feature Serving endpoints backed by a FeatureSpec, for models and applications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-function-serving](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-function-serving); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A Feature Serving endpoint resolves its dependencies when it is first built and deployed: the privileges its service principal needs to read the online table (`USE CATALOG`, `USE SCHEMA`, and `SELECT`), and `EXECUTE` on the Unity Catalog UDF described in its `FeatureSpec`. The endpoint fixes these permissions at build time and doesn't re-resolve them on a plain redeploy or restart. If you recreate the online table or UDF, the endpoint loses permission on it. If you update the UDF in place, the endpoint keeps running the original version. Feature lookups can fail, or silently use the old UDF logic, even while the endpoint continues to report **Ready**.

For both online tables and on-demand UDFs, Databricks recommends a versioned migration: create a new version of the dependency, create a new endpoint against it, and migrate traffic to the new endpoint. This helps you avoid downtime and the failure modes described in this section.

### Recreate an online table

Warning

Don't delete and recreate an online table in place under a live Feature Serving endpoint.

When you create an endpoint, Model Serving grants the endpoint's service principal `USE CATALOG` on the online table's catalog, `USE SCHEMA` on its schema, and `SELECT` on the online table. Deleting and recreating the table, even with the same name, creates a new securable in Unity Catalog, so the `SELECT` grant doesn't carry over. The service principal loses access to the table, OAuth token minting fails, and the connection to the online store falls back to password authentication and fails. Feature lookups then fail with errors such as `KeyError: 'OAUTH_TOKEN'` or `password authentication failed`.

These failures are easy to miss: the endpoint still reports **Ready** and the sync pipeline still shows successful runs, while lookups fail. Changing an online table's sync mode (for example, between `CONTINUOUS` and `SNAPSHOT`) can't be done in place and requires recreating the table, which can trigger this problem as well.

An endpoint doesn't read a specific online table. It looks up features through the offline feature table named in its `FeatureSpec`, and when a feature table is published to more than one online table, the endpoint uses the oldest one. Publishing the same feature table to a second online table doesn't move an endpoint to the new online table. See [Online Feature Store limitations](<../online_feature_store/05_Limitations.md#limitations>).

To minimize downtime, version the offline feature table as well as the online table:

1. Create a new offline feature table, and include the version in its name (for example, `customer_features_v2`).
2. Publish the new feature table to a new online table. See [Publish a feature table](<../online_feature_store/04_Publish_a_feature_table_to_an_onli.md#publish-a-feature-table>).
3. Create a new `FeatureSpec` that uses the new feature table, and create a new Feature Serving endpoint that serves it.
4. Migrate traffic to the new endpoint. After the old endpoint no longer receives traffic, delete it and its online table.

### Update an on-demand UDF

Warning

Don't modify a Unity Catalog UDF used by a `FeatureSpec` in place.

A `FeatureSpec`'s on-demand UDF is built into the serving endpoint at deployment time. A plain refresh or redeploy reuses the same UDF in that serving image. An in-place update to the UDF under the same name doesn't take effect. If you drop and recreate the UDF, the endpoint also loses `EXECUTE` on it, so lookups that use the UDF fail.

`FeatureSpec`s and UDFs have no version field, so version by name: create a new UDF and a new `FeatureSpec`, create a new endpoint that uses the new `FeatureSpec`, and migrate traffic to it. See [Create a `FeatureSpec`](#create-a-featurespec).

See [On-demand feature computation](<../on_demand_features/_index.md>).

### Recover an endpoint after an in-place change

If you already changed a dependency in place, rebuild the endpoint so that it re-resolves its dependencies. Create a new `FeatureSpec` (or, for a Model Serving endpoint, register a new model version), and [update the endpoint](#update-an-endpoint) to serve it. Changing what the endpoint serves rebuilds the endpoint, which provisions a new service principal and re-runs permission setup. None of these reliably rebuild the endpoint: stopping and starting it, a plain redeploy, or changing an environment variable.
