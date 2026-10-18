---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/kms_s3"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/keys/kms-s3"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure encryption for S3 with KMS

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/keys/kms-s3)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure KMS encryption for s3a:// paths in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/keys/kms-s3](https://learn.microsoft.com/en-us/azure/databricks/security/keys/kms-s3); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page covers how to configure server-side encryption with a KMS key for reading files in `s3a://` paths using Unity Catalog. It is provided for users who need cross-cloud access to external tables and volumes in encrypted S3 buckets.

## Configure encryption for S3 using Unity Catalog

AWS supports S3 bucket policies that require encryption headers to be set by the client. If your S3 bucket requires encryption headers on requests, you must configure an encryption algorithm on the external location in Unity Catalog. This setting configures the correct header when accessing data in your S3 bucket. SSE encryption is not supported with external tables shared using OpenSharing.

### Step 1: Update your KMS key policy in AWS

To protect data in S3, AWS supports server-side encryption (SSE) with Amazon S3 managed keys (SSE-S3) or AWS KMS keys (SSE-KMS). If you use an AWS S3 managed key, skip to step 2.

1. In AWS, go to the KMS service.
2. Click the key to which you want to add permission.
3. In the **Key Policy** section, select **Switch to policy view**.
4. Edit the key policy section that allows S3 to use the key, for example:

   ```json
   {
       "Sid": "Allow access through S3 for all principals in the account that are authorized to use S3",
       "Effect": "Allow",
       "Principal": {
           "AWS": "*"
       },
       "Action": [
           "kms:Encrypt",
           "kms:Decrypt",
           "kms:ReEncrypt*",
           "kms:GenerateDataKey*",
           "kms:DescribeKey"
       ],
       "Resource": "*",
       "Condition": {
           "StringEquals": {
               "kms:CallerAccount": "<AWS ACCOUNT ID>",
               "kms:ViaService": "s3.<REGION>.amazonaws.com"
           }
       }
   },
   ```
5. Click **Save changes**.

### Step 2: Configure access to S3 using Unity Catalog

1. Create a storage credential to connect to S3, using the instructions in [Create a storage credential that accesses ADLS Gen2](<../06_Data_guides/external_locations_adls/_index.md>).

   Ensure that you create the IAM policy in the same account as the S3 bucket. If you are using SSE-KMS, include the following in the policy:

   ```json
     {
       "Action": [
           "kms:Decrypt",
           "kms:Encrypt",
           "kms:GenerateDataKey*"
       ],
       "Resource": [
           "arn:aws:kms:<KMS-KEY>"
       ],
       "Effect": "Allow"
   },
   ```

   See [Step 1: Create an IAM role](<../06_Data_guides/s3_external_location_manual/_index.md>).
2. Create an external location to connect to S3 using [Catalog Explorer](<../06_Data_guides/external_locations_adls/_index.md>) or [SQL](<../06_Data_guides/external_locations_adls/_index.md>).
3. Configure server-side encryption on your external location, using the instructions in [Configure an encryption algorithm on an external location (AWS S3 only)](<../06_Data_guides/manage_external_locations/_index.md>).
