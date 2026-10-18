---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_configure_s3_compatible/02_Permissions"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-s3-compatible"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure PolyBase to access external data in S3-compatible object storage - Permissions

[← Prerequisites](<01_Prerequisites.md>) · [Authentication →](<03_Authentication.md>) · section 2/4 of [Configure PolyBase to access external data in S3-compatible object storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - The article explains how to use PolyBase on a SQL Server instance to query external data in S3-compatible object storage. Create external tables to reference the external data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-s3-compatible](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-s3-compatible); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In order for the proxy user to read the content of an S3 bucket, the user (`Access Key ID`) needs to be allowed to perform the following actions against the S3 endpoint:

- **GetBucketLocation** and **GetObject** permissions are needed to read a specific file from S3 object storage.
   - **ListBucket** is required for external tables or OPENROWSET queries that point to an S3 folder location, instead of a single file. Without **ListBucket** permissions, you'll receive the error `Msg 4860, Level 16, State 7, Line 15 Cannot bulk load. The file "s3://<ip address>:9000/bucket/*.*" does not exist or you do not have file access rights.`
- **PutObject** permission is needed to write to S3 object storage.

> **Tip**
> Your S3-compliant object storage provider might require additional API operation permissions, or use different naming for roles containing permissions to API operations. Consult your product documentation.

### Enable PolyBase

1. Enable PolyBase in `sp_configure`:

    ```sql
    EXEC sp_configure @configname = 'polybase enabled', @configvalue = 1;
    GO
    RECONFIGURE
    GO
    ```

1. Confirm the setting:

    ```sql
    EXEC sp_configure @configname = 'polybase enabled';
    ```
