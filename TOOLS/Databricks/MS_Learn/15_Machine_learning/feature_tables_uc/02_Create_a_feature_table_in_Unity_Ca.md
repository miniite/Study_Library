---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_tables_uc/02_Create_a_feature_table_in_Unity_Ca"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/uc/feature-tables-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature tables in Unity Catalog - Create a feature table in Unity Catalog

[← Requirements](<01_Requirements.md>) · [Use an existing Delta table in Unity Catalog as a feature table →](<03_Use_an_existing_Delta_table_in_Uni.md>) · section 2/8 of [Feature tables in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Create and work with feature tables in Unity Catalog. Update, browse, and govern feature tables using Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/uc/feature-tables-uc](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/uc/feature-tables-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

You can use an existing Delta table in Unity Catalog that includes a primary key constraint as a feature table. If the table does not have a primary key defined, you must update the table using `ALTER TABLE` DDL statements to add the constraint. See [Use an existing Delta table in Unity Catalog as a feature table](#use-existing-uc-table).

However, adding a primary key to a streaming table or materialized view that was published to Unity Catalog by Lakeflow pipelines requires modifying the schema of the streaming table or materialized view definition to include the primary key and then refreshing the streaming table or materialized view. See [Use a streaming table or materialized view created by Lakeflow pipelines as a feature table](#use-existing-delta-live-table).

Feature tables in Unity Catalog are [Delta tables](<../../21_Tables/delta/_index.md>). Feature tables must have a primary key. Feature tables, like other data assets in Unity Catalog, are accessed using a three-level namespace: `<catalog-name>.<schema-name>.<table-name>`.

You can use Databricks SQL, the Python `FeatureEngineeringClient`, or Lakeflow pipelines to create feature tables in Unity Catalog.

### Databricks SQL

You can use any Delta table with a [primary key constraint](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-table-add-constraint) as a feature table. The following code shows how to create a table with a primary key:

```sql
CREATE TABLE ml.recommender_system.customer_features (
  customer_id int NOT NULL,
  feat1 long,
  feat2 varchar(100),
  CONSTRAINT customer_features_pk PRIMARY KEY (customer_id)
);
```

To create a [time series feature table](<../time_series/_index.md>), add a time column as a primary key column and specify the [`TIMESERIES`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-table-constraint) keyword. The `TIMESERIES` keyword requires Databricks Runtime 13.3 LTS or above.

```sql
CREATE TABLE ml.recommender_system.customer_features (
  customer_id int NOT NULL,
  ts timestamp NOT NULL,
  feat1 long,
  feat2 varchar(100),
  CONSTRAINT customer_features_pk PRIMARY KEY (customer_id, ts TIMESERIES)
);
```

After the table is created, you can write data to it like other Delta tables, and it can be used as a feature table.

### Python

For details about the commands and parameters used in the following examples, see the [Feature Engineering Python API reference](https://api-docs.databricks.com/python/feature-engineering/latest/index.html).

1. Write the Python functions to compute the features. The output of each function should be an Apache Spark DataFrame with a unique primary key. The primary key can consist of one or more columns.
2. Create a feature table by instantiating a `FeatureEngineeringClient` and using `create_table`.
3. Populate the feature table using `write_table`.

```python
from databricks.feature_engineering import FeatureEngineeringClient

fe = FeatureEngineeringClient()

# Prepare feature DataFrame
def compute_customer_features(data):
  ''' Feature computation code returns a DataFrame with 'customer_id' as primary key'''
  pass

customer_features_df = compute_customer_features(df)

# Create feature table with `customer_id` as the primary key.
# Take schema from DataFrame output by compute_customer_features
customer_feature_table = fe.create_table(
  name='ml.recommender_system.customer_features',
  primary_keys='customer_id',
  schema=customer_features_df.schema,
  description='Customer features'
)

# An alternative is to use `create_table` and specify the `df` argument.
# This code automatically saves the features to the underlying Delta table.

# customer_feature_table = fe.create_table(
#  ...
#  df=customer_features_df,
#  ...
# )

# To use a composite primary key, pass all primary key columns in the create_table call

# customer_feature_table = fe.create_table(
#   ...
#   primary_keys=['customer_id', 'date'],
#   ...
# )

# To create a time series table, set the timeseries_columns argument

# customer_feature_table = fe.create_table(
#   ...
#   primary_keys=['customer_id', 'date'],
#   timeseries_columns='date',
#   ...
# )
```

### Create a feature table in Unity Catalog with Lakeflow pipelines

Note

Lakeflow pipelines support for table constraints is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). The following code examples must be run using the Lakeflow pipelines [preview channel](https://learn.microsoft.com/en-us/azure/databricks/release-notes/dlt/#runtime-channels).

Any table published from Lakeflow pipelines that includes a [primary key constraint](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-table-add-constraint) can be used as a feature table. To create a table in a pipeline with a primary key, you can use either Databricks SQL or the [Lakeflow pipelines Python programming interface](<../../07_Data_Engineering/python_ref.md>).

To create a table in a pipeline with a primary key, use the following syntax:

#### Databricks SQL

```sql
CREATE MATERIALIZED VIEW customer_features (
  customer_id int NOT NULL,
  feat1 long,
  feat2 varchar(100),
  CONSTRAINT customer_features_pk PRIMARY KEY (customer_id)
) AS SELECT * FROM ...;
```

#### Python

```python
from pyspark import pipelines as dp

@dp.materialized_view(
  schema="""
          customer_id int NOT NULL,
          feat1 long,
          feat2 varchar(100),
          CONSTRAINT customer_features_pk PRIMARY KEY (customer_id)
    """)
def customer_features():
  return ...
```

To create a [time series feature table](<../time_series/_index.md>), add a time column as a primary key column and specify the [`TIMESERIES`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-table-constraint) keyword.

#### Databricks SQL

```sql
CREATE MATERIALIZED VIEW customer_features (
  customer_id int NOT NULL,
  ts timestamp NOT NULL,
  feat1 long,
  feat2 varchar(100),
  CONSTRAINT customer_features_pk PRIMARY KEY (customer_id, ts TIMESERIES)
) AS SELECT * FROM ...;
```

#### Python

```python
from pyspark import pipelines as dp

@dp.materialized_view(
  schema="""
    customer_id int NOT NULL,
    ts timestamp NOT NULL,
    feat1 long,
    feat2 varchar(100),
    CONSTRAINT customer_features_pk PRIMARY KEY (customer_id, ts TIMESERIES)
    """)
def customer_features():
  return ...
```

After the table is created, you can write data to it like other Lakeflow pipelines datasets, and it can be used as a feature table.
