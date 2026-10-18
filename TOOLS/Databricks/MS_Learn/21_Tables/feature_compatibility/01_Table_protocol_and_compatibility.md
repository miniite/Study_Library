---
id: "TOOLS/Databricks/MS_Learn/21_Tables/feature_compatibility/01_Table_protocol_and_compatibility"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/features/feature-compatibility"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Delta Lake feature compatibility and protocols - Table protocol and compatibility

[← overview](<_index.md>) · [Protocol versions and table features →](<02_Protocol_versions_and_table_featur.md>) · section 1/5 of [Delta Lake feature compatibility and protocols](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Reference for Delta Lake table feature compatibility and protocol versions on Azure Databricks, including reader and writer requirements for each feature and how to manage protocol upgrades.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/features/feature-compatibility](https://learn.microsoft.com/en-us/azure/databricks/tables/features/feature-compatibility); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Every Delta Lake table has a protocol specification which indicates the set of capabilities required to read from and write to the table. Applications use the protocol specification to determine if they can support all the features that the table uses. If an application can't support a feature in the current protocol of a table, then that application can't read or write that table.

Most new capabilities Delta Lake require you to upgrade the table protocol.

The following table lists key terms that describe Delta Lake protocols:

| Term | Description |
| --- | --- |
| Delta Lake client | Any system that reads or writes to a Delta Lake table. |
| Read protocol | Specifies the support required for a Delta Lake client to read a table. |
| Write protocol | Specifies the support required for a Delta Lake client to write to a table. |
| `minReaderVersion` | Integer value of the reader protocol. Valid values are `1`, `2`, or `3`. |
| `minWriterVersion` | Integer value of the writer protocol. Valid values are integers `2` through `7`. |
| Table feature | A fine-grained alternative to protocol versions used when `minReaderVersion` = 3 and `minWriterVersion` = 7. Table features map to optionally enabled Delta Lake features. |
| Writer feature | A table feature that requires write client support but does not block read-only access. |
| Reader feature | A table feature that requires both read and write client support. See [Protocol versions and table features](#table-features). |

Write protocols and writer features only affect compatibility with writer clients, allowing read-only access to the table from legacy workloads.

Not all Delta Lake features are compatible with each other.

Some table features can't be dropped once enabled. See [Drop a Delta Lake table feature and downgrade table protocol](<../drop_feature.md>).
