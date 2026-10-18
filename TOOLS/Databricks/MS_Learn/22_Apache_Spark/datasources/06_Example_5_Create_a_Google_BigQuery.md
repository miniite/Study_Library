---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/datasources/06_Example_5_Create_a_Google_BigQuery"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/pyspark/datasources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# PySpark custom data sources - Example 5: Create a Google BigQuery streaming connector

[← Example 4: Create PySpark DataSource for streaming read and write](<05_Example_4_Create_PySpark_DataSourc.md>) · [Example 6: Authenticate with an external API →](<07_Example_6_Authenticate_with_an_ext.md>) · section 6/7 of [PySpark custom data sources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Learn about PySpark custom data sources on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/pyspark/datasources](https://learn.microsoft.com/en-us/azure/databricks/pyspark/datasources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example demonstrates how to build a custom streaming connector for Google BigQuery (BQ) using a PySpark DataSource. Databricks provides a [Spark connector](https://learn.microsoft.com/en-us/azure/databricks/archive/connectors/bigquery) for BigQuery batch ingestion, and [Lakehouse Federation](<../../06_Data_guides/bigquery/_index.md>) can also remotely connect to any BigQuery data set and pull data through foreign catalog creation, but neither fully supports incremental or continuous streaming workflows. This connector enables phase-wise incremental data migration, and near-real-time migration from BigQuery tables fed by streaming sources with persistent checkpointing.

This custom connector has the following features:

- Compatible with Structured Streaming and Lakeflow pipelines.
- Supports incremental record tracking and continuous streaming ingestion, and follows Structured Streaming semantics.
- Uses the BigQuery Storage API with an RPC-based protocol for faster, cheaper data transmission.
- Writes migrated tables directly to Unity Catalog.
- Manages checkpoints automatically using a date or timestamp-based incremental field.
- Supports batch ingestion with `Trigger.AvailableNow()`.
- Requires no intermediate cloud storage.
- Serializes BigQuery data transmission using Arrow or Avro format.
- Handles auto-parallelism and distributes work across Spark workers based on data volume.
- Suitable for Raw and Bronze layer migration from BigQuery, with support for Silver and Gold layer migrations using SCD Type 1 or Type 2 patterns.

### Prerequisites

Before implementing the custom connector, install the required packages:

```
%pip install faker google.cloud google.cloud.bigquery google.cloud.bigquery_storage
```

### Step 1: Implement the stream reader

First, implement the streaming data reader. The `DataSourceStreamReader` subclass must implement the following methods:

- `initialOffset(self) -> dict`
- `latestOffset(self) -> dict`
- `partitions(self, start: dict, end: dict) -> Sequence[InputPartition]`
- `read(self, partition: InputPartition) -> Union[Iterator[Tuple], Iterator[Row]]`
- `commit(self, end: dict) -> None`
- `stop(self) -> None`

For details about each method, see [Methods](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/datasourcestreamreader#methods).

```python
import os
from pyspark.sql.datasource import DataSourceStreamReader, InputPartition
from pyspark.sql.datasource import DataSourceStreamWriter
from pyspark.sql import Row
from pyspark.sql import SparkSession
from pyspark.sql.datasource import DataSource
from pathlib import Path
from pyarrow.lib import TimestampScalar
from datetime import datetime
from typing import Iterator, Tuple, Any, Dict, List, Sequence
from google.cloud.bigquery_storage import BigQueryReadClient, ReadSession
from google.cloud import bigquery_storage
import pandas
import datetime
import uuid
import time, logging

start_time = time.time()

class RangePartition(InputPartition):
    def __init__(self, session: ReadSession, stream_idx: int):
        self.session = session
        self.stream_idx = stream_idx

class BQStreamReader(DataSourceStreamReader):

    def __init__(self, schema, options):
        self.project_id = options.get("project_id")
        self.dataset = options.get("dataset")
        self.table = options.get("table")
        self.json_auth_file = "/home/"+options.get("service_auth_json_file_name")
        self.max_parallel_conn = options.get("max_parallel_conn", 1000)
        self.incremental_checkpoint_field = options.get("incremental_checkpoint_field", "")

        self.last_offset = None

    def initialOffset(self) -> dict:
        """
        Returns the initial start offset of the reader.
        """
        from datetime import datetime
        logging.info("Inside initialOffset!!!!!")
        # self.increment_latest_vals.append(datetime.strptime('1900-01-01 23:57:12', "%Y-%m-%d %H:%M:%S"))
        self.last_offset = '1900-01-01 23:57:12'

        return {"offset": str(self.last_offset)}

    def latestOffset(self):
        """
        Returns the current latest offset that the next microbatch will read to.
        """
        from datetime import datetime
        from google.cloud import bigquery

        if (self.last_offset is None):
            self.last_offset = '1900-01-01 23:57:12'

        client = bigquery.Client.from_service_account_json(self.json_auth_file)
        # max_offset=start["offset"]
        logging.info(f"************************last_offset: {self.last_offset}***********************")
        f_sql_str = ''
        for x_str in self.incremental_checkpoint_field.strip().split(","):
            f_sql_str += f"{x_str}>'{self.last_offset}' or "
        f_sql_str = f_sql_str[:-3]
        job_query = client.query(
            f"select max({self.incremental_checkpoint_field}) from {self.project_id}.{self.dataset}.{self.table} where {f_sql_str}")
        for query in job_query.result():
            max_res = query[0]

        if (str(max_res).lower() != 'none'):
            return {"offset": str(max_res)}

        return {"offset": str(self.last_offset)}

    def partitions(self, start: dict, end: dict) -> Sequence[InputPartition]:

        """
        Plans the partitioning of the current microbatch defined by start and end offset. It
        needs to return a sequence of :class:`InputPartition` objects.
        """
        if (self.last_offset is None):
            self.last_offset = end['offset']

        os.environ['GOOGLE_APPLICATION_CREDENTIALS'] = self.json_auth_file

        # project_id = self.auth_project_id

        client = BigQueryReadClient()

        # This example reads baby name data from the public datasets.
        table = "projects/{}/datasets/{}/tables/{}".format(
            self.project_id, self.dataset, self.table
        )
        requested_session = bigquery_storage.ReadSession()
        requested_session.table = table
        if (self.incremental_checkpoint_field != ''):
            start_offset = start["offset"]
            end_offset = end["offset"]
            f_sql_str = ''
            for x_str in self.incremental_checkpoint_field.strip().split(","):
                f_sql_str += f"({x_str}>'{start_offset}' and {x_str}<='{end_offset}') or "
            f_sql_str = f_sql_str[:-3]
            requested_session.read_options.row_restriction = f"{f_sql_str}"

        # This example leverages Apache Avro.
        requested_session.data_format = bigquery_storage.DataFormat.AVRO

        parent = "projects/{}".format(self.project_id)
        session = client.create_read_session(
            request={
                "parent": parent,
                "read_session": requested_session,
                "max_stream_count": int(self.max_parallel_conn),
            },
        )
        self.last_offset = end['offset']
        return [RangePartition(session, i) for i in range(len(session.streams))]

    def read(self, partition) -> Iterator[List]:
        """
        Takes a partition as an input and reads an iterator of tuples from the data source.
        """
        from datetime import datetime
        session = partition.session
        stream_idx = partition.stream_idx
        os.environ['GOOGLE_APPLICATION_CREDENTIALS'] = self.json_auth_file
        client_1 = BigQueryReadClient()
        # requested_session.read_options.selected_fields = ["census_tract", "clearance_date", "clearance_status"]
        reader = client_1.read_rows(session.streams[stream_idx].name)
        reader_iter = []

        for message in reader.rows():
            reader_iter_in = []
            for k, v in message.items():
                reader_iter_in.append(v)
            # yield(reader_iter)
            reader_iter.append(reader_iter_in)
            # yield (message['hash'], message['size'], message['virtual_size'], message['version'])
        # self.increment_latest_vals.append(max_incr_val)
        return iter(reader_iter)

    def commit(self, end):

        """
        This is invoked when the query has finished processing data before end offset. This
        can be used to clean up the resource.
        """
        pass
```

### Step 2: Define the DataSource

Next, define the custom data source. The `DataSource` subclass must implement the following methods:

- `name(cls) -> str`
- `schema(self) -> Union[StructType, str]`

For details about each method, see [Methods](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/datasource#methods).

```python
from pyspark.sql.datasource import DataSource
from pyspark.sql.types import StructType
from google.cloud import bigquery

class BQStreamDataSource(DataSource):
    """
    An example data source for streaming data from a public API containing users' comments.
    """

    @classmethod
    def name(cls):
        return "bigquery-streaming"

    def schema(self):
        type_map = {'integer': 'long', 'float': 'double', 'record': 'string'}
        json_auth_file = "/home/" + self.options.get("service_auth_json_file_name")
        client = bigquery.Client.from_service_account_json(json_auth_file)
        table_ref = self.options.get("project_id") + '.' + self.options.get("dataset") + '.' + self.options.get("table")
        table = client.get_table(table_ref)
        original_schema = table.schema
        result = []
        for schema in original_schema:
            col_attr_name = schema.name
            if (schema.mode != 'REPEATED'):
                col_attr_type = type_map.get(schema.field_type.lower(), schema.field_type.lower())
            else:
                col_attr_type = f"array<{type_map.get(schema.field_type.lower(), schema.field_type.lower())}>"
            result.append(col_attr_name + " " + col_attr_type)

        return ",".join(result)
        # return "census_tract double,clearance_date string,clearance_status string"

    def streamReader(self, schema: StructType):
        return BQStreamReader(schema, self.options)
```

### Step 3: Configure and start the streaming query

Finally, register the connector, then configure and start the streaming query:

```python
spark.dataSource.register(BQStreamDataSource)

# Ingests table data incrementally using the provided timestamp-based field.
# The latest value is checkpointed using offset semantics.
# Without the incremental input field, full table ingestion is performed.
# Service account JSON files must be available to every Spark executor worker
# in the /home folder using --files /home/<file_name>.json or an init script.

query = (
    spark.readStream.format("bigquery-streaming")
    .option("project_id", <bq_project_id>)
    .option("incremental_checkpoint_field", <table_incremental_ts_based_col>)
    .option("dataset", <bq_dataset_name>)
    .option("table", <bq_table_name>)
    .option("service_auth_json_file_name", <service_account_json_file_name>)
    .option("max_parallel_conn", <max_parallel_threads_to_pull_data>)  # defaults to max 1000
    .load()
)

(
    query.writeStream.trigger(processingTime="30 seconds")
    .option("checkpointLocation", "checkpoint_path")
    .foreachBatch(writeToTable)  # your target table write function
    .start()
)
```

### Execution order

The functon execution order of the custom stream is described below.

For loading the Spark stream DataFrame:

```python
name(cls)
schema()
```

For microbatch (n) of a new query start or when restarting an existing query (new or existing checkpoint):

```python
partitions(end_offset, end_offset)  # loads the last saved offset from the checkpoint at query restart
latestOffset()
partitions(start_offset, end_offset)  # plans partitions and distributes to Python workers
read()  # user’s source read definition, runs on each Python worker
commit()
```

For the next (n+1) microbatch of a running query on an existing checkpoint:

```python
latestOffset()
partitions(start_offset, end_offset)
read()
commit()
```

Note

The `latestOffset` function orchestrates checkpointing. Share a checkpoint variable of a primitive type across functions and return it as a dictionary. For example: `return {"offset": str(self.last_offset)}`
