---
id: "TOOLS/Databricks/MS_Learn/21_Tables/feature_compatibility/03_Protocol_changes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/features/feature-compatibility"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Delta Lake feature compatibility and protocols - Protocol changes

[← Protocol versions and table features](<02_Protocol_versions_and_table_featur.md>) · [Azure Databricks and Databricks Runtime compatibility →](<04_Azure_Databricks_and_Databricks_Ru.md>) · section 3/5 of [Delta Lake feature compatibility and protocols](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Reference for Delta Lake table feature compatibility and protocol versions on Azure Databricks, including reader and writer requirements for each feature and how to manage protocol upgrades.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/features/feature-compatibility](https://learn.microsoft.com/en-us/azure/databricks/tables/features/feature-compatibility); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The protocol for a table changes under the following conditions:

- If a new feature is enabled, the protocol is upgraded.
- If a table feature is dropped, the protocol is downgraded.

Turning off a table feature does not result in a protocol downgrade. You must drop the feature to fully remove it from the protocol. Not all table features can be dropped. See [Drop a Delta Lake table feature and downgrade table protocol](<../drop_feature.md>).

All protocol change operations conflict with concurrent writes. Streaming reads fail when they encounter a commit that changes table metadata. To continue, restart the affected streams. For recommended methods, see [Production considerations for Structured Streaming](<../../07_Data_Engineering/production_5d6866/_index.md>).

Note

Databricks recommends that you never directly alter the `minReaderVersion` and `minWriterVersion` table properties. Changing these properties does not prevent protocol upgrades, and setting them to a lower value does not downgrade the table. See [Drop a Delta Lake table feature and downgrade table protocol](<../drop_feature.md>).

### What triggers a protocol upgrade

When you enable a feature, the table protocol is automatically upgraded.

Protocol upgrades are triggered in the following ways:

- Enable automatically based on the syntax used in `CREATE` or `ALTER` statements. For example, `CLUSTER BY` in a `CREATE TABLE` statement automatically enables liquid clustering, and `GENERATED ALWAYS AS` enables generated columns.
- Enable explicitly through table properties. For example, setting `'delta.enableDeletionVectors' = true` enables deletion vectors.
- Enabling a feature might automatically enable required features. For example, enabling Iceberg reads automatically enables column mapping, and enabling liquid clustering automatically enables checkpoint V2. Review the relevant Azure Databricks documentation to determine which table features a given feature requires.

Reader features upgrade both the read and write protocols. For example, column mapping is a reader feature and requires upgrading both protocols because data is stored differently in storage.

Writer features, such as `CHECK` constraints, only upgrade the write protocol.

Warning

Most protocol version upgrades are irreversible and might break existing Delta Lake table readers, writers, or both. Upgrade specific tables only when needed, and verify that all current and future production tools support the new protocol version.

Protocol downgrades are available for some features. See [Drop a Delta Lake table feature and downgrade table protocol](<../drop_feature.md>).

## Lowest possible protocol

Delta Lake resolves the table protocol to the lowest version that supports all enabled features. This can only lower `minReaderVersion` or `minWriterVersion`, never raise them. Table features are never removed automatically. Use `DROP FEATURE` to remove a table feature from the protocol.

If all enabled features are fully supported at a lower integer-based protocol version, the table might revert to that version and drop `readerFeatures` or `writerFeatures` from the protocol. This doesn't disable any features. Lower protocol versions increase compatibility because all clients must respect them.
