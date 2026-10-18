---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_tables_uc/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/uc/feature-tables-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature tables in Unity Catalog - Requirements

[← overview](<_index.md>) · [Create a feature table in Unity Catalog →](<02_Create_a_feature_table_in_Unity_Ca.md>) · section 1/8 of [Feature tables in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Create and work with feature tables in Unity Catalog. Update, browse, and govern feature tables using Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/uc/feature-tables-uc](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/uc/feature-tables-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Feature Engineering in Unity Catalog requires Databricks Runtime 13.2 or above. In addition, the Unity Catalog metastore must have [Privilege Model Version 1.0](https://learn.microsoft.com/en-us/azure/databricks/archive/unity-catalog/upgrade-privilege-model).

## Install Feature Engineering in Unity Catalog Python client

Feature Engineering in Unity Catalog has a Python client `FeatureEngineeringClient`. The class is available on PyPI with the `databricks-feature-engineering` package and is pre-installed in Databricks Runtime 13.3 LTS ML and above. If you use a non-ML Databricks Runtime, you must install the client manually. Use the [compatibility matrix](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/#feature-engineering-compatibility-matrix) to find the correct version for your Databricks Runtime version.

```python
%pip install databricks-feature-engineering

dbutils.library.restartPython()
```

## Create a catalog and a schema for feature tables in Unity Catalog

You must create a new [catalog](<../../06_Data_guides/catalogs.md>) or use an existing catalog for feature tables.

To create a new catalog, you must have the `CREATE CATALOG` privilege on the [metastore](<../../27_Unity_Catalog/securable_objects/02_Metastore.md#metastore>).

```sql
CREATE CATALOG IF NOT EXISTS <catalog-name>
```

To use an existing catalog, you must have the `USE CATALOG` privilege on the catalog.

```sql
USE CATALOG <catalog-name>
```

Feature tables in Unity Catalog must be stored in a [schema](<../../06_Data_guides/schemas.md>). To create a new schema in the catalog, you must have the `CREATE SCHEMA` privilege on the catalog.

```sql
CREATE SCHEMA IF NOT EXISTS <schema-name>
```
