---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/s3_external_location_manual/02_Create_a_storage_credential_that_a"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/s3/s3-external-location-manual"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to an AWS S3 external location (read-only) - Create a storage credential that accesses an AWS S3 bucket

[← Prerequisites](<01_Prerequisites.md>) · [Create an external location for an AWS S3 bucket →](<03_Create_an_external_location_for_an.md>) · section 2/3 of [Connect to an AWS S3 external location (read-only)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to use Catalog Explorer or SQL to connect to an AWS S3 external location from Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/s3/s3-external-location-manual](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/s3/s3-external-location-manual); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before creating an external location, you need a storage credential that allows access to the S3 bucket. If you already have a storage credential, you can skip to  [Create an external location for an AWS S3 bucket](#create-external-location).

### Step 1: Create an IAM role

In AWS, create an IAM role that gives access to the S3 bucket that you want your users to access. This IAM role must be defined in the same account as the S3 bucket.

Tip

If you have already created an IAM role that provides this access, you can skip this step and go straight to [Step 2: Give Azure Databricks the IAM role details](#create-storage-credentials-2).

1. Create an IAM role that will allow access to the S3 bucket.

   Role creation is a two-step process. In this step you create the role, adding a *temporary* trust relationship policy and a placeholder external ID that you then modify after creating the storage credential in Azure Databricks.

   You must modify the trust policy *after* you create the role because your role must be self-assuming (that is, it must be configured to trust itself). The role must therefore exist before you add the self-assumption statement. For information about self-assuming roles, see this [Amazon blog article](https://aws.amazon.com/blogs/security/announcing-an-update-to-iam-role-trust-policy-behavior/).

   Important

   Databricks blocks new and existing storage credentials based on IAM roles that are not self-assuming. For details, see [Self-assuming role enforcement policy](#self-assuming-block).

   To create the policy, you must use a placeholder external ID.

   1. Create the IAM role with a **Custom Trust Policy**.
   2. In the **Custom Trust Policy** field, paste the following policy JSON.

      This policy establishes a cross-account trust relationship so that Unity Catalog can assume the role to access the data in the bucket on behalf of Databricks users. This is specified by the ARN in the `Principal` section. It is a static value that references a role created by Databricks.

      The policy sets the external ID to `0000` as a placeholder. You will update this to the external ID of your storage credential in a later step.

      ```json
      {
        "Version": "2012-10-17",
        "Statement": [
          {
            "Effect": "Allow",
            "Principal": {
              "AWS": ["arn:aws:iam::414351767826:role/unity-catalog-prod-UCAzureMainRole-1AJ6UQSSB8F0Q"]
            },
            "Action": "sts:AssumeRole",
            "Condition": {
              "StringEquals": {
                "sts:ExternalId": "0000"
              }
            }
          }
        ]
      }
      ```
   3. Skip the permissions policy configuration. You'll go back to add that in a later step.
   4. Save the IAM role.
2. Create the following IAM policy in the same account as the S3 bucket, replacing the following values:

   - `<BUCKET>`: The name of the S3 bucket.
   - `<KMS-KEY>`: Optional. If encryption is enabled, provide the name of the KMS key that encrypts the S3 bucket contents. **If encryption is disabled, remove the entire KMS section of the IAM policy.**

     Note

     If encryption is enabled, you must update your KMS key policy in AWS to grant access to the Unity Catalog IAM role. Otherwise, Unity Catalog cannot access data in the bucket. Add the following to the key policy, replacing the placeholders with your values:

     ```json
     "Principal": {
       "AWS": "arn:aws:iam::<AWS-ACCOUNT-ID>:role/<UNITY-CATALOG-IAM-ROLE>"
     }
     ```

     See [Configure encryption for S3 using Unity Catalog](<../../26_Security_compliance/kms_s3.md#uc>).
   - `<AWS-ACCOUNT-ID>`: The Account ID of your AWS account (not your Databricks account).
   - `<AWS-IAM-ROLE-NAME>`: The name of the AWS IAM role that you created in the previous step.

   This IAM policy grants read-only access.

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Action": ["s3:GetObject", "s3:ListBucket", "s3:GetBucketLocation"],
         "Resource": ["arn:aws:s3:::<BUCKET>/*", "arn:aws:s3:::<BUCKET>"],
         "Effect": "Allow"
       },
       {
         "Action": ["kms:Decrypt"],
         "Resource": ["arn:aws:kms:<KMS-KEY>"],
         "Effect": "Allow"
       },
       {
         "Action": ["sts:AssumeRole"],
         "Resource": ["arn:aws:iam::<AWS-ACCOUNT-ID>:role/<AWS-IAM-ROLE-NAME>"],
         "Effect": "Allow"
       }
     ]
   }
   ```
3. Create an IAM policy for file events in the same account as the S3 bucket.

   Note

   If you do not grant Azure Databricks access to configure file events on your behalf, you must configure file events manually for each location. Skipping this manual configuration limits your access to several Databricks features. For more information about file events, see  [Set up file events for an external location](<../manage_external_locations/_index.md>).

   The IAM policy grants Azure Databricks permission to update your bucket's event notification configuration, create an SNS topic, create an SQS queue, and subscribe the SQS queue to the SNS topic. These are required resources for features that use file events. Replace `<BUCKET>` with the name of the S3 bucket.

   File events permissions allow Databricks to set up and manage notification infrastructure that routes file change metadata (object keys, event types) from your S3 bucket to Databricks. They do not grant any new access to your data; file contents are never transmitted through this infrastructure.

   - **SetupStatement:** Allows Databricks to configure S3 bucket notifications and create managed SNS topics and SQS queues (prefixed `csms-*`) for delivering file change events.
   - **ListStatement:** Allows Databricks to discover and audit the managed SNS/SQS resources it has created.
   - **TeardownStatement:** Allows Databricks to clean up SNS topics and SQS queues when file events are disabled or the external location is deleted.

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "ManagedFileEventsSetupStatement",
         "Effect": "Allow",
         "Action": [
           "s3:GetBucketNotification",
           "s3:PutBucketNotification",
           "sns:ListSubscriptionsByTopic",
           "sns:GetTopicAttributes",
           "sns:SetTopicAttributes",
           "sns:CreateTopic",
           "sns:TagResource",
           "sns:Publish",
           "sns:Subscribe",
           "sqs:CreateQueue",
           "sqs:DeleteMessage",
           "sqs:ReceiveMessage",
           "sqs:SendMessage",
           "sqs:GetQueueUrl",
           "sqs:GetQueueAttributes",
           "sqs:SetQueueAttributes",
           "sqs:TagQueue",
           "sqs:ChangeMessageVisibility",
           "sqs:PurgeQueue"
         ],
         "Resource": ["arn:aws:s3:::<BUCKET>", "arn:aws:sqs:*:*:csms-*", "arn:aws:sns:*:*:csms-*"]
       },
       {
         "Sid": "ManagedFileEventsListStatement",
         "Effect": "Allow",
         "Action": ["sqs:ListQueues", "sqs:ListQueueTags", "sns:ListTopics"],
         "Resource": ["arn:aws:sqs:*:*:csms-*", "arn:aws:sns:*:*:csms-*"]
       },
       {
         "Sid": "ManagedFileEventsTeardownStatement",
         "Effect": "Allow",
         "Action": ["sns:Unsubscribe", "sns:DeleteTopic", "sqs:DeleteQueue"],
         "Resource": ["arn:aws:sqs:*:*:csms-*", "arn:aws:sns:*:*:csms-*"]
       }
     ]
   }
   ```
4. Attach the IAM policies to the IAM role.

   In the role's **Permission** tab, attach the IAM policies that you just created.

### Step 2: Give Azure Databricks the IAM role details

1. In Azure Databricks, log in to a workspace that is linked to the Unity Catalog metastore.

   You must have the `CREATE STORAGE CREDENTIAL` privilege. The metastore admin and account admin roles both include this privilege.
2. In the sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
3. Click **Connect** > **Credentials**.
4. Select **Create credential**.
5. Select a **Credential Type** of **AWS IAM Role**.
6. Enter a name for the credential, the IAM Role ARN that authorizes Unity Catalog to access the storage location on your cloud tenant, and an optional comment.
7. (Optional) If you want users to have read-only access to the external locations that use this storage credential, in **Advanced options** select **Limit to read-only use**. You can change this setting later. For more information, see [Mark a storage credential as read-only](<../manage_storage_credentials/_index.md>).
8. Click **Create**.
9. In the **Credential created** dialog, copy the **External ID**.
10. Click **Done**.
11. (Optional) Bind the storage credential to specific workspaces.

    By default, any privileged user can use the storage credential on any workspace attached to the metastore. If you want to allow access only from specific workspaces, go to the **Workspaces** tab and assign workspaces. See [Assign a storage credential to specific workspaces](<../manage_storage_credentials/_index.md>).

### Step 3: Update the IAM role trust relationship policy

In AWS, modify the trust relationship policy to add your storage credential's external ID and make it self-assuming.

1. Return to your saved IAM role and go to the **Trust Relationships** tab.
2. Click **Edit trust policy**, and update the policy to match the following, replacing `<STORAGE-CREDENTIAL-EXTERNAL-ID>` with the external ID you copied in the previous step:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Principal": {
           "AWS": [
             "arn:aws:iam::414351767826:role/unity-catalog-prod-UCAzureMainRole-1AJ6UQSSB8F0Q",
             "arn:aws:iam::<YOUR-AWS-ACCOUNT-ID>:role/<THIS-ROLE-NAME>"
           ]
         },
         "Action": "sts:AssumeRole",
         "Condition": {
           "StringEquals": {
             "sts:ExternalId": "<STORAGE-CREDENTIAL-EXTERNAL-ID>"
           }
         }
       }
     ]
   }
   ```

### Step 4: Validate the storage credential

After you have made the changes to the IAM role trust policy in [Step 3: Update the IAM role trust relationship policy](#create-storage-credentials-3), verify that your IAM role is properly configured to be used as a storage credential.

Note

To validate the configuration, you must be the storage credential owner, a metastore admin, or you have `CREATE EXTERNAL LOCATION` permissions on the storage credential.

1. In Azure Databricks, log in to a workspace that is linked to the metastore.
2. In the sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
3. Click **Connect** > **Credentials**.
4. Select the storage credential that you want to validate.
5. Click **Validate Configuration**.
6. If any of the checks fail, return to [Step 3: Update the IAM role trust relationship policy](#create-storage-credentials-3) and review the IAM role's trust policy to configure them correctly.

After the storage credential is validated, you can use it to [create an external location](#create-external-location).

### Self-assuming role enforcement policy

Important

If you do not encounter a 'Failed - Self Assume Role' error during connection validation, you can skip this section.

On June 30, 2023, AWS [updated its IAM role trust policy](https://aws.amazon.com/blogs/security/announcing-an-update-to-iam-role-trust-policy-behavior) to require that IAM roles explicitly self-trust for `STS:AssumeRole` calls. As a result, Databricks requires that AWS IAM roles for storage credentials be self-assuming. For details, see this [community blog post](https://community.databricks.com/t5/product-platform-updates/update-your-uc-aws-iam-roles-to-include-self-assume-capabilities/ba-p/67347).

On January 20, 2025, Azure Databricks began blocking the usage of existing storage credentials with non-self-assuming IAM roles. This can break workloads and jobs that run using non-self-assuming credentials.

To check whether an AWS IAM role for a storage credential is self-assuming, follow the instructions in [Step 4: Validate the storage credential](#create-storage-credentials-4). If the **Self Assume Role** check fails, revisit [Step 3: Update the IAM role trust relationship policy](#create-storage-credentials-3) and reconfigure the IAM role's trust policy to trust itself.

If you have multiple storage credentials in a metastore that you want to check, use the following notebook to verify the self-assuming capabilities of all storage credentials in your metastore:

#### Self-assuming storage credential verification notebook

[Get notebook](https://docs.databricks.com/notebooks/source/unity-catalog-self-assume-check.html)
