---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/file_arrival_triggers/01_How_file_arrival_triggers_work"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/file-arrival-triggers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Trigger jobs when new files arrive - How file arrival triggers work

[← overview](<_index.md>) · [Requirements →](<02_Requirements.md>) · section 1/6 of [Trigger jobs when new files arrive](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Trigger a Lakeflow Job run when new files arrive in a Unity Catalog external location or volume, useful when data arrives on an irregular schedule.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/file-arrival-triggers](https://learn.microsoft.com/en-us/azure/databricks/jobs/file-arrival-triggers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

File arrival triggers make a best effort to check for new files every minute, although this can be affected by the performance of the underlying cloud storage. File arrival triggers do not incur additional costs other than cloud provider costs associated with listing files in the storage location.

A file arrival trigger can be configured to monitor the root of a Unity Catalog external location or volume, or a subpath of an external location or volume. For example, for the Unity Catalog volume `/Volumes/mycatalog/myschema/myvolume/`, the following are valid paths for a file arrival trigger:

```
/Volumes/mycatalog/myschema/myvolume/
/Volumes/mycatalog/myschema/myvolume/mydirectory/
```

A file arrival trigger recursively checks for new files in all subdirectories of the configured location. For example, you create a file arrival trigger for the location `/Volumes/mycatalog/myschema/myvolume/mydirectory/` and this location has the following subdirectories:

```
/Volumes/mycatalog/myschema/myvolume/mydirectory/subdirA
/Volumes/mycatalog/myschema/myvolume/mydirectory/subdirB
/Volumes/mycatalog/myschema/myvolume/mydirectory/subdirC/subdirD
```

The trigger checks for new files in `mydirectory`, `subdirA`, `subdirB`, `subdirC`, and `subdirC/subdirD`.

### File arrival triggers with file events

For optimal performance, the external location should be enabled for [file events](<../../06_Data_guides/manage_external_locations/_index.md>). When file events are enabled for an external location, Azure Databricks uses an internal service to track ingestion metadata by processing change notifications from cloud providers. This service retains the metadata for the latest files created or updated over a service-determined rolling retention period, enhancing the efficiency of file processing.

Within minutes of enabling file events on an external location, existing file arrival triggers that monitor paths covered by that external location start benefiting from file events enablement, and new triggers benefit within seconds.

For more information about the performance and capacity advantages of file events on external locations, see  [Limitations](#limitations). For common questions about file events, see [File events FAQ](<../../06_Data_guides/file_events_faq.md>).
