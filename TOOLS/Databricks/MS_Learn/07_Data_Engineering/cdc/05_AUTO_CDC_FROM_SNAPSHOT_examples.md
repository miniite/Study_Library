---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/cdc/05_AUTO_CDC_FROM_SNAPSHOT_examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# The AUTO CDC APIs: Simplify change data capture with pipelines - AUTO CDC FROM SNAPSHOT examples

[← AUTO CDC examples](<04_AUTO_CDC_examples.md>) · [Limitations →](<06_Limitations.md>) · section 5/7 of [The AUTO CDC APIs: Simplify change data capture with pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Implement change data capture in Lakeflow pipelines with AUTO CDC and AUTO CDC FROM SNAPSHOT to build SCD Type 1 and 2 tables from change feeds or snapshots.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc](https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following sections provide examples of using `AUTO CDC FROM SNAPSHOT` to process snapshots into SCD Type 1 or Type 2 target tables. For background on when to use this API, see [Change data capture and snapshots](<../what_is_cdc/_index.md>).

The examples in this section include Python and SQL implementations. For complete SQL syntax, see [CREATE FLOW (pipelines)](<../ldp_sql_ref_create_flow/_index.md>).

### Example: Process periodic snapshots

Use this approach when snapshots arrive regularly and in order. The Python interface uses the pipeline update order for versioning. For SQL, the example uses a separate version table to identify when a new snapshot is available.

You can read snapshots from multiple source types, including Delta tables, cloud storage files, and JDBC connections.

### Step 1: Create sample data

Create a table containing snapshot data. Run the following code from a notebook or Databricks SQL in the `explorations` folder of your pipeline:

```sql
CREATE SCHEMA IF NOT EXISTS main.cdc_tutorial;

CREATE TABLE main.cdc_tutorial.snapshot (
  userId INT,
  city STRING
);

CREATE TABLE main.cdc_tutorial.snapshot_version (
  version BIGINT
);

INSERT INTO main.cdc_tutorial.snapshot VALUES
  (1, 'Oaxaca'),
  (2, 'Monterrey'),
  (3, 'Tijuana');

INSERT INTO main.cdc_tutorial.snapshot_version VALUES (0);
```

### Step 2: Run AUTO CDC FROM SNAPSHOT

You need a pipeline to run the code in this step. See [Develop and debug ETL pipelines with the Lakeflow Pipelines Editor](<../multi_file_editor/_index.md>).

For Python, choose a source type for the snapshot view (the sample creation code generates a Delta table):

Option A: Read from a Delta table

```python
from pyspark import pipelines as dp

@dp.view(name="source")
def source():
  return spark.read.table("main.cdc_tutorial.snapshot")
```

Option B: Read from cloud storage

```python
from pyspark import pipelines as dp

@dp.view(name="source")
def source():
  return spark.read.format("csv").option("header", True).load("<snapshot-path>")
```

Option C: Read from JDBC (classic compute only)

```python
from pyspark import pipelines as dp

@dp.view(name="source")
def source():
  return (spark.read
    .format("jdbc")
    .option("url", "<jdbc-url>")
    .option("dbtable", "<table-name>")
    .option("user", "<username>")
    .option("password", "<password>")
    .load()
  )
```

Then add the target table and flow. The SQL implementation uses the `snapshot_version` table to identify when a new snapshot is available:

#### Python

```python
dp.create_streaming_table("target")

dp.create_auto_cdc_from_snapshot_flow(
  target = "target",
  source = "source",
  keys = ["userId"],
  stored_as_scd_type = 2
)
```

#### SQL

```sql
CREATE OR REFRESH STREAMING TABLE target;

CREATE FLOW target_snapshot_flow AS
AUTO CDC INTO target
FROM SNAPSHOT (
  SELECT userId, city
  FROM main.cdc_tutorial.snapshot
)
WITH VERSION (
  SELECT version
  FROM main.cdc_tutorial.snapshot_version
  WHERE (
    NOT EXISTS (SELECT 1 FROM last_snapshot_version())
    OR version > (SELECT version FROM last_snapshot_version())
  )
)
KEYS (userId)
STORED AS SCD TYPE 2;
```

After the first pipeline run, all records are inserted as active rows:

| userId | city | \_\_START\_AT | \_\_END\_AT |
| --- | --- | --- | --- |
| 1 | Oaxaca | 0 | null |
| 2 | Monterrey | 0 | null |
| 3 | Tijuana | 0 | null |

Note

To use SCD Type 1 instead and keep only the current state, set `stored_as_scd_type=1` in Python or `STORED AS SCD TYPE 1` in SQL. In this case, the target table does not include `__START_AT` and `__END_AT` columns.

### Step 3: Simulate a new snapshot and rerun

Update the source table to simulate a new snapshot arriving (run this code from a notebook or SQL file in the `explorations` folder of your pipeline):

```sql
TRUNCATE TABLE main.cdc_tutorial.snapshot;

INSERT INTO main.cdc_tutorial.snapshot VALUES
  (2, 'Carmel'),
  (3, 'Los Angeles'),
  (4, 'Death Valley'),
  (6, 'Kings Canyon');

UPDATE main.cdc_tutorial.snapshot_version SET version = 1;
```

Run the pipeline again. `AUTO CDC FROM SNAPSHOT` compares the new snapshot to the previous one and detects that user 1 was deleted, users 2 and 3 were updated, and users 4 and 6 were inserted. This generates a change feed, and uses `AUTO CDC` to create the output table.

After the second run with SCD Type 2, the target table contains the following records:

| userId | city | \_\_START\_AT | \_\_END\_AT |
| --- | --- | --- | --- |
| 1 | Oaxaca | 0 | 1 |
| 2 | Monterrey | 0 | 1 |
| 2 | Carmel | 1 | null |
| 3 | Tijuana | 0 | 1 |
| 3 | Los Angeles | 1 | null |
| 4 | Death Valley | 1 | null |
| 6 | Kings Canyon | 1 | null |

User 1 was ended (deleted). Users 2 and 3 each have two versions showing their city changes. Users 4 and 6 were newly inserted.

After the second run with SCD Type 1, the target table shows only the current state:

| userId | city |
| --- | --- |
| 2 | Carmel |
| 3 | Los Angeles |
| 4 | Death Valley |
| 6 | Kings Canyon |

### Example: Process snapshots using version functions

Use this approach when you need explicit control over snapshot ordering. For example, use this approach when multiple snapshots arrive at the same time, or snapshots arrive out of order. You define how to select the next snapshot and its version number. The API processes snapshots in ascending version order:

- If multiple snapshots are in storage, the example selector processes available snapshots in version order.
- If a snapshot arrives out of order (for example, `snapshot_3` arrives after `snapshot_4`), the example selector excludes it because its version is not greater than the last committed version.
- If there are no new snapshots, the version function or query returns no result and no processing occurs.

### Step 1: Prepare snapshot files

Create CSV files containing snapshot data and add them to a volume or cloud storage location. Name the files chronologically (for example, `snapshot_1.csv`, `snapshot_2.csv`).

Each file should contain columns for `userId` and `city`. For example:

**`snapshot_1.csv`**:

| userId | city |
| --- | --- |
| 1 | Oaxaca |
| 2 | Monterrey |
| 3 | Tijuana |

**`snapshot_2.csv`**:

| userId | city |
| --- | --- |
| 2 | Carmel |
| 3 | Los Angeles |
| 4 | Death Valley |

### Step 2: Run AUTO CDC FROM SNAPSHOT with a version function

In a pipeline, create a new Python or SQL file in the `transformations` folder, and add the following code. Then run the pipeline. See [Develop and debug ETL pipelines with the Lakeflow Pipelines Editor](<../multi_file_editor/_index.md>).

#### Python

```python
from pyspark import pipelines as dp
from typing import Optional, Tuple
from pyspark.sql import DataFrame

def next_snapshot_and_version(latest_snapshot_version: Optional[int]) -> Optional[Tuple[DataFrame, int]]:
  snapshot_dir = "/Volumes/main/cdc_tutorial/snapshots/" # or the location you created the sample data

  files = dbutils.fs.ls(snapshot_dir)
  snapshot_files = [f.name for f in files if f.name.startswith("snapshot_") and f.name.endswith(".csv")]

  snapshot_versions = []
  for filename in snapshot_files:
    try:
      version = int(filename.replace("snapshot_", "").replace(".csv", ""))
      snapshot_versions.append(version)
    except ValueError:
      continue

  snapshot_versions.sort()

  if latest_snapshot_version is None:
    if snapshot_versions:
      next_version = snapshot_versions[0]
    else:
      return None
  else:
    next_versions = [v for v in snapshot_versions if v > latest_snapshot_version]
    if next_versions:
      next_version = next_versions[0]
    else:
      return None

  snapshot_path = f"{snapshot_dir}snapshot_{next_version}.csv"
  df = spark.read.format("csv").option("header", True).load(snapshot_path)
  return (df, next_version)

dp.create_streaming_table("main.cdc_tutorial.target_versioned")

dp.create_auto_cdc_from_snapshot_flow(
  target = "main.cdc_tutorial.target_versioned",
  source = next_snapshot_and_version,
  keys = ["userId"],
  stored_as_scd_type = 2
)
```

#### SQL

```sql
CREATE OR REFRESH STREAMING TABLE main.cdc_tutorial.target_versioned;

CREATE FLOW target_versioned_snapshot_flow AS
AUTO CDC INTO main.cdc_tutorial.target_versioned
FROM SNAPSHOT (
  SELECT CAST(userId AS INT) AS userId, city
  FROM read_files(
    '/Volumes/main/cdc_tutorial/snapshots/',
    format => 'csv',
    header => true
  )
  WHERE _metadata.file_name = CONCAT(
    'snapshot_',
    CAST((SELECT version FROM current_snapshot_version()) AS STRING),
    '.csv'
  )
)
WITH VERSION (
  WITH snapshot_files AS (
    SELECT
      CAST(REGEXP_EXTRACT(path, 'snapshot_([0-9]+)[.]csv$', 1) AS BIGINT) AS version
    FROM list_files('/Volumes/main/cdc_tutorial/snapshots/')
    WHERE path RLIKE 'snapshot_[0-9]+[.]csv$'
  )
  SELECT version
  FROM snapshot_files
  WHERE (
    NOT EXISTS (SELECT 1 FROM last_snapshot_version())
    OR version > (SELECT version FROM last_snapshot_version())
  )
  ORDER BY version
  LIMIT 1
)
KEYS (userId)
STORED AS SCD TYPE 2;
```

Note

To use SCD Type 1 instead, set `stored_as_scd_type=1` in Python or `STORED AS SCD TYPE 1` in SQL.

After processing `snapshot_1.csv`, the target table contains the following records:

| userId | city | \_\_START\_AT | \_\_END\_AT |
| --- | --- | --- | --- |
| 1 | Oaxaca | 1 | null |
| 2 | Monterrey | 1 | null |
| 3 | Tijuana | 1 | null |

After processing `snapshot_2.csv`, the target table contains the following records:

| userId | city | \_\_START\_AT | \_\_END\_AT |
| --- | --- | --- | --- |
| 1 | Oaxaca | 1 | 2 |
| 2 | Monterrey | 1 | 2 |
| 2 | Carmel | 2 | null |
| 3 | Tijuana | 1 | 2 |
| 3 | Los Angeles | 2 | null |
| 4 | Death Valley | 2 | null |

Note

Remember that, for SCD Type 1, the table looks exactly like the most recent snapshot. The difference is that downstream queries can use the change feed to only process changed records.

### Step 3: Add new snapshots

Add a new CSV file to the storage location with modified data (for example, changed city values, new rows, or removed rows). Then run the pipeline again to process the new snapshot.
