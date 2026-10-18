---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/format_xml/03_Mapping_data_flow_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/format-xml"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# XML format in Azure Data Factory and Synapse Analytics pipelines - Mapping data flow properties

[← Copy activity properties](<02_Copy_activity_properties.md>) · [XML connector behavior →](<04_XML_connector_behavior.md>) · section 3/4 of [XML format in Azure Data Factory and Synapse Analytics pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - This topic describes how to deal with XML format in Azure Data Factory and Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/format-xml](https://learn.microsoft.com/en-us/azure/data-factory/format-xml); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In mapping data flows, you can read XML format in the following data stores: [Azure Blob Storage](<../connector_azure_blob_storage/18_Mapping_data_flow_properties.md#mapping-data-flow-properties>), [Azure Data Lake Storage Gen1](<../connector_azure_data_lake_store/13_Mapping_data_flow_properties.md#mapping-data-flow-properties>), [Azure Data Lake Storage Gen2](<../connector_azure_data_lake_storage/17_Mapping_data_flow_properties.md#mapping-data-flow-properties>), [Amazon S3](<../connector_amazon_simple_storage_service/07_Mapping_data_flow_properties.md#mapping-data-flow-properties>) and [SFTP](<../connector_sftp/11_Mapping_data_flow_properties.md#mapping-data-flow-properties>). You can point to XML files either using XML dataset or using an [inline dataset](<../../07_Mapping_Data_Flows_and_Transforms/data_flow_source/01_Inline_datasets.md#inline-datasets>).

### Source properties

The below table lists the properties supported by an XML source. You can edit these properties in the **Source options** tab. Learn more from [XML connector behavior](#xml-connector-behavior). When using inline dataset, you will see additional file settings, which are the same as the properties described in [dataset properties](#dataset-properties) section. 

| Name | Description | Required | Allowed values | Data flow script property |
| ---- | ----------- | -------- | -------------- | ---------------- |
| Wild card paths | All files matching the wildcard path will be processed. Overrides the folder and file path set in the dataset. | No | String[] | wildcardPaths |
| Partition root path | For file data that is partitioned, you can enter a partition root path in order to read partitioned folders as columns | No | String | partitionRootPath |
| List of files | Whether your source is pointing to a text file that lists files to process | No | `true` or `false` | fileList |
| Column to store file name | Create a new column with the source file name and path | No | String | rowUrlColumn |
| After completion | Delete or move the files after processing. File path starts from the container root | No | Delete: `true` or `false` <br> Move: `['<from>', '<to>']` | purgeFiles <br>moveFiles |
| Filter by last modified | Choose to filter files based upon when they were last altered | No | Timestamp | modifiedAfter <br>modifiedBefore |
| Validation mode | Specifies whether to validate the XML schema. | No | `None` (default, no validation)<br>`xsd` (validate using XSD)<br>`dtd` (validate using DTD). | validationMode |
| Namespaces | Whether to enable namespace when parsing the XML files. | No | `true` (default) or `false` | namespaces |
| Namespace prefix pairs | Namespace URI to prefix mapping, which is used to name fields when parsing the xml file.<br/>If an XML file has namespace and namespace is enabled, by default, the field name is the same as it is in the XML document.<br>If there is an item defined for the namespace URI in this map, the field name is `prefix:fieldName`. | No | Array with pattern`['URI1'->'prefix1','URI2'->'prefix2']` | namespacePrefixes |
| Allow no files found | If true, an error is not thrown if no files are found | no | `true` or `false` | ignoreNoFilesFound |

### XML source script example

The below script is an example of an XML source configuration in mapping data flows using dataset mode.

```
source(allowSchemaDrift: true,
    validateSchema: false,
    validationMode: 'xsd',
    namespaces: true) ~> XMLSource
```

The below script is an example of an XML source configuration using inline dataset mode.

```
source(allowSchemaDrift: true,
    validateSchema: false,
    format: 'xml',
    fileSystem: 'filesystem',
    folderPath: 'folder',
    validationMode: 'xsd',
    namespaces: true) ~> XMLSource
```
