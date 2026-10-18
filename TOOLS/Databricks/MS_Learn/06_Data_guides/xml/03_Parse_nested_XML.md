---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/xml/03_Parse_nested_XML"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query/formats/xml"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read and write XML files - Parse nested XML

[← Validate XML records with XSD](<02_Validate_XML_records_with_XSD.md>) · [Convert between XML and DataFrame structures →](<04_Convert_between_XML_and_DataFrame.md>) · section 3/7 of [Read and write XML files](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn how to read and write XML files using Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query/formats/xml](https://learn.microsoft.com/en-us/azure/databricks/query/formats/xml); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

XML data in a string-valued column in an existing DataFrame can be parsed with `schema_of_xml` and `from_xml` that returns the schema and the parsed results as new `struct` columns. XML data passed as an argument to `schema_of_xml` and `from_xml` must be a single well-formed XML record.

### schema\_of\_xml

Use `schema_of_xml` to infer the Spark schema from an XML string. Pass the result to `from_xml` to parse XML columns.

**Syntax**: `schema_of_xml(xmlStr [, options])`

| Argument | Required | Description |
| --- | --- | --- |
| `xmlStr` | Yes | A STRING expression specifying a single well-formed XML record. |
| `options` | No | A `MAP<STRING,STRING>` literal specifying directives. |

Returns a STRING holding a definition of a struct with n fields of strings where the column names are derived from the XML element and attribute names. The field values hold the derived formatted SQL types.

### from\_xml

Use `from_xml` to parse a STRING column containing XML records into a struct. Provide a schema directly or use the output of `schema_of_xml`.

**Syntax**: `from_xml(xmlStr, schema [, options])`

| Argument | Required | Description |
| --- | --- | --- |
| `xmlStr` | Yes | A STRING expression specifying a single well-formed XML record. |
| `schema` | Yes | A STRING expression or invocation of the `schema_of_xml` function. |
| `options` | No | A `MAP<STRING,STRING>` literal specifying directives. |

Returns a struct with field names and types matching the schema definition. Schema must be defined as comma-separated column name and data type pairs as used in, for example, `CREATE TABLE`. Most options shown in the [Options](#options) section are applicable with the
following exceptions:

- `rowTag`: Because there is only one XML record, the `rowTag` option is not applicable.
- `mode` (default: `PERMISSIVE`): Allows a mode for dealing with corrupt records during parsing.
  - `PERMISSIVE`: When it meets a corrupted record, puts the malformed string into a field configured by `columnNameOfCorruptRecord`, and sets malformed fields to `null`. To keep corrupt records, you can set a string type field named `columnNameOfCorruptRecord` in a user-defined schema. If a schema does not have the field, it drops corrupt records during parsing. When inferring a schema, it implicitly adds a `columnNameOfCorruptRecord` field in an output schema.
  - `FAILFAST`: Throws an exception when it meets corrupted records.

### Examples

To parse an XML string column, use `schema_of_xml` to infer the schema, then pass it to `from_xml`:

#### Python

```python
from pyspark.sql.functions import from_xml, schema_of_xml, lit, col

xml_data = """
  <review id="r001">
    <author>Alice</author>
    <rating>5</rating>
    <comment>Amazing stay, highly recommend!</comment>
  </review>
"""

df = spark.createDataFrame([(1, xml_data)], ["review_id", "payload"])
schema = schema_of_xml(df.select("payload").limit(1).collect()[0][0])
parsed = df.withColumn("parsed", from_xml(col("payload"), schema))
parsed.printSchema()
parsed.show()
```

#### Scala

```scala
import org.apache.spark.sql.functions.{from_xml, schema_of_xml, lit}

val xmlData = """
  <review id="r001">
    <author>Alice</author>
    <rating>5</rating>
    <comment>Amazing stay, highly recommend!</comment>
  </review>""".stripMargin

val df = Seq((1, xmlData)).toDF("review_id", "payload")
val schema = schema_of_xml(xmlData)
val parsed = df.withColumn("parsed", from_xml($"payload", schema))
parsed.printSchema()
parsed.show()
```

To parse inline XML in SQL:

```sql
SELECT from_xml('
  <review id="r001">
    <author>Alice</author>
    <rating>5</rating>
    <comment>Amazing stay, highly recommend!</comment>
  </review>',
  schema_of_xml('
  <review id="r001">
    <author>Alice</author>
    <rating>5</rating>
    <comment>Amazing stay, highly recommend!</comment>
  </review>')
);
```
