---
id: "TOOLS/Databricks/MS_Learn/21_Tables/feature_compatibility/05_Features_by_protocol_version"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/features/feature-compatibility"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Delta Lake feature compatibility and protocols - Features by protocol version

[← Azure Databricks and Databricks Runtime compatibility](<04_Azure_Databricks_and_Databricks_Ru.md>) · [overview ↑](<_index.md>) · section 5/5 of [Delta Lake feature compatibility and protocols](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Reference for Delta Lake table feature compatibility and protocol versions on Azure Databricks, including reader and writer requirements for each feature and how to manage protocol upgrades.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/features/feature-compatibility](https://learn.microsoft.com/en-us/azure/databricks/tables/features/feature-compatibility); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

For Databricks Runtime compatibility, see [Azure Databricks and Databricks Runtime compatibility](#dbr).

Delta Lake uses separate `minReaderVersion` and `minWriterVersion` values to specify protocol capabilities. The open source Delta Lake protocol has standardized on table features, but some clients still use legacy protocol versioning. Because some clients might not support all features, Databricks recommends that you verify with your client documentation and test compatibility before enabling new features on production tables.

Apache Iceberg uses a single `format-version` instead of separate reader and writer versions. An Iceberg format version indicates which features are available but doesn't mandate their use. Features are opt-in, except for row tracking which is mandatory in format version 3. When a feature shows *N/A* in the Iceberg column, it's a Delta-specific feature without a direct Iceberg equivalent.

The following table lists protocol version requirements for Delta Lake and Apache Iceberg table features. The feature type indicates whether a feature must be respected for writes only or for both reads and writes.

| Feature | Delta `minWriterVersion` | Delta `minReaderVersion` | Iceberg `format-version` | Feature type |
| --- | --- | --- | --- | --- |
| [Basic functionality](<../delta/_index.md>) | 2 | 1 | 1 | Writer |
| [`CHECK` constraints](<../constraints.md#check-constraint>) | 3 | 1 | N/A | Writer |
| [Change data feed](<../change_data_feed/_index.md>) | 4 | 1 | N/A | Writer |
| [Generated columns](<../generated_columns/_index.md>) | 4 | 1 | N/A | Writer |
| [Column mapping](<../column_mapping.md>) | 5 | 2 | N/A | Reader and writer |
| [Identity columns](<../generated_columns/_index.md>) | 6 | 1 | N/A | Writer |
| [Row tracking](<../row_tracking.md>) | 7 | 1 | 3 | Writer |
| [Deletion vectors](<../deletion_vectors.md>) | 7 | 3 | 3 | Reader and writer |
| [TimestampNTZ](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/timestamp-ntz-type) | 7 | 3 | 1 | Reader and writer |
| [Liquid clustering](<../clustering/_index.md>) | 7 | 3 | 1 | Reader and writer [(1)](#f1) |
| [Iceberg reads](<../iceberg_reads/_index.md>) | 7 | 2 | N/A | Writer [(2)](#f2) |
| [Type widening](<../type_widening/_index.md>) | 7 | 3 | N/A | Reader and writer |
| [Variant](<../variant.md>) | 7 | 3 | 3 | Reader and writer |
| [Variant shredding](<../variant.md>) | 7 | 3 | 3 | Reader and writer |
| [Collations](https://learn.microsoft.com/en-us/azure/databricks/tables/features/collation) | 7 | 3 | N/A | Reader and writer |
| [Protected checkpoints](<../drop_feature.md>) | 7 | 1 | N/A | Writer |
| [Catalog commits](<../catalog_commits.md>) | 7 | 3 | N/A | Reader and writer |

**(1)**: Liquid clustering implements hidden partitioning.

**(2)**: Requires column mapping to be enabled.
