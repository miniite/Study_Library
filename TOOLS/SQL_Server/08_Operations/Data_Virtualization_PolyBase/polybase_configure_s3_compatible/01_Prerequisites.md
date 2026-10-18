---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_configure_s3_compatible/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-s3-compatible"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure PolyBase to access external data in S3-compatible object storage - Prerequisites

[← overview](<_index.md>) · [Permissions →](<02_Permissions.md>) · section 1/4 of [Configure PolyBase to access external data in S3-compatible object storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - The article explains how to use PolyBase on a SQL Server instance to query external data in S3-compatible object storage. Create external tables to reference the external data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-s3-compatible](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-s3-compatible); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use the S3-compatible object storage integration features, you need the following tools and resources:

- [Install PolyBase feature for SQL Server](<../polybase_installation/_index.md>).
- Install [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/ssms/sql-server-management-studio-ssms).
- S3-compatible storage.
- An S3 bucket created. Buckets can't be created or configured from SQL Server.
- A user (`Access Key ID`) and the secret (`Secret Key ID`) known to you. You need both to authenticate against the S3 object storage endpoint.
- Transport Layer Security (TLS) must be configured. It's assumed that all connections will be securely transmitted over HTTPS not HTTP. The endpoint will be validated by a certificate installed on the SQL Server OS Host. For more information on TLS and certificates, see [Configure SQL Server Database Engine for encrypting connections](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-sql-server-encryption).
