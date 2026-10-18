---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/api_options/02_DataFrameReader_options_Common"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/spark/api-options"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark API options reference - DataFrameReader options - Common

[← DataFrameReader options](<01_DataFrameReader_options.md>) · [DataFrameReader options - Avro →](<03_DataFrameReader_options_Avro.md>) · section 2/31 of [Spark API options reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/31)** - Reference documentation for Spark DataFrameReader, DataFrameWriter, DataStreamReader, and DataStreamWriter options on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/spark/api-options](https://learn.microsoft.com/en-us/azure/databricks/spark/api-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following options apply to all file formats.

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `ignoreCorruptFiles` | `false` | `true`, `false` | Whether to ignore corrupt files. If true, the Spark jobs will continue to run when encountering corrupted files and the contents that have been read will still be returned. For `COPY INTO`, you can observe skipped corrupt files as `numSkippedCorruptFiles` in the `operationMetrics` column of the Delta Lake history. Available in Databricks Runtime 11.3 LTS and above. |
| `ignoredPathSegmentRegex` | `^[._]` | A Java regular expression string | Controls which files and directories are skipped as hidden during file listing. The regex is matched against each individual directory and file name below the path being read. Names that match are skipped from file listing, partition discovery, and reads, and a matching directory name excludes its entire subtree. The default `^[._]` skips names that start with `_` or `.`. Set to an empty string to disable the filter and surface hidden files, including Spark-internal marker files such as `_SUCCESS` and files under `_temporary`. Regardless of the regex, `_metadata` and `_common_metadata` names are always listed, names ending in `._COPYING_` are always skipped, and `_`-prefixed partition directories containing `=` are always kept. Unlike `pathGlobFilter`, which is an include-style glob applied to leaf file names only, this is an exclude-style regex applied to every path component, and the two can be combined. You can also set this with the `spark.sql.files.ignoredPathSegmentRegex` Spark configuration, and the data source option takes precedence when both are set. Available in Databricks Runtime 19 and above. |
| `ignoreMissingFiles` | `false` for Auto Loader, `true` for `COPY INTO` (legacy) | `true`, `false` | Whether to ignore missing files. If true, the Spark jobs continue to run when encountering missing files and the contents are still returned. Available in Databricks Runtime 11.3 LTS and above. |
| `modifiedAfter` | None | A timestamp string | An optional timestamp as a filter to only ingest files that have a modification timestamp after the specified timestamp. |
| `modifiedBefore` | None | A timestamp string | An optional timestamp as a filter to only ingest files that have a modification timestamp before the specified timestamp. |
| `pathGlobFilter` or `fileNamePattern` | None | A glob pattern string | A potential glob pattern for choosing files. Equivalent to `PATTERN` in `COPY INTO` (legacy). `fileNamePattern` can be used in `read_files`. |
| `recursiveFileLookup` | `false` | `true`, `false` | When `true`, this option searches through nested directories even if their names do not follow a partition naming scheme like `date=2019-07-01`. |
