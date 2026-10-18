---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/xml/04_Convert_between_XML_and_DataFrame"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query/formats/xml"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read and write XML files - Convert between XML and DataFrame structures

[← Parse nested XML](<03_Parse_nested_XML.md>) · [Enable the rescued data column →](<05_Enable_the_rescued_data_column.md>) · section 4/7 of [Read and write XML files](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn how to read and write XML files using Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query/formats/xml](https://learn.microsoft.com/en-us/azure/databricks/query/formats/xml); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Due to the structure differences between DataFrame and XML, there are some conversion rules from XML data to `DataFrame` and from `DataFrame` to XML data. Note that handling attributes can be disabled with the option `excludeAttribute`.

### Conversion from XML to DataFrame

When reading XML, Azure Databricks maps XML elements and attributes to DataFrame fields according to the following rules.

Attributes are converted as fields with the heading prefix `attributePrefix`.

```xml
<one myOneAttrib="AAAA">
  <two>two</two>
  <three>three</three>
</one>
```

This produces the following schema:

```
root
|-- _myOneAttrib: string (nullable = true)
|-- two: string (nullable = true)
|-- three: string (nullable = true)
```

Character data in an element containing attribute(s) or child element(s) are parsed into the `valueTag` field. If there are multiple occurrences of character data, the `valueTag` field is converted to an `array` type.

```xml
<one>
  <two myTwoAttrib="BBBBB">two</two>
  some value between elements
  <three>three</three>
  some other value between elements
</one>
```

This produces the following schema:

```
root
 |-- _VALUE: array (nullable = true)
 |    |-- element: string (containsNull = true)
 |-- two: struct (nullable = true)
 |    |-- _VALUE: string (nullable = true)
 |    |-- _myTwoAttrib: string (nullable = true)
 |-- three: string (nullable = true)
```

### Conversion from DataFrame to XML

When writing a DataFrame to XML, certain nested structures require special handling due to differences between the DataFrame and XML data models.

If a DataFrame contains an `ArrayType` field whose element type is also `ArrayType`, writing it to XML produces an extra nesting level that is not present when round-tripping XML files. This only affects DataFrames sourced outside of XML — reading and writing XML files preserves the original structure.

For example, a DataFrame with the following schema:

```
|-- a: array (nullable = true)
| |-- element: array (containsNull = true)
| | |-- element: string (containsNull = true)
```

and the following data:

```
+------------------------------------+
| a|
+------------------------------------+
|[WrappedArray(aa), WrappedArray(bb)]|
+------------------------------------+
```

produces the following XML output:

```xml
<a>
  <item>aa</item>
</a>
<a>
  <item>bb</item>
</a>
```

The element name of the unnamed array in the `DataFrame` is specified by the option `arrayElementName` (Default: `item`).
