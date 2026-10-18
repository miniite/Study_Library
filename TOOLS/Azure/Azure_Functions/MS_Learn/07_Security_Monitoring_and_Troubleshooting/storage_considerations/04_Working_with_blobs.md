---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/storage_considerations/04_Working_with_blobs"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Storage considerations for Azure Functions - Working with blobs

[← Storage account guidance](<03_Storage_account_guidance.md>) · [Storage data encryption →](<05_Storage_data_encryption.md>) · section 4/8 of [Storage considerations for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Learn about the storage requirements of Azure Functions and about encrypting stored data, including important considerations for your function app instances.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations](https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A key scenario for Functions is file processing of files in a blob container, such as for image processing or sentiment analysis. To learn more, see [Process file uploads](<../../01_Overview_and_Resources/functions_scenarios/01_Process_file_uploads.md#process-file-uploads>). 

### Trigger on a blob container

There are several ways to run your function code based on changes to blobs in a storage container, as indicated by this diagram: 

![Diagram that shows the various options for triggering a function when items are added or updated in a Blob Storage container in Azure.](<../../_media/functions_blob_storage_trigger_options_1893ff.png>)

Use the following table to determine which function trigger best fits your needs for processing added or updated blobs in a container:

| Strategy | Blob trigger (polling) | Blob trigger (event-driven) | Queue trigger | Event Grid trigger | 
| ----- | ----- | ----- | ----- | ---- |
| Latency | High (up to 10 min) | Low | Medium  | Low | 
| [Storage account](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/common/storage-account-overview#types-of-storage-accounts) limitations | Doesn't support blob-only accounts¹ and accounts that have hierarchical namespace (HNS) enabled, such as Azure Data Lake Storage Gen2 accounts | Doesn't support general-purpose v1 accounts | None | Doesn't support general-purpose v1 accounts |
| Trigger type | [Blob storage](<../../05_Triggers_and_Bindings/functions_bindings_storage_blob_trigger/_index.md>) | [Blob storage](<../../05_Triggers_and_Bindings/functions_bindings_storage_blob_trigger/_index.md>) | [Queue storage](<../../05_Triggers_and_Bindings/functions_bindings_storage_queue_trigger/_index.md>) | [Event Grid](<../../05_Triggers_and_Bindings/functions_bindings_event_grid_trigger/_index.md>) |
| Extension version | Any | Storage v5.x+ |Any |Any |
| Processes existing blobs | Yes | No | No | No |
| Filters | [Blob name pattern](<../../05_Triggers_and_Bindings/functions_bindings_storage_blob_trigger/10_Blob_name_patterns.md#blob-name-patterns>)  | [Event filters](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/blobs/storage-blob-event-overview#filtering-events) | n/a | [Event filters](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/blobs/storage-blob-event-overview#filtering-events) |
| Requires [event subscription](https://learn.microsoft.com/en-us/azure/azure-functions/../event-grid/concepts#event-subscriptions) | No | Yes | No | Yes |
| Supports [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>) | No | Yes | Yes | Yes |
| Supports high-scale² | No | Yes | Yes | Yes |
| Works with [inbound access restrictions](<../../06_Hosting_Scale_and_Networking/functions_networking_options/04_Inbound_access_restrictions.md#inbound-access-restrictions>) | Yes | No | Yes | Yes<sup>3</sup> | 
| Description | Default trigger behavior, which relies on polling the container for updates. For more information, see the examples in the [Blob storage trigger reference](<../../05_Triggers_and_Bindings/functions_bindings_storage_blob_trigger/02_Example.md#example>). | Consumes blob storage events from an event subscription. Requires a `Source` parameter value of `EventGrid`. For more information, see [Tutorial: Trigger Azure Functions on blob containers using an event subscription](<../../03_Tutorials/functions_event_grid_blob_trigger/_index.md>). | Blob name string is manually added to a storage queue when a blob is added to the container. A Queue storage trigger passes this value directly to a Blob storage input binding on the same function. | Provides the flexibility of triggering on events besides those events that come from a storage container. Use when need to also have nonstorage events trigger your function. For more information, see [How to work with Event Grid triggers and bindings in Azure Functions](<../../08_Deployment_and_Integration/event_grid_how_tos/_index.md>). |

1. The blob-only account limitation applies only to the polling-based Blob storage trigger. Blob storage input and output bindings support blob-only accounts.
2. High scale can be loosely defined as containers that have more than 100,000 blobs in them or storage accounts that have more than 100 blob updates per second.
3. You can work around inbound access restrictions by having the event subscription deliver events over an encrypted channel in public IP space using a known user identity. For more information, see [Deliver events securely using managed identities](https://learn.microsoft.com/en-us/azure/azure-functions/../event-grid/deliver-events-using-managed-identity).
