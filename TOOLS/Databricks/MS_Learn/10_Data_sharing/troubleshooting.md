---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/troubleshooting"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot common sharing issues in OpenSharing

**Learn page** · `troubleshooting-general` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/opensharing/troubleshooting)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the most common OpenSharing errors and how to fix them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/troubleshooting](https://learn.microsoft.com/en-us/azure/databricks/opensharing/troubleshooting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following sections describe common errors that might occur when you try to access data in a share.

## Resource limit exceeded errors

**Issue**: Your query on a shared table returns the error `RESOURCE_LIMIT_EXCEEDED`.

- `"RESOURCE_LIMIT_EXCEEDED","message":"The table metadata size exceeded limits"`
- `"RESOURCE_LIMIT_EXCEEDED","message":"The number of files in the table to return exceeded limits, consider contact your provider to optimize the table"`

**Possible causes**: There are limits on the number of files in metadata allowed for a shared table:

- **Active files**: A shared table supports a maximum of 400,000 active files (AddFile actions). If the number of active files exceeds this limit, queries return the "number of files exceeded" error.
- **Remove file actions**: A shared table supports a maximum of 100,000 RemoveFile actions in the Delta log. If the number of RemoveFile actions exceeds this limit, queries return the "metadata size exceeded" error.

You can request a limit increase for the active files limit. See [Resource limits](https://learn.microsoft.com/en-us/azure/databricks/resources/limits).

**Recommended fix**: Contact your data provider and ask them to optimize the shared table by running `OPTIMIZE` and `VACUUM` to compact small files and remove stale RemoveFile entries from the Delta log. For additional guidance, see [RESOURCE\_LIMIT\_EXCEEDED error when querying a Delta Sharing table](https://kb.databricks.com/resource_limit_exceeded-error-when-querying-a-delta-sharing-table) in the Databricks Knowledge Base.

## Vacuumed data file issue

**Issue**: You see an error message that throws a “404 The specified [path|key] does not exist” exception.

Spark error examples:

```
java.lang.Throwable: HTTP request failed with status: HTTP/1.1 404 The specified path does not exist.
```

or

```
HTTP request failed with status: HTTP/1.1 404 Not Found <?xml version="1.0" encoding="UTF-8"?>
<Error><Code>NoSuchKey</Code><Message>The specified key does not exist.</Message>
```

**Possible cause**: Typically you see this error because the data file corresponding to the pre-signed URL is vacuumed in the shared table and the data file belongs to a historical table version.

**Workaround**: Query the latest snapshot.

## Schema mismatch error with Open Source Spark

**Issue**: When using Open Source Spark (OSS), you see a schema mismatch error when reading OpenSharing tables.

Error example:

```
py4j.protocol.Py4JJavaError: An error occurred while calling o85.count.: org.apache.spark.SparkException: The schema or partition columns of your Delta table has changed since your DataFrame was created. Please redefine your DataFrame
```

**Possible cause**: The schema or partition columns of the Delta table changed after the DataFrame was created.

**Recommended fix**: Set the Spark configuration flag `spark.delta.sharing.client.useStructuralSchemaMatch` to `true`.

Note

The `spark.delta.sharing.client.useStructuralSchemaMatch` configuration is only available in `delta-sharing-client` 1.2.3 or above, which requires Apache Spark 4.0.0 or above.

```python
spark.conf.set("spark.delta.sharing.client.useStructuralSchemaMatch", "true")
```

## Storage network configuration issue

**Issue**: You see an error message that throws an `SSLCertVerificationError`.

Spark error example:

```
ssl.SSLCertVerificationError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1006)
```

**Possible cause**: Typically you see this error because there is a network restriction on the storage location of the shared table or volume.

**Recommended fix**: In the storage provider interface, allow access to the storage location by allowing the client IP in the storage account firewall settings.

## Shared materialization asset access issue

**Issue**: Your query on a shared view, materialized view, or streaming table returns the error `DS_MATERIALIZATION_QUERY_FAILED`.

```
"DS_MATERIALIZATION_QUERY_FAILED": "The shared asset could not be materialized due to the asset not being accessible in the materialization workspace. Please ask data provider to contact :re[DB] support to override the materialization workspace."
```

**Possible causes**: The provider does not have read-write access to the asset they are trying to share.

**Recommended fix**: Contact your data provider to ensure they have read-write access to the shared data asset.

## Network access error during data materialization

**Issue**: Your query on a shared data asset returns an error about accessing the data provider's cloud storage.

```
There was an issue accessing the data provider's cloud storage. Shared view materialization uses the Serverless compute of data provider's region to perform the materialization. Please contact the data provider to allowlist Serverless compute IPs of their corresponding region to access the view's dependent tables storage location.
```

**Possible causes**: The storage location for the materialized data has network restrictions (such as a firewall or private link) that prevent Azure Databricks serverless compute from accessing it. When sharing views, materialized views, or streaming tables, the data is temporarily materialized on the provider's side. The materialization storage location is the asset's parent schema or catalog storage location.

**Recommended fix**: The data provider needs to allowlist serverless compute IPs of their corresponding region to access the view's dependent tables storage location. To configure your firewall, see [Configure a firewall for serverless compute access](<../26_Security_compliance/serverless_firewall_config/_index.md>).

## Data asset "does not exist" error

If you click on a shared asset and encounter an object "does not exist" error, the share owner on the provider side might not have sufficient permissions on the asset. Contact your data provider and ask them to verify that the share owner has the required permissions on all shared assets. For more information about permissions required for a share owner to share a data asset, see [Requirements](<create_share/01_Requirements.md#requirements>) and [Grant recipient access to share](<grant_access.md#grant-recipient-access>).
