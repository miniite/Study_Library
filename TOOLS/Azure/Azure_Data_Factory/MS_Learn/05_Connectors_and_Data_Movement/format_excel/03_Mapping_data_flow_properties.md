---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/format_excel/03_Mapping_data_flow_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/format-excel"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Excel file format in Azure Data Factory and Azure Synapse Analytics - Mapping data flow properties

[← Copy activity properties](<02_Copy_activity_properties.md>) · [Handling very large Excel files →](<04_Handling_very_large_Excel_files.md>) · section 3/4 of [Excel file format in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - This topic describes how to deal with Excel format in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/format-excel](https://learn.microsoft.com/en-us/azure/data-factory/format-excel); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In mapping data flows, you can read Excel format in the following data stores: [Azure Blob Storage](<../connector_azure_blob_storage/18_Mapping_data_flow_properties.md#mapping-data-flow-properties>), [Azure Data Lake Storage Gen1](<../connector_azure_data_lake_store/13_Mapping_data_flow_properties.md#mapping-data-flow-properties>), [Azure Data Lake Storage Gen2](<../connector_azure_data_lake_storage/17_Mapping_data_flow_properties.md#mapping-data-flow-properties>), [Amazon S3](<../connector_amazon_simple_storage_service/07_Mapping_data_flow_properties.md#mapping-data-flow-properties>) and [SFTP](<../connector_sftp/11_Mapping_data_flow_properties.md#mapping-data-flow-properties>). You can point to Excel files either using Excel dataset or using an [inline dataset](<../../07_Mapping_Data_Flows_and_Transforms/data_flow_source/01_Inline_datasets.md#inline-datasets>).

### Source properties

The below table lists the properties supported by an Excel source. You can edit these properties in the **Source options** tab. When using inline dataset, you'll see additional file settings, which are the same as the properties described in [dataset properties](#dataset-properties) section.

| Name                      | Description                                                  | Required | Allowed values                                            | Data flow script property         |
| ------------------------- | ------------------------------------------------------------ | -------- | --------------------------------------------------------- | --------------------------------- |
| Wild card paths           | All files matching the wildcard path will be processed. Overrides the folder and file path set in the dataset. | no       | String[]                                                  | wildcardPaths                     |
| Partition root path       | For file data that is partitioned, you can enter a partition root path in order to read partitioned folders as columns | no       | String                                                    | partitionRootPath                 |
| List of files             | Whether your source is pointing to a text file that lists files to process | no       | `true` or `false`                                         | fileList                          |
| Column to store file name | Create a new column with the source file name and path       | no       | String                                                    | rowUrlColumn                      |
| After completion          | Delete or move the files after processing. File path starts from the container root | no       | Delete: `true` or `false` <br> Move: `['<from>', '<to>']` | purgeFiles <br> moveFiles         |
| Filter by last modified   | Choose to filter files based upon when they were last altered | no       | Timestamp                                                 | modifiedAfter <br> modifiedBefore |
| Allow no files found | If true, an error isn't thrown if no files are found | no | `true` or `false` | ignoreNoFilesFound |

### Source example

The below image is an example of an Excel source configuration in mapping data flows using dataset mode.

![Excel source](<../../_media/excel_source_80e13f.png>)

The associated data flow script is:

```
source(allowSchemaDrift: true,
    validateSchema: false,
    wildcardPaths:['*.xls']) ~> ExcelSource
```

If you use inline dataset, you see the following source options in mapping data flow.

![Excel source inline dataset](<../../_media/excel_source_inline_dataset_6edcc2.png>)

The associated data flow script is:

```
source(allowSchemaDrift: true,
    validateSchema: false,
    format: 'excel',
    fileSystem: 'container',
    folderPath: 'path',
    fileName: 'sample.xls',
    sheetName: 'worksheet',
    firstRowAsHeader: true) ~> ExcelSourceInlineDataset
```

>**Note**
> Mapping data flow doesn't support reading protected Excel files, as these files may contain confidentiality notices or enforce specific access restrictions that limit access to their contents.
