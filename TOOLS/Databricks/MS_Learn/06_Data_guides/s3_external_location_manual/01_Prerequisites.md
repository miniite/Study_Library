---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/s3_external_location_manual/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/s3/s3-external-location-manual"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to an AWS S3 external location (read-only) - Prerequisites

[← overview](<_index.md>) · [Create a storage credential that accesses an AWS S3 bucket →](<02_Create_a_storage_credential_that_a.md>) · section 1/3 of [Connect to an AWS S3 external location (read-only)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to use Catalog Explorer or SQL to connect to an AWS S3 external location from Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/s3/s3-external-location-manual](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/s3/s3-external-location-manual); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You must create the S3 bucket that you want to use as an external location in AWS before you create the external location object in Azure Databricks.

- Do not use dot notation (for example, `incorrect.bucket.name.notation`) in S3 bucket names. Although AWS allows dots in bucket names, Databricks does not support S3 buckets with dot notation. Buckets containing dots can cause compatibility issues with features like OpenSharing due to SSL certificate validation failures. For more information, see the [AWS bucket naming best practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucketnamingrules.html#automatically-created-buckets).
- External location paths must contain only standard ASCII characters (letters `A–Z`, `a–z`, digits `0–9`, and common symbols like `/`, `_`, `-`).
- The bucket cannot have an S3 access control list attached to it.
- Avoid using a path in S3 that is already defined as an external location in another Unity Catalog metastore. You can safely read data in a single external S3 location from more than one metastore, but concurrent writes to the same S3 location from multiple metastores can lead to consistency issues.

**Databricks permissions requirements**:

- You must have the `CREATE STORAGE CREDENTIAL` privilege on the metastore. Metastore admins have `CREATE STORAGE CREDENTIAL` on the metastore by default.
- You must have the `CREATE EXTERNAL LOCATION` privilege on both the metastore and the storage credential referenced in the external location. Metastore admins have `CREATE EXTERNAL LOCATION` on the metastore by default.

**AWS permissions requirements**:

- You must have `iam:CreateRole` permissions to create the IAM role.
