---
id: "TOOLS/Databricks/MS_Learn/21_Tables"
level: 4
type: "topic"
tools: ["Databricks"]
---

# Tables

[↑ Microsoft Learn: Azure Databricks](<../_index.md>)

<!-- explainer:start -->
> **Tables** - 69 Microsoft Learn pages on Azure Databricks. Overview/concept pages first, then tutorials, how-tos, reference.
<!-- explainer:end -->

| # | Note | Type | Parts |
|---|---|---|---|
| 1 | [What is Delta Lake in Azure Databricks?](<delta/_index.md>) | overview | 4 |
| 2 | [Optimization recommendations on Azure Databricks](<optimizations.md>) | overview | 1 |
| 3 | [Azure Databricks tables concepts](<tables_concepts.md>) | concept-article | 1 |
| 4 | [Databricks Unity Catalog table types](<types.md>) | concept-article | 1 |
| 5 | [What is Apache Iceberg in Azure Databricks?](<iceberg/_index.md>) | concept-article | 5 |
| 6 | [Data skipping](<data_skipping.md>) | concept-article | 1 |
| 7 | [Table size on Azure Databricks](<size.md>) | concept-article | 1 |
| 8 | [Schema enforcement](<schema_enforcement.md>) | concept-article | 1 |
| 9 | [Transaction modes](<transaction_modes/_index.md>) | concept-article | 3 |
| 10 | [Tutorial: Coordinate transactions across tables](<tutorial_710484/_index.md>) | concept-article | 5 |
| 11 | [Optimize performance with caching on Azure Databricks](<disk_cache.md>) | concept-article | 1 |
| 12 | [Dynamic file pruning](<dynamic_file_pruning.md>) | concept-article | 1 |
| 13 | [Low shuffle merge on Azure Databricks](<low_shuffle_merge.md>) | concept-article | 1 |
| 14 | [Adaptive query execution](<aqe/_index.md>) | concept-article | 5 |
| 15 | [What is predictive I/O?](<predictive_io.md>) | concept-article | 1 |
| 16 | [Cost-based optimizer](<cbo.md>) | concept-article | 1 |
| 17 | [Isolation levels and write conflicts](<isolation.md>) | concept-article | 1 |
| 18 | [Isolation levels (WriteSerializable and Serializable)](<isolation_levels.md>) | concept-article | 1 |
| 19 | [Row-level concurrency](<row_level_concurrency/_index.md>) | concept-article | 4 |
| 20 | [Tutorial: Create and manage Delta Lake tables](<tutorial/_index.md>) | tutorial | 9 |
| 21 | [Azure Databricks tables](<tables.md>) | landing-page | 1 |
| 22 | [Unity Catalog managed tables for Delta Lake and Apache Iceberg](<managed/_index.md>) | feature-guide | 4 |
| 23 | [Automatic upgrades](<automatic_upgrades/_index.md>) | feature-guide | 5 |
| 24 | [Convert external or foreign Delta Lake tables to Unity Catalog managed tables](<convert_to_managed/_index.md>) | how-to | 9 |
| 25 | [Predictive optimization for Unity Catalog managed tables](<predictive_optimization/_index.md>) | feature-guide | 3 |
| 26 | [Work with external tables](<external.md>) | feature-guide | 1 |
| 27 | [Partition discovery for external tables](<external_partition_discovery.md>) | feature-guide | 1 |
| 28 | [Work with foreign tables](<foreign.md>) | feature-guide | 1 |
| 29 | [Convert a foreign table to an external Unity Catalog table](<convert_foreign_external.md>) | how-to | 1 |
| 30 | [Temporary tables in Databricks SQL and Databricks Runtime](<temporary_tables/_index.md>) | feature-guide | 6 |
| 31 | [Use Apache Iceberg v3 features](<iceberg_v3.md>) | feature-guide | 1 |
| 32 | [Clone a managed table that uses Iceberg](<clone.md>) | how-to | 1 |
| 33 | [Drop or replace a table](<drop_table.md>) | how-to | 1 |
| 34 | [Optimize data file layout](<optimize.md>) | how-to | 1 |
| 35 | [Remove unused data files with vacuum](<vacuum/_index.md>) | feature-guide | 7 |
| 36 | [Automatic row deletion with auto time-to-live](<auto_ttl/_index.md>) | feature-guide | 4 |
| 37 | [Clone a table on Azure Databricks](<clone_2e9b9b/_index.md>) | feature-guide | 4 |
| 38 | [Shallow clone for Unity Catalog tables](<clone_unity_catalog/_index.md>) | feature-guide | 4 |
| 39 | [Review table details with describe detail](<table_details.md>) | how-to | 1 |
| 40 | [Enrich tables with custom metadata](<custom_metadata.md>) | how-to | 1 |
| 41 | [Use liquid clustering for tables](<clustering/_index.md>) | feature-guide | 11 |
| 42 | [Control data file size](<tune_file_size/_index.md>) | best-practice | 6 |
| 43 | [When to partition tables on Azure Databricks](<partitions.md>) | best-practice | 1 |
| 44 | [Catalog commits](<catalog_commits.md>) | how-to | 1 |
| 45 | [Use change data feed on Azure Databricks](<change_data_feed/_index.md>) | feature-guide | 3 |
| 46 | [Checkpoint V2](<checkpoint_v2.md>) | feature-guide | 1 |
| 47 | [Rename and drop columns with Delta Lake column mapping](<column_mapping.md>) | how-to | 1 |
| 48 | [Deletion vectors in Databricks](<deletion_vectors.md>) | feature-guide | 1 |
| 49 | [Drop a Delta Lake table feature and downgrade table protocol](<drop_feature.md>) | how-to | 1 |
| 50 | [Delta Lake generated columns](<generated_columns/_index.md>) | feature-guide | 4 |
| 51 | [Parquet v2](<parquet_v2.md>) | feature-guide | 1 |
| 52 | [Row tracking in Azure Databricks](<row_tracking.md>) | how-to | 1 |
| 53 | [Constraints on Azure Databricks](<constraints.md>) | feature-guide | 1 |
| 54 | [Type widening](<type_widening/_index.md>) | feature-guide | 8 |
| 55 | [Read Delta Lake tables with Iceberg clients](<iceberg_reads/_index.md>) | feature-guide | 9 |
| 56 | [Variant type support for Apache Iceberg and Delta Lake](<variant.md>) | feature-guide | 1 |
| 57 | [Use variant shredding to optimize performance](<variant_shredding.md>) | feature-guide | 1 |
| 58 | [Work with table history](<history/_index.md>) | feature-guide | 5 |
| 59 | [Update table schemas with schema evolution](<update_schema/_index.md>) | how-to | 3 |
| 60 | [Transactions](<transactions/_index.md>) | feature-guide | 10 |
| 61 | [Archival support in Azure Databricks](<archive_delta/_index.md>) | feature-guide | 7 |
| 62 | [Range join optimization](<range_join/_index.md>) | how-to | 4 |
| 63 | [Full-text search indexes on Unity Catalog managed tables](<full_text_search_indexes/_index.md>) | feature-guide | 5 |
| 64 | [Bloom filter indexes (deprecated)](<bloom_filters.md>) | feature-guide | 1 |
| 65 | [Best practices: Delta Lake](<best_practices.md>) | best-practice | 1 |
| 66 | [Delta Lake limitations on S3](<s3_limitations.md>) | reference | 1 |
| 67 | [Delta Lake feature compatibility and protocols](<feature_compatibility/_index.md>) | reference | 5 |
| 68 | [Table history schema and operation metrics](<history_schema/_index.md>) | reference | 3 |
| 69 | [Table properties reference](<table_properties/_index.md>) | reference | 2 |
