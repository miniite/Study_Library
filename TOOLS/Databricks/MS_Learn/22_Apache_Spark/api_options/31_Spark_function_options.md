---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/api_options/31_Spark_function_options"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/spark/api-options"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark API options reference - Spark function options

[← DataStreamWriter options](<30_DataStreamWriter_options.md>) · [overview ↑](<_index.md>) · section 31/31 of [Spark API options reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 31/31)** - Reference documentation for Spark DataFrameReader, DataFrameWriter, DataStreamReader, and DataStreamWriter options on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/spark/api-options](https://learn.microsoft.com/en-us/azure/databricks/spark/api-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Some Spark SQL built-in functions accept an `options` map that controls parsing or serialization behavior. Pass options as a Python `dict` or a Scala `Map[String, String]`.

#### Example

The following example parses a JSON column while dropping malformed records:

##### Python

```python
from pyspark.sql.functions import from_json
from pyspark.sql.types import StructType, StructField, StringType

schema = StructType([StructField("name", StringType())])
df = df.withColumn("parsed", from_json("json_col", schema, {"mode": "DROPMALFORMED"}))
```

##### Scala

```scala
import org.apache.spark.sql.functions.from_json
import org.apache.spark.sql.types._

val schema = StructType(Seq(StructField("name", StringType)))
val df = df.withColumn("parsed", from_json(col("json_col"), schema, Map("mode" -> "DROPMALFORMED")))
```

### Avro

Avro functions accept the same options as the corresponding DataFrame options:

- `from_avro` and `schema_of_avro` use [DataFrameReader Avro options](#batch-reader-avro).
- `to_avro` uses [DataFrameWriter Avro options](#batch-writer-avro).

#### Example

The following example decodes an Avro column with schema evolution enabled:

##### Python

```python
from pyspark.sql.avro.functions import from_avro

df = df.withColumn("decoded", from_avro("avro_col", json_schema, {"avroSchemaEvolutionMode": "restart"}))
```

##### Scala

```scala
import org.apache.spark.sql.avro.functions.from_avro

val df = df.withColumn("decoded", from_avro(col("avro_col"), jsonSchema, Map("avroSchemaEvolutionMode" -> "restart")))
```

In addition, the Schema Registry variants of `from_avro` and `to_avro` accept the following options:

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `schemaId` | None | A schema ID integer | Schema ID from the Confluent Schema Registry to use when decoding Avro data that was encoded with a schema incompatible with `jsonFormatSchema`. Applies to `from_avro` only. |
| `confluent.schema.registry.*` | None | Any Confluent SR client property value | Confluent Schema Registry client configuration properties. Pass any Confluent SR client property using this prefix, for example `confluent.schema.registry.basic.auth.user.info` for basic authentication credentials. Required for the Schema Registry variants of `from_avro` and `to_avro`. |

### CSV

CSV functions accept the same options as the corresponding DataFrame options:

- `from_csv` and `schema_of_csv` use [DataFrameReader CSV options](#batch-reader-csv).
- `to_csv` uses [DataFrameWriter CSV options](#batch-writer-csv).

#### Example

The following example reads CSV with a custom separator and `NULL` value:

##### Python

```python
from pyspark.sql.functions import from_csv
from pyspark.sql.types import StructType, StructField, IntegerType, StringType

schema = StructType([StructField("id", IntegerType()), StructField("name", StringType())])
df = df.withColumn("parsed", from_csv("csv_col", schema, {"sep": "|", "nullValue": "N/A"}))
```

##### Scala

```scala
import org.apache.spark.sql.functions.from_csv
import org.apache.spark.sql.types._

val schema = StructType(Seq(StructField("id", IntegerType), StructField("name", StringType)))
val df = df.withColumn("parsed", from_csv(col("csv_col"), schema, Map("sep" -> "|", "nullValue" -> "N/A")))
```

### JSON

JSON functions accept the same options as the corresponding DataFrame options:

- `from_json` and `schema_of_json` use [DataFrameReader JSON options](#batch-reader-json).
- `to_json` uses [DataFrameWriter JSON options](#batch-writer-json).

#### Example

The following example writes JSON with `NULL` fields ignored and pretty formatting enabled:

##### Python

```python
from pyspark.sql.functions import to_json

df = df.withColumn("json_str", to_json("struct_col", {"pretty": "true", "ignoreNullFields": "true"}))
```

##### Scala

```scala
import org.apache.spark.sql.functions.to_json

val df = df.withColumn("json_str", to_json(col("struct_col"), Map("pretty" -> "true", "ignoreNullFields" -> "true")))
```

### Protobuf

`from_protobuf` and `to_protobuf` do not use a file-based DataSource. Protobuf data is always read and written as binary columns using these functions. Options are passed as a `Map[String, String]` and are case-sensitive.

#### Example

The following example decodes a Protobuf column using PERMISSIVE mode:

##### Python

```python
from pyspark.sql.protobuf.functions import from_protobuf

df = df.withColumn("decoded", from_protobuf("proto_col", "MyMessage", "/path/to/descriptor.desc",
    {"mode": "PERMISSIVE", "enums.as.ints": "true"}))
```

##### Scala

```scala
import org.apache.spark.sql.protobuf.functions.from_protobuf

val df = df.withColumn("decoded", from_protobuf(col("proto_col"), "MyMessage", "/path/to/descriptor.desc",
    Map("mode" -> "PERMISSIVE", "enums.as.ints" -> "true")))
```

Protobuf functions use the following options:

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `mode` | `FAILFAST` | `FAILFAST`, `PERMISSIVE` | How to handle corrupt records. `FAILFAST` throws an exception. `PERMISSIVE` sets malformed fields to null. Applies to `from_protobuf`. |
| `recursive.fields.max.depth` | `-1` (disabled) | `0` to `10` | Maximum recursion depth for recursive Protobuf fields. Set to `0` to turn off recursive field support. Applies to `from_protobuf`. |
| `convert.any.fields.to.json` | `false` | `true`, `false` | Whether to convert Protobuf `Any` fields to a JSON string instead of a `STRUCT`. Applies to `from_protobuf`. |
| `emit.default.values` | `false` | `true`, `false` | Whether to emit fields with zero or default values (proto3 semantics). When `false`, fields with default values are omitted from the output. Applies to `from_protobuf`. |
| `enums.as.ints` | `false` | `true`, `false` | Whether to render enum fields as integer values instead of strings. Applies to `from_protobuf`. |
| `upcast.unsigned.ints` | `false` | `true`, `false` | Whether to upcast `uint32` to `Long` and `uint64` to `Decimal(20,0)` to prevent integer overflow. Applies to `from_protobuf`. |
| `unwrap.primitive.wrapper.types` | `false` | `true`, `false` | Whether to unwrap `google.protobuf` wrapper types (for example, `Int32Value` and `StringValue`) to their corresponding primitive Spark types. Applies to `from_protobuf`. |
| `retain.empty.message.types` | `false` | `true`, `false` | Whether to retain empty Protobuf message types in the output schema by inserting a dummy column. Applies to `from_protobuf`. |
| `schema.registry.subject` | None | Any string | Schema Registry subject name. Required when using the Schema Registry variants of `from_protobuf` and `to_protobuf`. |
| `schema.registry.address` | None | A `host:port` string | Schema Registry address (host and port). Required when using the Schema Registry variants of `from_protobuf` and `to_protobuf`. |
| `schema.registry.protobuf.name` | None | Any string | Specifies which Protobuf message to use when the schema registry subject contains multiple messages. Optional. |
| `schema.registry.schema.evolution.mode` | `"restart"` | `"restart"`, `"none"` | How schema changes are handled when a newer schema-id is detected in an incoming record. `"restart"` terminates the query with an `UnknownFieldException`; configure jobs to restart on failure to pick up changes. `"none"` ignores schema-id changes and parses newer records with the original schema. |
| `confluent.schema.registry.<option>` | — | Any valid Confluent Schema Registry client option value | Pass any [Confluent Schema Registry client](https://docs.confluent.io/platform/current/schema-registry/develop/using.html) option using the prefix `"confluent.schema.registry"`. For example, set `"confluent.schema.registry.basic.auth.credentials.source"` to `"USER_INFO"` and `"confluent.schema.registry.basic.auth.user.info"` to `"<KEY>:<SECRET>"` to configure basic auth. |

### XML

XML functions accept the same options as the corresponding DataFrame options:

- `from_xml` and `schema_of_xml` use [DataFrameReader XML options](#batch-reader-xml).
- `to_xml` uses [DataFrameWriter XML options](#batch-writer-xml).

#### Example

The following example writes XML with custom root and row tags:

##### Python

```python
from pyspark.sql.functions import to_xml

df = df.withColumn("xml_str", to_xml("struct_col", {"rootTag": "records", "rowTag": "record"}))
```

##### Scala

```scala
import org.apache.spark.sql.functions.to_xml

val df = df.withColumn("xml_str", to_xml(col("struct_col"), Map("rootTag" -> "records", "rowTag" -> "record")))
```
