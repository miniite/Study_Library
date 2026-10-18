---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/file_events_faq"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/file-events-faq"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# File events FAQ

**Learn page** · `faq` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/file-events-faq)

<!-- explainer:start -->
> **From Microsoft Learn** - Find answers to frequently asked questions about file events, including cost, security, and setup for Azure Databricks external locations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/file-events-faq](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/file-events-faq); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Find answers to frequently asked questions about file events for external locations.

## What are file events?

File events let Azure Databricks detect new or changed files via cloud notifications instead of repeatedly scanning your storage. File events reduce ingestion latency and cloud storage listing costs and are enabled by default on new external locations.

![Diagram showing the file events process: a file source publishes files to customer cloud storage, which publishes notifications to an event subscription and queue. Unity Catalog authorizes the managed file events service's cloud access. The service sets up the connection, gets file events from the queue, stores file metadata to a DB, and lists objects for Auto Loader and Triggers consumers.](<../_media/file_events_process_0a23ed_fdfb8a.png>)

## How do file events work?

When you enable file events in **Automatic** mode, Azure Databricks configures your storage account to send file change notifications using Azure Event Grid and Azure Storage Queues. The Azure Databricks file events service reads file path metadata from the queue to discover new and changed files. As a safety net, the service also performs periodic full directory listings to verify no files are missed.

The notification infrastructure never transmits file contents.

## Which Azure Databricks features use file events?

The following features use file events when you enable them on an external location:

- **Auto Loader**: Detects new files for incremental ingestion without expensive directory listings. Starting with Databricks Runtime 18.1 and above, Auto Loader automatically uses file events when available (`useManagedFileEvents = if_available`).
- **File arrival triggers**: Automatically start your job when new files arrive, providing better resource utilization and cost efficiency because your cluster runs only when there are new files to process. File arrival triggers are significantly more scalable with file events enabled. See [Trigger jobs when new files arrive](<../07_Data_Engineering/file_arrival_triggers/_index.md>).
- **Table update triggers**: Automatically start your job based on updates in a table. Table update triggers are significantly more scalable with file events enabled. See [Trigger jobs when source tables are updated](<../07_Data_Engineering/trigger_table_update/_index.md>).

## How can I enable file events in my pipelines and jobs?

First, enable file events for your external location. See  [Set up file events for an external location](<manage_external_locations/_index.md>).

If you use file events with file arrival or table update triggers, you don't need to take additional action. The job automatically benefits from file events.

Also, if you use Auto Loader with Databricks Runtime 18.1 or above, you don't need to take additional action. The pipeline automatically benefits from file events. If you use an earlier runtime version, enable file events on the pipeline:

```python
spark.readStream.option("cloudFiles.useManagedFileEvents", "true")...
```

## What if I'm not using Auto Loader or triggers today?

You can turn off file events at any time and Azure Databricks cleans up the notification resources for you. Databricks recommends keeping file events enabled.

## Can I opt out of file events?

Azure Databricks enables file events by default for new external locations because they reduce costs and improve performance for ingestion workloads.

To create an external location without file events:

### Catalog Explorer

1. In Catalog Explorer, begin creating a new external location.
2. If the storage credential does not have file events permissions, you see a validation warning. Click **Force create** to continue.
3. After creation, verify that file events are turned off by selecting the location and unchecking the file events setting.

### API

Set `enable_file_events` to `false` in the create external location request.

To disable file events on an existing external location, see  [Set up file events for an external location](<manage_external_locations/_index.md>).

## Additional resources

- [Set up file events for an external location](<manage_external_locations/_index.md>)
- [Auto Loader with file events overview](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/file-events-explained)
- [Migrate to Auto Loader with file events](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/migrating-to-file-events)
- [Trigger jobs when new files arrive](<../07_Data_Engineering/file_arrival_triggers/_index.md>)
- [Trigger jobs when source tables are updated](<../07_Data_Engineering/trigger_table_update/_index.md>)
