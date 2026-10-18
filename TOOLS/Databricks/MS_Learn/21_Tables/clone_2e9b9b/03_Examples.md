---
id: "TOOLS/Databricks/MS_Learn/21_Tables/clone_2e9b9b/03_Examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Clone a table on Azure Databricks - Examples

[← Permissions](<02_Permissions.md>) · [Clone operation behavior for legacy Hive metastore →](<04_Clone_operation_behavior_for_legac.md>) · section 3/4 of [Clone a table on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Clone a Delta Lake or Apache Iceberg table on Azure Databricks to create an independent copy at a specific version. Deep clones copy both data and metadata. Shallow clones copy only metadata and reference source data files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone](https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Create deep or shallow clones

The following code examples demonstrate how to create deep and shallow clones:

#### SQL

Create a deep clone:

```sql
CREATE TABLE target_table CLONE source_table;
```

Replace an existing target:

```sql
CREATE OR REPLACE TABLE target_table CLONE source_table;
```

Create a deep clone, or skip if the target already exists:

```sql
CREATE TABLE IF NOT EXISTS target_table CLONE source_table;
```

Create a shallow clone at the latest version, at a specific version, or at a specific timestamp. The timestamp can be a date string like `'2019-01-01'` or an expression like `date_sub(current_date(), 1)`.

```sql
CREATE TABLE target_table SHALLOW CLONE source_table;

CREATE TABLE target_table SHALLOW CLONE source_table VERSION AS OF version;

CREATE TABLE target_table SHALLOW CLONE source_table TIMESTAMP AS OF timestamp_expression;
```

#### Python

The Python `DeltaTable` API is specific to Delta Lake.

Clone the source at the latest version:

```python
from delta.tables import *

deltaTable = DeltaTable.forName(spark, "source_table")
deltaTable.clone(target="target_table", isShallow=True, replace=False)
```

Clone the source at a specific version:

```python
deltaTable.cloneAtVersion(version=1, target="target_table", isShallow=True, replace=False)
```

Clone the source at a specific timestamp:

```python
deltaTable.cloneAtTimestamp(timestamp="2019-01-01", target="target_table", isShallow=True, replace=False)
```

#### Scala

The Scala `DeltaTable` API is specific to Delta Lake.

Clone the source at the latest version:

```scala
import io.delta.tables._

val deltaTable = DeltaTable.forName(spark, "source_table")
deltaTable.clone(target="target_table", isShallow=true, replace=false)
```

Clone the source at a specific version:

```scala
deltaTable.cloneAtVersion(version=1, target="target_table", isShallow=true, replace=false)
```

Clone the source at a specific timestamp:

```scala
deltaTable.cloneAtTimestamp(timestamp="2019-01-01", target="target_table", isShallow=true, replace=false)
```

For syntax details, see [CREATE TABLE CLONE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-clone).

### Check metadata copied during `CLONE`

This example shows the metadata that is and isn't copied during `CLONE` operations, specifically `TBLPROPERTIES`, Unity Catalog tags, and Delta Lake history.

Create a source table with a custom property and a non-default log retention duration, then insert data to generate table history:

```sql
CREATE OR REPLACE TABLE test_clone_source (id INT, val STRING)
TBLPROPERTIES ('my.custom.prop' = 'hello', 'delta.logRetentionDuration' = '12 days');

ALTER TABLE test_clone_source SET TAGS ('team' = 'data-eng', 'env' = 'prod');
INSERT INTO test_clone_source VALUES (1, 'a');
INSERT INTO test_clone_source VALUES (2, 'b');
```

Create a deep clone and a shallow clone:

```sql
CREATE OR REPLACE TABLE test_clone_deep DEEP CLONE test_clone_source;

CREATE TABLE test_clone_shallow SHALLOW CLONE test_clone_source;
```

Note

In Unity Catalog, you cannot use `CREATE OR REPLACE` to overwrite an existing shallow clone. Use `DROP TABLE` followed by `CREATE TABLE`, or use a new table name. See [Limitations](<../clone_unity_catalog/04_Limitations.md#limitations>).

Confirm that `TBLPROPERTIES` are copied to both clones:

```sql
SHOW TBLPROPERTIES test_clone_source;
SHOW TBLPROPERTIES test_clone_deep;
SHOW TBLPROPERTIES test_clone_shallow;
```

Confirm that Unity Catalog tags aren't copied to clones:

```sql
SELECT catalog_name, schema_name, table_name, tag_name, tag_value FROM information_schema.table_tags WHERE table_name = 'test_clone_source';
SELECT catalog_name, schema_name, table_name, tag_name, tag_value FROM information_schema.table_tags WHERE table_name = 'test_clone_deep';
SELECT catalog_name, schema_name, table_name, tag_name, tag_value FROM information_schema.table_tags WHERE table_name = 'test_clone_shallow';
```

Confirm that Delta Lake history isn't copied to clones:

```sql
DESCRIBE HISTORY test_clone_source;
DESCRIBE HISTORY test_clone_deep;
DESCRIBE HISTORY test_clone_shallow;
```

Clean up:

```sql
DROP TABLE IF EXISTS test_clone_shallow;
DROP TABLE IF EXISTS test_clone_source;
DROP TABLE IF EXISTS test_clone_deep;
```

### Data archiving

You can use deep clone to preserve the state of a table at a certain point in time for archival purposes. You can sync deep clones incrementally to maintain an updated state of a source table for disaster recovery.

Run the following command once a month to sync the archive:

```sql
CREATE OR REPLACE TABLE archive_table CLONE my_prod_table
```

### ML model reproduction

For machine learning use cases, you might want to archive a version of a table that was used to train an ML model. Future models can be tested using this archived dataset. To archive a dataset version with `CLONE`, do the following:

For example, to archive the version of a table used to train a model at version 15:

```sql
CREATE TABLE model_dataset CLONE entire_dataset VERSION AS OF 15
```

### Short-term experiments on a production table

To test a workflow on a production table without corrupting the table, create a shallow clone. Shallow clones allow you to run workloads on the cloned table, which references all the production data, but doesn't affect any production workloads.

Create a shallow clone of the production table:

```sql
CREATE TABLE my_test SHALLOW CLONE my_prod_table;
```

Note

In Unity Catalog, you cannot use `CREATE OR REPLACE` to overwrite an existing shallow clone. Use `DROP TABLE` followed by `CREATE TABLE`, or use a new table name. See [Limitations](<../clone_unity_catalog/04_Limitations.md#limitations>).

Run updates and validations on the clone:

```sql
UPDATE my_test WHERE user_id is null SET invalid=true;
```

When ready, merge changes back. The merge uses update information in the clone to prune to only changed files where possible:

```sql
MERGE INTO my_prod_table
USING my_test
ON my_test.user_id <=> my_prod_table.user_id
WHEN MATCHED AND my_test.user_id is null THEN UPDATE *;
```

Drop the clone when finished:

```sql
DROP TABLE my_test;
```

### Override table properties

Table property overrides are useful for:

- Annotating tables with owner or user information when sharing data with different business units.
- Archiving Delta Lake tables when you require time travel on the archive. You can specify data and log retention periods independently for the archive table. For example:

#### SQL

For a Delta Lake table:

```sql
CREATE OR REPLACE TABLE archive_table CLONE prod.my_table
TBLPROPERTIES (
delta.logRetentionDuration = '3650 days',
delta.deletedFileRetentionDuration = '3650 days'
)
```

For an Iceberg table:

```sql
CREATE OR REPLACE TABLE archive_table CLONE prod.my_table
TBLPROPERTIES (
iceberg.logRetentionDuration = '3650 days',
iceberg.deletedFileRetentionDuration = '3650 days'
)
```

#### Python

The Python DeltaTable API is Delta Lake-specific.

```python
dt = DeltaTable.forName(spark, "prod.my_table")
tblProps = {
"delta.logRetentionDuration": "3650 days",
"delta.deletedFileRetentionDuration": "3650 days"
}
dt.clone(target="archive_table", isShallow=False, replace=True, tblProps)
```

#### Scala

The Scala DeltaTable API is Delta Lake-specific.

```scala
val dt = DeltaTable.forName(spark, "prod.my_table")
val tblProps = Map(
"delta.logRetentionDuration" -> "3650 days",
"delta.deletedFileRetentionDuration" -> "3650 days"
)
dt.clone(target="archive_table", isShallow = false, replace = true, properties = tblProps)
```
