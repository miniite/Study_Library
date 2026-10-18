---
id: "TOOLS/Databricks/MS_Learn/21_Tables/feature_compatibility/02_Protocol_versions_and_table_featur"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/features/feature-compatibility"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Delta Lake feature compatibility and protocols - Protocol versions and table features

[← Table protocol and compatibility](<01_Table_protocol_and_compatibility.md>) · [Protocol changes →](<03_Protocol_changes.md>) · section 2/5 of [Delta Lake feature compatibility and protocols](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Reference for Delta Lake table feature compatibility and protocol versions on Azure Databricks, including reader and writer requirements for each feature and how to manage protocol upgrades.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/features/feature-compatibility](https://learn.microsoft.com/en-us/azure/databricks/tables/features/feature-compatibility); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

All Delta Lake tables include an integer-based protocol version represented by `minReaderVersion` and `minWriterVersion`. Each version bundles multiple features together, and features are cumulative across versions. To comply with the Delta Lake protocol, clients must implement support for all features in a given version, including all previously released features.

In Databricks Runtime 12.2 LTS and above, *table features* replace the integer-based protocol with granular flags that indicate which features a table uses. This allows finer-grained compatibility checks between clients and tables.

*Table writer features* affect the way data is written. They require `minWriterVersion=7` but don't block reader clients.

*Table reader features* affect the way data is read. All reader features are also writer features, and require `minReaderVersion=3` and `minWriterVersion=7`. A client can't write to a table that it can't read.

When table features are enabled, they appear in the protocol as `readerFeatures` or `writerFeatures`. Delta Lake resolves the table protocol to the lowest version that supports all enabled features. See [Lowest possible protocol](#lowest-protocol).

Note

Azure Databricks includes non-breaking partial support for table features in all supported Databricks Runtime versions. OSS Delta Lake clients choose how to implement support for given features.
