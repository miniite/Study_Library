---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/xml"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query/formats/xml"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read and write XML files

**Learn page, split into 7 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query/formats/xml)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to read and write XML files using Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query/formats/xml](https://learn.microsoft.com/en-us/azure/databricks/query/formats/xml); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

[Extensible Markup Language](https://www.w3.org/XML/) (XML) is a markup language for formatting, storing, and sharing data in textual format. It defines a set of rules for serializing data ranging from documents to arbitrary data structures.

Azure Databricks supports XML for both reading and writing with Apache Spark, including automatic schema inference and evolution, row tag configuration, XSD validation, and SQL expressions like `from_xml`. Native XML support works with Auto Loader, `read_files`, and `COPY INTO` without requiring external jars.

## Sections (read in order)

1. [Prerequisites + Parse XML records](<01_Prerequisites_Parse_XML_records.md>)
2. [Validate XML records with XSD](<02_Validate_XML_records_with_XSD.md>)
3. [Parse nested XML](<03_Parse_nested_XML.md>)
4. [Convert between XML and DataFrame structures](<04_Convert_between_XML_and_DataFrame.md>)
5. [Enable the rescued data column](<05_Enable_the_rescued_data_column.md>)
6. [Infer and evolve schema with Auto Loader](<06_Infer_and_evolve_schema_with_Auto.md>)
7. [Usage](<07_Usage.md>)
