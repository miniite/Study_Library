---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/manage_external_locations/08_Set_up_file_events_for_an_external"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage external locations - Set up file events for an external location - Step 1: Confirm that Azure Databricks has access to file events in Azure Data Lake Storage or AWS S3

[← Set up file events for an external location - Prerequisites](<07_Set_up_file_events_for_an_external.md>) · [Set up file events for an external location - Step 2: Choose a file event type →](<09_Set_up_file_events_for_an_external.md>) · section 8/13 of [Manage external locations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/13)** - This article describes administration tasks for Unity Catalog external locations on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you can enable file events for the external location securable object, you must ensure that your Azure Data Lake Storage or AWS S3 account is configured to give Azure Databricks access to the file events that it emits. If you want Azure Databricks to configure file events in Azure Data Lake Storage or AWS S3 for you, you must also ensure that Azure Databricks has the proper access.

Assigning this access is a recommended step when you configure storage credentials.

#### For Azure Data Lake Storage containers

To confirm that the managed identity or service principal that gives access to the external location is configured properly:

1. Get the storage credential identifier.

   1. In the sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
   2. Click **Connect** > **External Locations**.
   3. Select the external location.
   4. On the **Overview** tab, click the **Credential** name.
   5. Copy the storage credential identifier. You will use this in the next step.
   - For a managed identity storage credential copy the **Connector Id** or **User Assigned Managed Identity Id**
   - For a service principal storage credential copy the **Application (client) ID**.
2. Confirm that the storage credential has access to the following roles on the storage account:

   1. Log into your Azure Data Lake Storage storage account.
   2. Go to **Access Control (IAM)** and click the **Check access** button.
   3. For a managed identity, select either **User-assigned managed identity** or **Access Connector for Azure Databricks**. For a service principal, select **User, group, or service principal**.
   4. Search for the storage credential identifier that you copied in step 1.
   5. Confirm that it has the following roles on the storage account:

      - **Storage Blob Data Contributor**: Required for reading and writing data.
      - **Storage Queue Data Contributor**: Required for subscribing to file event notifications.
      - **Storage Account Contributor**: Required if you want Azure Databricks to automatically configure file events. If you do not grant this role, you must manually create the [Azure storage queue](https://learn.microsoft.com/en-us/azure/storage/queues/storage-queues-introduction) and configure the event subscription yourself. Manual configuration is a self-service process, and Databricks does not provide support for setting up these resources.
   6. If any of these roles is missing, go to the **Eligible assignments** tab and add them.
3. Confirm that the storage credential has the required roles on the resource group containing the storage account:

   1. Navigate to the Azure resource group that contains your Azure Data Lake Storage account.
   2. Go to **Access Control (IAM)** and click the **Check access** button.
   3. For a managed identity, select either **User-assigned managed identity** or **Access Connector for Azure Databricks**. For a service principal, select **User, group, or service principal**.
   4. Search for the storage credential identifier that you copied in step 1.
   5. Confirm that it has the following role on the resource group:

      - **EventGrid Data Contributor**: Required if you want Azure Databricks to automatically configure file events. If you do not grant this role, you must manually configure the event subscription yourself. Manual configuration is a self-service process, and Databricks does not provide support for setting up these resources.
   6. If this role is missing, click **Eligible assignments** and add it.
4. Make sure that **Allow trusted Microsoft services to access this resource** is enabled in your storage account networking rules.

#### Using a provided queue for Azure Data Lake Storage

Alternatively, to set up notification resources yourself and provide Azure Databricks with a queue endpoint (`File event type` set to `Provided`), confirm that the managed identity or service principal that gives access to the external location has the **Storage Queue Data Contributor** role on the storage account. This is a self-service operation and Databricks will not be able to provide support to set up the resources.

When using a provided queue, the [Azure Storage Queue](https://learn.microsoft.com/en-us/azure/storage/queues/storage-queues-introduction) must be subscribed to [Azure Event Grid](https://learn.microsoft.com/en-us/azure/event-grid/overview) notifications for the storage container that matches the external location. Configure the Event Grid subscription with the following event types:

- `Microsoft.Storage.BlobCreated`
- `Microsoft.Storage.BlobDeleted`
- `Microsoft.Storage.BlobRenamed`
- `Microsoft.Storage.DirectoryDeleted`
- `Microsoft.Storage.DirectoryRenamed`

To filter events for the external location prefix, set a subject filter on the Event Grid subscription. For example, if the external location points to `abfss://my-container@my-account.dfs.core.windows.net/path/to/data`, set the subject filter to begin with `/blobServices/default/containers/my-container/blobs/path/to/data`.

#### For S3 buckets

To verify that Azure Databricks can configure and subscribe to your bucket's event notifications:

1. Get the IAM role.

   1. In the sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
   2. Click **Connect** > **External Locations**.
   3. Select the external location.
   4. On the **Overview** tab, click the **Credential** name.
   5. On the storage credential **Overview** tab, copy the **IAM role (ARN)**.

      You will use this in the next step.
2. Log into your AWS account.
3. Go to **IAM** and search for the role that you copied in step 1.
4. Under **Permissions policies**, find the IAM policy or policies associated with the IAM role and open it.
5. Open the policy or policies and confirm that there is one that includes the following properties.

   To have Azure Databricks automatically create notification resources (`File event type` set to `Automatic`), use the following policy. It allows your Azure Databricks account to update your bucket's event notification configuration, create an SNS topic, create an SQS queue, and subscribe the SQS queue to the SNS topic.

   Replace `<BUCKET>` with the name of your S3 bucket.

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

   #### Using a provided queue for S3

   Alternatively, to set up notification resources yourself and provide Azure Databricks with a queue endpoint (`File event type` set to `Provided`), use the following policy. This is a self-service operation and Databricks will not be able to provide support to set up the resources.

   Replace `<QUEUE_NAME>` with the name of your SQS queue.

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "ManagedFileEventsReadStatement",
         "Effect": "Allow",
         "Action": ["sqs:DeleteMessage", "sqs:ReceiveMessage", "sqs:SendMessage", "sqs:PurgeQueue"],
         "Resource": ["arn:aws:sqs:*:*:<QUEUE_NAME>"]
       }
     ]
   }
   ```

   When using a provided queue, the queue must be subscribed to [S3 Event notifications](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html) for the prefix on the bucket that matches the external location. Events can be routed directly to the queue, or routed through SNS or EventBridge. When routing directly to SQS or through SNS, make sure the queue is subscribed to the following notifcations:

   - `s3:ObjectCreated:*`
   - `s3:ObjectRemoved:*`
   - `s3:LifecycleExpiration:*`

   When routing through EventBridge, make sure the queue is subscribed to the following notifications:

   - `Object Created`
   - `Object Deleted`

   See also [Create a storage credential that accesses ADLS Gen2](<../external_locations_adls/_index.md>).
6. If this policy is missing, add it to the IAM role.
