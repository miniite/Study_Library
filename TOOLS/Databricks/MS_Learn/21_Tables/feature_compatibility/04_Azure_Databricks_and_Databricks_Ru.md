---
id: "TOOLS/Databricks/MS_Learn/21_Tables/feature_compatibility/04_Azure_Databricks_and_Databricks_Ru"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/features/feature-compatibility"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Delta Lake feature compatibility and protocols - Azure Databricks and Databricks Runtime compatibility

[← Protocol changes](<03_Protocol_changes.md>) · [Features by protocol version →](<05_Features_by_protocol_version.md>) · section 4/5 of [Delta Lake feature compatibility and protocols](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Reference for Delta Lake table feature compatibility and protocol versions on Azure Databricks, including reader and writer requirements for each feature and how to manage protocol upgrades.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/features/feature-compatibility](https://learn.microsoft.com/en-us/azure/databricks/tables/features/feature-compatibility); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks introduces support for new Delta Lake features in Databricks Runtime releases:

- Tables written by a lower Databricks Runtime version have full read and write support in higher Databricks Runtime versions.
- Tables written by a higher Databricks Runtime version might use table features not supported in lower Databricks Runtime versions.
- Some features allow writes from lower Databricks Runtime versions without fully applying all optimizations for the enabled feature.

If you only use Delta Lake tables through Azure Databricks, you only need to track feature support using minimum Databricks Runtime requirements. If you read or write tables from external systems, you must verify that those clients support the table features enabled on your tables.

### Backported table feature support

In Databricks Runtime 12.2 LTS and above, *table features* replaced the integer-based protocol with granular flags that indicate which features a table uses.

Azure Databricks has backported table feature support to Databricks Runtime 11.3 LTS and below, instead of only supporting integer protocol versions, but only for features already supported in that release.

For example, you can read from and write to a table with generated columns enabled using table features in Databricks Runtime 9.1 LTS. However, you can't use Databricks Runtime 9.1 LTS to read from and write to a table with identity columns enabled using table features because identity columns requires Databricks Runtime 10.4 LTS and above.

When using table features with backported support, some operations available in a given Databricks Runtime version might not be available in the corresponding OSS Delta Lake version. If your architecture includes OSS Delta Lake clients, test compatibility before enabling table features on production tables.

### Delta Lake features and required Databricks Runtime versions

The following table lists the lowest Databricks Runtime version with full support for each feature, such that all generally available capabilities for both reads and writes are supported.

| Feature | Requires Databricks Runtime version or later | Documentation |
| --- | --- | --- |
| `CHECK` constraints | All supported Databricks Runtime versions | [`CHECK` constraint](<../constraints.md#check-constraint>) |
| Change data feed | All supported Databricks Runtime versions | [Use change data feed on Azure Databricks](<../change_data_feed/_index.md>) |
| Generated columns | All supported Databricks Runtime versions | [Delta Lake generated columns](<../generated_columns/_index.md>) |
| Column mapping | All supported Databricks Runtime versions | [Rename and drop columns with Delta Lake column mapping](<../column_mapping.md>) |
| Identity columns | All supported Databricks Runtime versions | [Identity columns](<../generated_columns/_index.md>) |
| Table features | All supported Databricks Runtime versions | [Protocol versions and table features](#table-features) |
| Deletion vectors | All supported Databricks Runtime versions | [Deletion vectors in Databricks](<../deletion_vectors.md>) |
| TimestampNTZ | Databricks Runtime 13.3 LTS | [`TIMESTAMP_NTZ` type](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/timestamp-ntz-type) |
| Iceberg reads | Databricks Runtime 13.3 LTS | [Read Delta Lake tables with Iceberg clients](<../iceberg_reads/_index.md>) |
| Liquid clustering | Databricks Runtime 13.3 LTS | [Use liquid clustering for tables](<../clustering/_index.md>) |
| Row tracking | Databricks Runtime 14.3 LTS | [Row tracking in Azure Databricks](<../row_tracking.md>) |
| Type widening | Databricks Runtime 15.4 LTS | [Type widening](<../type_widening/_index.md>) |
| Variant | Databricks Runtime 15.4 LTS | [Variant type support for Apache Iceberg and Delta Lake](<../variant.md>) |
| Collations | Databricks Runtime 16.1 | [Collation support for Delta Lake](https://learn.microsoft.com/en-us/azure/databricks/tables/features/collation) |
| Protected checkpoints | Databricks Runtime 16.3 | [Drop a Delta Lake table feature and downgrade table protocol](<../drop_feature.md>) |
| Catalog commits | Databricks Runtime 16.4 LTS | [Catalog commits](<../catalog_commits.md>) |

See [Databricks Runtime release notes versions and compatibility](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/).

Note

Lakeflow pipelines and Databricks SQL automatically upgrade runtime environments with regular releases to support new features. See [Lakeflow pipelines release notes and the release upgrade process](https://learn.microsoft.com/en-us/azure/databricks/release-notes/dlt/) and [Databricks SQL release notes](https://learn.microsoft.com/en-us/azure/databricks/sql/release-notes/).
