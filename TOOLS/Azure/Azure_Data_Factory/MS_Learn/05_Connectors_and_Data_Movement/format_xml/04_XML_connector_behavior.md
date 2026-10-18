---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/format_xml/04_XML_connector_behavior"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/format-xml"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# XML format in Azure Data Factory and Synapse Analytics pipelines - XML connector behavior

[← Mapping data flow properties](<03_Mapping_data_flow_properties.md>) · [overview ↑](<_index.md>) · section 4/4 of [XML format in Azure Data Factory and Synapse Analytics pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - This topic describes how to deal with XML format in Azure Data Factory and Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/format-xml](https://learn.microsoft.com/en-us/azure/data-factory/format-xml); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note the following when using XML as source.

- XML attributes:

    - Attributes of an element are parsed as the subfields of the element in the hierarchy.
    - The name of the attribute field follows the pattern `@attributeName`.

- XML schema validation:

    - You can choose to not validate schema, or validate schema using XSD or DTD.
    - When using XSD or DTD to validate XML files, the XSD/DTD must be referred inside the XML files through relative path.

- Namespace handling:

    - Namespace can be disabled when using data flow, in which case the attributes that defines the namespace will be parsed as normal attributes.
    - When namespace is enabled, the names of the element and attributes follow the pattern       `namespaceUri,elementName` and `namespaceUri,@attributeName` by default. You can define namespace prefix for each namespace URI in source, in which case the names of the element and attributes follow the pattern `definedPrefix:elementName` or `definedPrefix:@attributeName` instead.

- Value column:

    - If an XML element has both simple text value and attributes/child elements, the simple text value       is parsed as the value of a "value column" with built-in field name `_value_`. And it inherits the namespace of the element as well if applies.

## Related content

- [Copy activity overview](<../copy_activity_overview/_index.md>)
- [Mapping data flow](<../../07_Mapping_Data_Flows_and_Transforms/concepts_data_flow_overview.md>)
- [Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>)
- [GetMetadata activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_get_metadata_activity/_index.md>)
