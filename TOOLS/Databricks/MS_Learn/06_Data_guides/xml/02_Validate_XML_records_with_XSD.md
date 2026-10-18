---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/xml/02_Validate_XML_records_with_XSD"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query/formats/xml"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read and write XML files - Validate XML records with XSD

[← Prerequisites + Parse XML records](<01_Prerequisites_Parse_XML_records.md>) · [Parse nested XML →](<03_Parse_nested_XML.md>) · section 2/7 of [Read and write XML files](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn how to read and write XML files using Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query/formats/xml](https://learn.microsoft.com/en-us/azure/databricks/query/formats/xml); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can optionally validate each row-level XML record by an XML Schema Definition (XSD). The XSD file is specified in the `rowValidationXSDPath` option. The XSD does not otherwise affect the schema provided or inferred. A record that fails the validation is marked as "corrupted" and handled based on the corrupt record handling mode option described in the option section.

You can use `XSDToSchema` to extract a Spark DataFrame schema from a XSD file. It supports only simple, complex, and sequence types, and only supports basic XSD functionality.

```scala
import org.apache.spark.sql.execution.datasources.xml.XSDToSchema
import org.apache.hadoop.fs.Path

val xsdPath = "/Volumes/<catalog>/<schema>/<volume>/reviews.xsd"
val xsdString = """<?xml version="1.0" encoding="UTF-8" ?>
  <xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
    <xs:element name="review">
      <xs:complexType>
        <xs:sequence>
          <xs:element name="author" type="xs:string" />
          <xs:element name="rating" type="xs:integer" />
          <xs:element name="comment" type="xs:string" />
        </xs:sequence>
        <xs:attribute name="id" type="xs:string" use="required" />
      </xs:complexType>
    </xs:element>
  </xs:schema>"""

dbutils.fs.put(xsdPath, xsdString, true)

val schema1 = XSDToSchema.read(xsdString)
val schema2 = XSDToSchema.read(new Path(xsdPath))
```

The following table shows the conversion of XSD data types to Spark data types:

| XSD Data Types | Spark Data Types |
| --- | --- |
| `boolean` | `BooleanType` |
| `decimal` | `DecimalType` |
| `unsignedLong` | `DecimalType(38, 0)` |
| `double` | `DoubleType` |
| `float` | `FloatType` |
| `byte` | `ByteType` |
| `short`, `unsignedByte` | `ShortType` |
| `integer`, `negativeInteger`, `nonNegativeInteger`, `nonPositiveInteger`, `positiveInteger`, `unsignedShort` | `IntegerType` |
| `long`, `unsignedInt` | `LongType` |
| `date` | `DateType` |
| `dateTime` | `TimestampType` |
| `Others` | `StringType` |
