---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/api_options/14_DataStreamReader_options_Common"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/spark/api-options"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark API options reference - DataStreamReader options - Common

[← DataStreamReader options](<13_DataStreamReader_options.md>) · [DataStreamReader options - Auto Loader →](<15_DataStreamReader_options_Auto_Load.md>) · section 14/31 of [Spark API options reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/31)** - Reference documentation for Spark DataFrameReader, DataFrameWriter, DataStreamReader, and DataStreamWriter options on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/spark/api-options](https://learn.microsoft.com/en-us/azure/databricks/spark/api-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following options apply to Delta Lake tables and other file-based streaming sources.

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `cleanSource` | `off` | `off`, `delete`, `archive` | How to handle source files after they are processed by the stream. `off` takes no action. `delete` permanently deletes the source file. `archive` moves the file to `sourceArchiveDir`. When set to `archive`, `sourceArchiveDir` must also be set. Does not apply to Delta Lake table streaming. |
| `fileNameOnly` | `false` | `true`, `false` | Whether to identify already-processed files by filename only rather than by full path. When `true`, files at different paths with the same filename are treated as the same file and are not reprocessed. Does not apply to Delta Lake table streaming. |
| `latestFirst` | `false` | `true`, `false` | Whether to process the most recently modified files first within each micro-batch. Useful when you want to process the latest data as quickly as possible. When `true` and `maxFilesPerTrigger` or `maxBytesPerTrigger` is set, `maxFileAge` is ignored. Does not apply to Delta Lake table streaming. |
| `maxBytesPerTrigger` | None | Positive integers | Soft maximum for the amount of data processed for each micro-batch. A batch may process more than the limit if the smallest input unit exceeds it. When used together with `maxFilesPerTrigger`, the micro-batch processes data until either limit is reached first. For Auto Loader, use `cloudFiles.maxBytesPerTrigger` instead. See [Common](#al-common). |
| `maxCachedFiles` | `10000` | Positive integers or `0` | Maximum number of unprocessed files to cache for subsequent micro-batches. Set to `0` to turn off caching. Increase this value when the source directory contains many new files for each trigger. Does not apply to Delta Lake table streaming. |
| `maxFileAge` | `7d` | A duration string such as `7d` or `4h` | Maximum age of files considered for processing, relative to the timestamp of the most recently modified file rather than the current system time. Files older than this threshold are ignored. Ignored when `latestFirst` is `true` and `maxFilesPerTrigger` or `maxBytesPerTrigger` is set. Does not apply to Delta Lake table streaming. |
| `maxFilesPerTrigger` | `1000` for Delta Lake and Auto Loader. No maximum for other file-based sources. | Positive integers | Upper bound for the number of new files processed in each micro-batch. When used together with `maxBytesPerTrigger`, the micro-batch processes data until either limit is reached first. For Auto Loader, use `cloudFiles.maxFilesPerTrigger` instead. See [Common](#al-common). |
| `sourceArchiveDir` | None | A path string | Path to the archive directory when `cleanSource` is set to `archive`. Source files are moved to this path after processing, preserving their relative directory structure. Does not apply to Delta Lake table streaming. |
