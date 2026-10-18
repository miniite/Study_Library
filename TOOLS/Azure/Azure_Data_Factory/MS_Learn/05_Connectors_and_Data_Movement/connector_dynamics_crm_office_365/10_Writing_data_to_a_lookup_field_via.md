---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_dynamics_crm_office_365/10_Writing_data_to_a_lookup_field_via"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-dynamics-crm-office-365"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data in Dynamics 365 (Microsoft Dataverse) or Dynamics CRM using Azure Data Factory or Azure Synapse Analytics - Writing data to a lookup field via alternative keys

[← Writing data to a lookup field](<09_Writing_data_to_a_lookup_field.md>) · [Mapping data flow properties →](<11_Mapping_data_flow_properties.md>) · section 10/11 of [Copy and transform data in Dynamics 365 (Microsoft Dataverse) or Dynamics CRM using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/11)** - Learn how to copy and transform data in Dynamics 365 (Microsoft Dataverse) or Dynamics CRM using Azure Data Factory or Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-dynamics-crm-office-365](https://learn.microsoft.com/en-us/azure/data-factory/connector-dynamics-crm-office-365); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To write data into a lookup field using alternate key columns, follow this guidance and example: 

**Azure Data Factory**

1. Ensure your source contains all the lookup key columns. 

2. The alternate key columns must be mapped to the column with the special naming pattern `{lookup_field_name}@{alternate_key_column_name}`. The column doesn't exist in Dynamics. It's used to indicate that this column is used to look up the record in the target entity.

3. Go to **Mapping** tab in the sink transformation of mapping data flows. Select the alternate key as output columns under the Lookup field. The value after indicates the key columns of this alternate key.

    ![Screenshot shows selecting alternate key columns.](<../../_media/select_alternate_key_columns_d9aed1.png>)

4. Once selected, the alternate key columns will automatically display in below.

    ![Screenshot shows mapping columns to lookup fields via alternate keys step 1.](<../../_media/connector_dynamics_lookup_field_column_m_d9ab86.png>)

5. Map your input columns on left with the output columns.

    ![Screenshot shows mapping columns to lookup fields via alternate keys step 2.](<../../_media/connector_dynamics_lookup_field_column_m_3fa826.png>)

> [!Note]
> Currently this is only supported when you use inline mode in the sink transformation of mapping data flows.

**Azure Synapse**

1. Ensure your source contains all the lookup key columns.

2. The alternate key columns must be mapped to the column with the special naming pattern `{lookup_field_schema_name}@{alternate_key_column_name}`. The column doesn't exist in Dynamics. It's used to indicate that this column is used to look up the record in the target entity.

4. Pass your value to the column with a structure like this: _"/{entity name}s(xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxx)"_

    >**Important**
    > Your the entity name should be plural and lowercase.
    >**Tip**
    > To generate this value, you can use the **Derived Column** block, for example, putting `"/{entity name}s(" + {dynamic lookup entity name} + ")"` into the expression field.
> [!Note]
> Currently this is only supported when you use inline mode in the sink transformation of mapping data flows.

---
