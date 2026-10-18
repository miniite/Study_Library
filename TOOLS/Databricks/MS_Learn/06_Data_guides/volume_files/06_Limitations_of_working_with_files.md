---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/volume_files/06_Limitations_of_working_with_files"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/volumes/volume-files"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with files in Unity Catalog volumes - Limitations of working with files in volumes

[← Manage files in volumes from external tools](<05_Manage_files_in_volumes_from_exter.md>) · [overview ↑](<_index.md>) · section 6/6 of [Work with files in Unity Catalog volumes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn about how to manage files in Unity Catalog volumes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/volumes/volume-files](https://learn.microsoft.com/en-us/azure/databricks/volumes/volume-files); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before working with files in volumes, consider the following limitations:

- Direct-append or non-sequential (random) writes are not supported. This affects operations like writing Zip and Excel files. For these workloads:

  1. Perform the operations on a local disk first
  2. Copy the results to the volume

  For example:

  ```python
  # python
  import xlsxwriter
  from shutil import copyfile

  workbook = xlsxwriter.Workbook('/local_disk0/tmp/excel.xlsx')
  worksheet = workbook.add_worksheet()
  worksheet.write(0, 0, "Key")
  worksheet.write(0, 1, "Value")
  workbook.close()

  copyfile('/local_disk0/tmp/excel.xlsx', '/Volumes/my_catalog/my_schema/my_volume/excel.xlsx')
  ```
- Catalog Explorer can't preview spreadsheet files (xls, xlsx) larger than 1 MB or that use the ZIP64 format. See  [Preview files in volumes](<../files.md#preview>).
- Sparse files are not supported. To copy sparse files, use `cp --sparse=never`:

  ```bash
  $ cp sparse.file /Volumes/my_catalog/my_schema/my_volume/sparse.file
  error writing '/dbfs/sparse.file': Operation not supported
  $ cp --sparse=never sparse.file /Volumes/my_catalog/my_schema/my_volume/sparse.file
  ```
