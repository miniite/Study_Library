---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_configure_s3_compatible/04_PolyBase_on_SQL_Server_on_Linux"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-s3-compatible"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure PolyBase to access external data in S3-compatible object storage - PolyBase on SQL Server on Linux

[← Authentication](<03_Authentication.md>) · [overview ↑](<_index.md>) · section 4/4 of [Configure PolyBase to access external data in S3-compatible object storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - The article explains how to use PolyBase on a SQL Server instance to query external data in S3-compatible object storage. Create external tables to reference the external data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-s3-compatible](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-s3-compatible); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For PolyBase on SQL Server on Linux, more configuration is needed.

- TLS must be configured. It's assumed that all connections will be securely transmitted over HTTPS not HTTP. The endpoint is validated by a certificate installed on the SQL Server OS Host.
- Certificate management is different on Linux. Review and follow the configuration detailed in [Linux support for S3-compatible storage](<../../Backup_and_Restore/sql_server_backup_to_url_s3_compatible_object/03_Supported_features.md#linux-support>).

## Related content

- [PolyBase overview](<../overview/_index.md>)
- [Configure PolyBase to access external data in S3-compatible object storage](<_index.md>)
- [Virtualize parquet file in a S3-compatible object storage with PolyBase](<../polybase_virtualize_parquet_file.md>)
- [PolyBase Transact-SQL reference](<../polybase_t_sql_objects.md>)
