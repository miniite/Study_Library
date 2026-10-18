---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/file_arrival_triggers/06_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/file-arrival-triggers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Trigger jobs when new files arrive - Limitations

[← Discover and process files on arrival](<05_Discover_and_process_files_on_arri.md>) · [overview ↑](<_index.md>) · section 6/6 of [Trigger jobs when new files arrive](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Trigger a Lakeflow Job run when new files arrive in a Unity Catalog external location or volume, useful when data arrives on an irregular schedule.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/file-arrival-triggers](https://learn.microsoft.com/en-us/azure/databricks/jobs/file-arrival-triggers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Only new files trigger runs. Overwriting an existing file with a file of the same name does not trigger a run.

- If the storage location is enabled for file events, adding content to an existing empty file triggers a run, as this is treated as a new file arrival.
- File events listens for the `FlushWithClose` event to process a file. Some Azure API usage may not emit this event, which could delay file discovery. To handle this scenario, see [Classic file notification events](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/file-notification-mode#classic-file-notifications).

- The path used for a file arrival trigger must not contain external tables or managed locations of catalogs and schemas.
- The path used for a file arrival trigger cannot contain wildcards, for example, `*` or `?`.
- If the storage location is configured as an external location in Unity Catalog and that external location is [enabled for file events](<../../06_Data_guides/manage_external_locations/_index.md>):

  - There no limits on the number of files in the storage location.
  - Triggers can error on time out when there are too many extraneous file updates.

    When a file arrival trigger is set on a subpath of a Unity Catalog external location or volume, changes outside that subpath, such as at the external location's root, can increase the metadata the trigger needs to process. In high-change environments, this may cause the trigger to exceed its processing time limit and enter an error state.
  - If an existing file is modified and its metadata falls outside the rolling retention period, that modification is treated as a new file arrival, triggering a job run. You can prevent this by ingesting only immutable files, or you can use file arrival triggers with Auto Loader to track ingestion progress.
- If the storage location is not enabled for file events:

  - A maximum of 50 jobs can be configured with a file arrival trigger on such locations in a Azure Databricks workspace.
  - The storage location can contain up to 10,000 files. If the configured storage location is a subpath of a Unity Catalog external location or volume, the 10,000 file limit applies to the subpath and not the root of the storage location. For example, the root of the storage location can contain more than 10,000 files across its subdirectories, but the configured subdirectory must not exceed the 10,000 file limit.

See also  [File events limitations](<../../06_Data_guides/manage_external_locations/_index.md>).

### File arrival triggers on non-existent paths in S3 and GCS external locations

When the configured directory does not exist or is deleted from Amazon S3 or Google Cloud Storage, file arrival triggers continue to be evaluated with no error. This behavior occurs because both S3 and GCS do not differentiate between non-existent, deleted, and empty directories.

As a result, a file arrival trigger monitoring a non-existent or deleted directory path does not fail or generate an error notification. The trigger continues to evaluate, finds no files, and does not trigger any job runs until files are added to that path again. This is expected behavior and not an error condition.
