---
id: "TOOLS/Databricks/MS_Learn/23_Developers/scala_344b6f/04_Files_with_UDF"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/scala"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Session-scoped Scala and Java UDFs - Files with UDF

[← Access a Unity Catalog secret from a session-scoped Scala UDF](<03_Access_a_Unity_Catalog_secret_from.md>) · [Register a Java UDF from a JAR →](<05_Register_a_Java_UDF_from_a_JAR.md>) · section 4/6 of [Session-scoped Scala and Java UDFs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Create session-scoped Scala and Java UDFs in Azure Databricks, including inline Scala UDFs, Java UDFs from JARs, and null-handling best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/scala](https://learn.microsoft.com/en-us/azure/databricks/udf/scala); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

The Scala type for a file is `FileRef`. Use it as a parameter or return type in a UDF, either as a top-level type or nested. For the type and its nesting rules, see [`FILE` type](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/file-type).

To read a file's contents in a UDF, call one of the following on a `FileRef`:

- `asLocalFile()`: Returns a `java.io.File` that you can pass to any library that accepts a path.
- `open()`: Returns a `java.io.InputStream` for reading the file's bytes. The caller closes it.

To produce a new `FileRef` in a UDF, call one of the following static methods:

- `FileRef.create(uri)`: Creates a reference to the file at `uri`.
- `FileRef.fromBytes(bytes, destinationPath, contentType)`: Uploads `bytes` to the `destinationPath` Volume path as an external file and returns a reference.
- `FileRef.fromLocalFile(localFile, destinationPath, contentType)`: Uploads a local file to the `destinationPath` Volume path as an external file and returns a reference.

Returning a `FileRef` from a UDF that writes to a `FILE MANAGED` column isn't supported.

For examples in Python, Scala, and SQL, including image processing, file-type detection, and video frame extraction, see [Process files with UDFs](<../../06_Data_guides/file_udfs/_index.md>).
